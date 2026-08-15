This page provides a technical overview of MinePort's internal architecture.

MinePort is designed as a **local-first desktop application** where Minecraft itself remains an independent Java process controlled by a Python application.

The primary design goal is to keep the UI, Minecraft process management, filesystem operations and external version metadata separated.

---

# High-Level Architecture

```text
┌─────────────────────────────────────────────┐
│                 MinePort UI                 │
│                    Flet                     │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│               Server Manager                │
│                                             │
│  Instance selection                        │
│  Configuration                             │
│  Lifecycle orchestration                   │
└─────────────┬───────────────┬───────────────┘
              │               │
              │               │
              ▼               ▼
┌──────────────────────┐ ┌────────────────────┐
│   Process Manager    │ │   File Services    │
│                      │ │                    │
│ Java subprocess      │ │ Sandboxed paths    │
│ stdin/stdout         │ │ File editor        │
│ stop/restart         │ │ Properties         │
└──────────┬───────────┘ └────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│           Minecraft Java Server             │
│                                             │
│ server.jar                                  │
│ world/                                      │
│ server.properties                           │
│ logs/                                       │
└─────────────────────────────────────────────┘
```

Additional services handle:

```text
Minecraft metadata
Downloads
Java detection
Metrics
Backups
Local configuration
```

---

# Local-First Model

MinePort's base architecture keeps Minecraft data on the user's computer.

The following remain local:

```text
Worlds
Server JARs
Logs
Minecraft configuration
MinePort configuration
Java processes
Console history
```

The local application does not require a remote database to manage normal Minecraft instances.

---

# UI Layer

MinePort uses **Flet** for the desktop interface.

The UI is responsible for presentation and user interaction.

Examples:

```text
Console page
File Manager
Startup Configuration
Server selector
Create Server dialog
Metrics charts
Settings
```

The UI should not directly contain all Minecraft process logic.

Instead, it calls dedicated services and managers.

---

# Why Separate UI and Core?

Separating the interface from server logic makes it easier to:

* test core behavior without opening a window
* replace UI components
* support future platforms
* avoid duplicated process code
* keep business logic understandable

The UI should be able to say:

```text
start server X
```

without needing to know every `subprocess.Popen` detail.

---

# Server Model

Each Minecraft server is represented by local metadata.

Conceptually:

```python
ServerConfig(
    id="survival",
    name="Survival",
    path="servers/survival",
    minecraft_version="1.21.x",
    port=25565,
    java_path="...",
    min_memory="1G",
    max_memory="4G",
)
```

The exact model may evolve.

---

# Server Manager

The **Server Manager** acts as the main orchestration layer.

Responsibilities may include:

* loading known server instances
* creating servers
* selecting instances
* storing local configuration
* obtaining ProcessManager objects
* coordinating startup
* coordinating shutdown
* preventing duplicate active processes

Conceptually:

```text
UI
 ↓
ServerManager
 ↓
ProcessManager
```

---

# Process Manager

The **Process Manager** controls the actual Minecraft Java subprocess.

Core responsibilities:

```text
Start Java
Store PID
Capture stdout
Capture stderr
Write stdin
Track exit code
Graceful stop
Restart
Detect crash
```

---

# Process Creation

Conceptually:

```python
subprocess.Popen(
    args,
    cwd=server_directory,
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,
    text=True,
    bufsize=1,
)
```

MinePort should avoid unnecessary:

```python
shell=True
```

Process arguments are passed directly to Java.

---

# Standard Input

Minecraft console commands are sent through Java stdin.

Example:

```text
list
```

becomes conceptually:

```python
process.stdin.write("list\n")
process.stdin.flush()
```

This is not a system shell command.

---

# Standard Output

Minecraft console output comes from Java stdout.

Conceptually:

```text
Java stdout
    ↓
Reader Thread
    ↓
Queue / Callback
    ↓
MinePort Console Buffer
    ↓
Flet UI
```

This allows MinePort to display logs while Java continues running.

---

# Console Buffer

Each server maintains separate console state.

Example:

```text
Server A
└── ConsoleBuffer A

Server B
└── ConsoleBuffer B
```

MinePort should limit the amount of console text kept in the active UI.

Persistent logs remain available from Minecraft's log files.

---

# Server State

MinePort tracks server lifecycle using explicit states.

Example:

```text
OFFLINE
STARTING
ONLINE
STOPPING
CRASHED
```

Process state should be derived from real Java lifecycle information rather than only from UI strings.

---

# Graceful Shutdown

Stopping should follow:

```text
User clicks Stop
       ↓
MinePort writes "stop"
       ↓
Minecraft saves world
       ↓
Java exits
       ↓
MinePort records exit
       ↓
OFFLINE
```

Only after a timeout should force termination become available.

---

# Restart

Restart must be sequential.

```text
RUNNING
   ↓
STOPPING
   ↓
OFFLINE
   ↓
STARTING
   ↓
ONLINE
```

A second Java process must not be started for the same instance until the previous one exits.

---

# Minecraft Metadata

MinePort retrieves Minecraft version information through an external metadata layer.

Responsibilities include:

```text
List versions
Resolve version metadata
Find server download
Read file size
Read verification hash
```

This logic belongs outside the UI.

---

# Server Provider Concept

MinePort may expose a small server provider interface.

Conceptually:

```text
ServerProvider
├── VanillaProvider
├── PaperProvider        future
├── FabricProvider       future
└── NeoForgeProvider     future
```

Initial development should keep Vanilla reliable before adding unnecessary abstractions.

---

# Downloader

The downloader handles server binary retrieval.

Safe flow:

```text
Resolve official URL
       ↓
Create server.jar.part
       ↓
Download streaming data
       ↓
Verify expected size/hash
       ↓
Atomic rename
       ↓
server.jar
```

An incomplete download must never be silently treated as valid.

---

# Java Manager

The Java layer handles runtime detection and validation.

Responsibilities may include:

```text
Find java executable
Run java -version
Parse Java version
Detect vendor
Validate executable path
```

Minecraft versions can require different Java versions.

---

# Metrics

MinePort uses process-level metrics to monitor the Java process.

Conceptually:

```text
Java PID
  ↓
psutil.Process(pid)
  ↓
CPU
RAM
Threads
I/O
Process status
```

Metrics should not accidentally represent the MinePort Python process.

---

# Metrics Sampling

A common sampling interval is approximately:

```text
1 second
```

MinePort may retain:

```text
60 samples
```

for short-term charts.

Example:

```text
RAM history
[1.2, 1.4, 1.8, 2.0, ...]
```

---

# UI Updates

Updating runtime information should not rebuild the entire application.

Only changing controls should be refreshed.

Examples:

```text
CPU text
RAM text
Uptime
Status
Charts
Console
```

This prevents unnecessary CPU consumption and visual flicker.

---

# Flet Lifecycle

Controls must respect Flet's lifecycle.

A custom component should not call:

```python
self.update()
```

before it has been mounted on the page.

Lifecycle-dependent tasks should begin only when the control is ready.

---

# File Service

MinePort's filesystem layer provides operations such as:

```text
List directory
Read text file
Write text file
Create file
Create directory
Rename
Delete
```

All operations must remain inside the selected server root.

---

# Path Sandbox

Suppose a server root is:

```text
C:\MinePort\servers\survival\
```

The File Manager must reject attempts to escape it.

Examples:

```text
..\..\Windows
C:\
../../../
```

Resolved paths must remain descendants of the server root.

---

# Symlink Handling

Symbolic links can point outside the expected directory.

MinePort should validate resolved paths where necessary rather than trusting path strings alone.

---

# Properties Service

Minecraft configuration files such as:

```text
server.properties
```

should be handled by a dedicated parser/writer when MinePort provides structured editing.

Unknown properties should be preserved.

MinePort must not rewrite the entire configuration while deleting options it does not understand.

---

# `server.cfg`

MinePort-specific startup configuration belongs to:

```text
server.cfg
```

It may contain:

```ini
java_path=...
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

Minecraft itself does not define this MinePort configuration file.

---

# Local Persistence

MinePort may store global application metadata under:

```text
data/
```

Example:

```text
data/
├── servers.json
└── settings.json
```

This metadata is separate from individual Minecraft server files.

---

# Atomic Configuration Writes

Important local configuration should preferably be written safely.

Conceptually:

```text
Write temporary file
       ↓
Flush
       ↓
Replace original
```

This reduces the risk of leaving corrupted JSON after an interrupted write.

---

# Multiple Server Architecture

The application should maintain a mapping such as:

```text
server_id
   ↓
ServerConfig
ProcessManager
ConsoleBuffer
MetricHistory
```

Example:

```text
survival
├── ProcessManager
├── ConsoleBuffer
└── Metrics

development
├── ProcessManager
├── ConsoleBuffer
└── Metrics
```

This isolates runtime state.

---

# Logging

MinePort should maintain its own application logs separately from Minecraft logs.

Conceptually:

```text
logs/app.log
```

Minecraft continues to use:

```text
servers/<server>/logs/
```

Do not mix application diagnostics and Minecraft history unnecessarily.

---

# Error Handling

User-facing errors should be understandable.

Example:

```text
Failed to start server.

Java executable was not found.
```

Technical details can remain in application logs.

The UI should not simply dump large Python tracebacks unless running in development mode.

---

# Threading

Operations that may block should not freeze the desktop interface.

Examples:

```text
Server download
Java stdout reading
Backup creation
Large file operations
Metrics collection
```

Worker threads or equivalent asynchronous mechanisms can perform these jobs.

---

# Thread Safety

Background workers should not mutate UI state in unsafe ways.

A common pattern is:

```text
Background Worker
      ↓
Queue/Event
      ↓
UI update
```

The exact implementation may depend on the Flet version and architecture.

---

# Backup Architecture

A future or existing Backup Manager can handle:

```text
Create archive
Restore archive
Delete archive
List backups
```

For online backups, Minecraft should first flush world data.

Conceptual flow:

```text
save-off
save-all flush
      ↓
Create backup
      ↓
save-on
```

`save-on` should be restored even when backup creation fails.

---

# Future Tunnel Architecture

MinePort may eventually provide optional public connectivity.

Conceptually:

```text
Minecraft Player
       │
       ▼
public-address.example
       │
       ▼
MinePort Gateway
       │
       │ encrypted connection
       ▼
MinePort Tunnel Agent
       │
       ▼
localhost:25565
```

The actual Minecraft Java process still runs on the owner's computer.

---

# Separation of Responsibilities

A healthy MinePort codebase should roughly follow:

```text
UI
Presentation and interaction

ServerManager
Server orchestration

ProcessManager
Java process lifecycle

Minecraft API
Version metadata

Downloader
Binary transfer and verification

Java Manager
Runtime discovery

Metrics
Process monitoring

File Service
Filesystem operations

Config Manager
Local persistence
```

Avoid placing all functionality inside one massive UI file.

---

# Security Boundaries

Important boundaries include:

```text
User command → Minecraft stdin
NOT operating-system shell

File Manager → Server root
NOT arbitrary filesystem

Minecraft downloads → Valid expected source
NOT arbitrary remote execution

Process manager → Known Java executable
NOT arbitrary command strings
```

---

# Testing Architecture

Core components should be testable without launching Minecraft or opening the UI.

Examples:

```text
Minecraft metadata parsing
SHA verification
Path validation
Configuration serialization
Java version parsing
Memory argument generation
server.properties parsing
```

HTTP calls should be mocked in tests where appropriate.

---

# Architecture Goals

MinePort prioritizes:

* maintainability
* predictable process lifecycle
* local ownership
* responsive interface
* secure filesystem boundaries
* real metrics
* minimal unnecessary infrastructure
* extensibility without overengineering

---

## Next Step

Want to contribute code or run MinePort as a developer?

Continue to:

➡️ **[[Development]]**
