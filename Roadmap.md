This page outlines the current direction of **MinePort** and the features being considered for future releases.

MinePort's long-term goal is to become a complete local-first Minecraft server control panel while remaining simple enough for users who just want to create a server and play with friends.

The project follows one core rule:

> **Build a solid local server manager first. Expand only when the foundation is reliable.**

---

# Product Vision

MinePort aims to make this:

```text
Download Java
Download server.jar
Create batch file
Configure RAM
Accept EULA
Edit properties
Open terminal
Manage logs
Open ports
Monitor performance
```

feel like this:

```text
Install MinePort
      ↓
Create Server
      ↓
Choose Version
      ↓
Choose RAM
      ↓
Start
      ↓
Play
```

The long-term objective is a desktop experience comparable to a professional hosting control panel without requiring users to rent a Minecraft host.

---

# Development Philosophy

MinePort prioritizes:

* Reliability
* Local ownership
* Simple server creation
* Real process information
* Good user experience
* Safe filesystem operations
* Minimal required infrastructure
* Optional advanced features

New features should not compromise the stability of existing server management.

---

# Release Stages

MinePort development can be divided into several major stages.

```text
0.x
Core Desktop Manager

1.x
Stable Local Hosting Platform

2.x
Extended Server Ecosystem

3.x
Optional Public Connectivity
```

These version ranges are conceptual and may change.

---

# Phase 1 — Core Server Management

The first priority is making Vanilla Minecraft server management reliable.

Core functionality includes:

* [x] Local server instances
* [x] Minecraft version selection
* [x] Automatic Vanilla server JAR download
* [x] EULA workflow
* [x] Java process management
* [x] Start server
* [x] Stop server
* [ ] Reliable restart
* [ ] Real-time Minecraft console
* [ ] Console command input
* [ ] Per-server process state
* [ ] Crash detection
* [ ] Process exit-code reporting

This stage is the foundation of the entire project.

---

# Phase 2 — Professional Desktop UI

MinePort should feel like a server-hosting panel rather than a generic Python utility.

Planned interface improvements include:

* [ ] Professional dark interface
* [ ] Responsive desktop layout
* [ ] Server status card
* [ ] Server selector
* [ ] Console-focused dashboard
* [ ] Light theme
* [ ] Black theme
* [ ] System theme
* [ ] Persistent theme preference
* [ ] Improved dialogs
* [ ] Better loading states
* [ ] Better error states
* [ ] Improved keyboard navigation

The interface should remain functional at common desktop resolutions such as:

```text
1280x720
1366x768
1920x1080
```

---

# Phase 3 — Real-Time Monitoring

MinePort should provide meaningful information about the Minecraft Java process.

Planned metrics include:

* [ ] Java PID
* [ ] CPU usage
* [ ] Current RAM usage
* [ ] Maximum configured RAM
* [ ] Process uptime
* [ ] Thread count
* [ ] Disk usage
* [ ] Disk read/write statistics
* [ ] Player count
* [ ] Server port
* [ ] Java runtime information

---

## Performance Graphs

MinePort will display short-term performance history.

Planned charts:

```text
CPU Usage
Memory Usage
```

Possible future charts:

```text
Player Count
Disk I/O
Network Activity
TPS
MSPT
```

Charts should always use real data.

No simulated metrics should appear in the production application.

---

# Phase 4 — File Manager

MinePort should provide a safe interface for managing Minecraft server files.

Planned features:

* [ ] Directory navigation
* [ ] File listing
* [ ] File sizes
* [ ] Modification timestamps
* [ ] Create file
* [ ] Create directory
* [ ] Rename
* [ ] Delete
* [ ] Refresh
* [ ] Open server folder
* [ ] Breadcrumb navigation

Security remains a priority.

The File Manager must remain restricted to:

```text
servers/<selected-server>/
```

---

# Phase 5 — Built-In Editor

MinePort should allow editing common Minecraft configuration files without requiring an external editor.

Planned supported formats:

```text
.properties
.yml
.yaml
.json
.toml
.cfg
.conf
.txt
.log
```

Features:

* [ ] Syntax-friendly monospace editor
* [ ] Save
* [ ] Reload
* [ ] Unsaved changes warning
* [ ] External file modification detection
* [ ] Large-file protection
* [ ] Binary-file detection

---

# Phase 6 — Startup Configuration

Each server should expose a dedicated startup configuration page.

Planned controls:

* [ ] Java executable
* [ ] Initial memory
* [ ] Maximum memory
* [ ] Server JAR
* [ ] JVM arguments
* [ ] Server arguments
* [ ] Startup command preview
* [ ] Configuration validation
* [ ] Persistent `server.cfg`

Example:

```ini
java_path=C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

---

# Phase 7 — Multiple Servers

MinePort is intended to support multiple independent Minecraft instances.

Planned improvements include:

* [ ] Create multiple servers
* [ ] Server selector
* [ ] Independent ports
* [ ] Independent Java configuration
* [ ] Independent RAM configuration
* [ ] Independent console buffers
* [ ] Independent performance history
* [ ] Independent file roots
* [ ] Last selected server persistence
* [ ] Remove server without deleting files
* [ ] Permanent server deletion
* [ ] Import existing server

---

# Phase 8 — Backup System

Backups are one of the most important future management features.

Planned functionality:

* [ ] Manual backup creation
* [ ] Backup list
* [ ] Backup size
* [ ] Backup creation date
* [ ] Restore backup
* [ ] Delete backup
* [ ] Automatic pre-restore backup
* [ ] Compression
* [ ] Backup progress

---

## Online Backups

For running Minecraft servers, MinePort may use:

```text
save-off
save-all flush
```

before creating the archive.

After completion:

```text
save-on
```

must always be restored.

Even if backup creation fails.

---

# Phase 9 — Scheduled Backups

Possible future scheduling:

```text
Every 30 minutes
Every hour
Every 6 hours
Every day
On server stop
Before version update
```

MinePort should avoid excessive backup storage usage.

Retention policies may be added.

Example:

```text
Keep last 10 backups
```

---

# Phase 10 — Visual `server.properties` Editor

Instead of requiring users to edit raw text, MinePort may expose common Minecraft settings through a form.

Example:

```text
Server Name
MinePort SMP

Gamemode
Survival

Difficulty
Hard

Max Players
20

PVP
Enabled

Online Mode
Enabled

View Distance
10

Simulation Distance
10
```

The raw editor should remain available for advanced users.

---

# Phase 11 — Player Management

MinePort may provide basic player administration through the Minecraft console.

Planned actions:

* [ ] View online players
* [ ] Kick player
* [ ] OP player
* [ ] De-OP player
* [ ] Add whitelist
* [ ] Remove whitelist
* [ ] Ban player
* [ ] Pardon player

These actions should use Minecraft commands rather than directly modifying active player files whenever possible.

---

# Phase 12 — Server Software Providers

Vanilla remains the first priority.

After the core is stable, MinePort may support additional server software.

Planned candidates:

```text
Vanilla
Paper
Fabric
NeoForge
```

---

## Paper

Paper is a high-priority future provider due to its popularity in Minecraft server hosting.

Potential workflow:

```text
Create Server
      ↓
Server Software
      ↓
Paper
      ↓
Minecraft Version
      ↓
Build
      ↓
Download
```

---

## Fabric

Possible Fabric support includes:

* Fabric Loader selection
* Minecraft version selection
* Mod directory management
* Fabric server installation

---

## NeoForge

NeoForge support may eventually provide:

* Compatible Minecraft versions
* Installer handling
* Mod directories
* Java compatibility validation

---

# Phase 13 — Plugin Management

For compatible server software, MinePort may eventually provide plugin management.

Potential functionality:

* [ ] Installed plugin list
* [ ] Plugin file information
* [ ] Enable/disable workflow
* [ ] Remove plugin
* [ ] Open plugin configuration
* [ ] Plugin update information

MinePort should avoid executing untrusted plugin downloads without clear verification and user consent.

---

# Phase 14 — Mod Management

For Fabric or NeoForge servers, future versions may provide:

* [ ] Installed mod list
* [ ] Mod file information
* [ ] Compatibility information
* [ ] Enable/disable workflow
* [ ] Open mods directory

Large third-party mod distribution integrations are not part of the initial project scope.

---

# Phase 15 — Server Templates

MinePort may support server templates.

Examples:

```text
Vanilla Survival
Creative Server
Plugin Development
Fabric Test Server
Performance Test
```

A template could preconfigure:

```text
Minecraft version
RAM
server.properties
startup configuration
server software
```

---

# Phase 16 — Import Existing Server

MinePort should eventually make it easy to adopt an existing Minecraft server.

Possible workflow:

```text
Import Server
      ↓
Select Folder
      ↓
Detect server.jar
      ↓
Detect server.properties
      ↓
Detect worlds
      ↓
Configure Java/RAM
      ↓
Add to MinePort
```

Existing files must never be overwritten without explicit confirmation.

---

# Phase 17 — Windows Installer

Source installation is useful for developers.

Normal users should eventually be able to download:

```text
MinePort-Setup.exe
```

instead of installing Python manually.

Goals:

* [ ] Standalone installer
* [ ] Start Menu shortcut
* [ ] Desktop shortcut option
* [ ] Application icon
* [ ] Automatic local directories
* [ ] Uninstaller
* [ ] Release version metadata

---

# Phase 18 — Portable Build

MinePort may also provide a portable Windows build.

Example:

```text
MinePort-Portable.zip
```

Extract:

```text
MinePort/
```

Run:

```text
MinePort.exe
```

No full installation required.

---

# Phase 19 — Linux Support

MinePort's architecture should avoid unnecessary Windows-only assumptions.

Future Linux support may include:

* [ ] Java detection
* [ ] File Manager integration
* [ ] Desktop launcher
* [ ] Flet packaging
* [ ] Native folder opening
* [ ] Linux-specific troubleshooting

---

# Phase 20 — Update System

MinePort may eventually detect application updates.

Example:

```text
MinePort 1.2.0 is available.

Current:
1.1.0

[ View Release ]
```

Updates should never silently replace application files without user consent.

---

# Phase 21 — Minecraft Version Updates

MinePort may notify users when a newer Minecraft release is available.

Example:

```text
Current Server
1.21.10

Latest Release
1.21.11
```

The user decides whether to upgrade.

---

# Version Upgrade Safety

Before replacing a server JAR:

```text
Create Backup
      ↓
Download New JAR
      ↓
Verify Download
      ↓
Preserve Old JAR
      ↓
Replace
```

Downgrades should include stronger warnings.

---

# Phase 22 — Better Crash Diagnostics

MinePort may provide a dedicated crash view.

Example:

```text
SERVER CRASHED

Exit Code
1

Runtime
3m 41s

Last Console Lines
────────────────────

[ERROR] ...
[ERROR] ...

[ Restart ]
[ Open Logs ]
```

Future diagnostics could identify common categories such as:

```text
Java incompatibility
Port conflict
Memory allocation
Missing dependency
Plugin failure
Mod failure
```

---

# Phase 23 — Notifications

Optional desktop notifications may include:

```text
Server started
Server stopped
Server crashed
Backup completed
Backup failed
Player joined
Update available
```

Notifications should remain configurable.

---

# Phase 24 — Server Activity

MinePort may provide a local activity log.

Example:

```text
04:18 Server started
04:27 Player joined: Steve
05:11 Backup created
05:42 Server stopped
```

This is different from Minecraft's raw console log.

---

# Phase 25 — Network Information

MinePort may display basic network information such as:

```text
Local Address
192.168.1.50:25565

Loopback
127.0.0.1:25565
```

It should clearly explain the difference between:

```text
Local network access
Public internet access
```

---

# Phase 26 — Optional Public Connectivity

One of MinePort's most ambitious future features is allowing players to connect to locally hosted servers without requiring traditional port forwarding.

Conceptually:

```text
Minecraft Player
       │
       ▼
myserver.mineport.example
       │
       ▼
MinePort Gateway
       │
       │ secure tunnel
       ▼
Owner's Computer
       │
       ▼
Minecraft Server
```

The Minecraft server itself continues running on the owner's computer.

---

# Public Tunnel Philosophy

The tunnel service would only provide connectivity.

Resources remain local:

```text
CPU
Owner's PC

RAM
Owner's PC

Storage
Owner's PC

Minecraft process
Owner's PC

World
Owner's PC
```

MinePort infrastructure would not become the Minecraft compute host.

---

# No Port Forwarding

A tunnel could allow users behind:

```text
NAT
CGNAT
Restricted home routers
```

to expose their server without manually configuring router forwarding.

---

# Public Server Address

A future server could receive an address such as:

```text
myserver.example.com
```

Instead of requiring:

```text
Public IP
Router configuration
Port forwarding
Dynamic DNS
```

---

# Wildcard Routing

A future MinePort gateway could route:

```text
survival.example.com
creative.example.com
friends.example.com
```

to different connected MinePort instances.

Minecraft Java's handshake information may be used for hostname-based routing where technically appropriate.

---

# Tunnel Status

Future MinePort UI:

```text
Public Access

● CONNECTED

Address
survival.example.com

Gateway
São Paulo

Latency
18 ms
```

---

# Offline Public Server

If the owner's computer is offline, the tunnel service could detect that the MinePort agent disconnected.

A future gateway may provide a friendly Minecraft status response instead of silently timing out.

---

# Custom Domains

Possible future advanced feature:

```text
play.mydomain.com
```

Users could point their domain toward MinePort's connectivity infrastructure.

This feature would require careful DNS and ownership verification.

---

# Tunnel Security

A public relay system would require strong security boundaries.

Potential requirements:

```text
Authenticated tunnel sessions
Encrypted control connection
Server ownership verification
Rate limits
Connection limits
Abuse detection
DDoS mitigation
Gateway isolation
```

The tunnel system must remain separate from local MinePort server management.

---

# Phase 27 — Remote Management

A much later version may allow users to manage their MinePort server remotely.

Possible controls:

```text
Status
Start
Stop
Restart
Console
Metrics
```

Remote management would require authentication and additional security work.

It is not part of the initial local-first core.

---

# Remote File Access

Remote filesystem access presents substantially higher security risk.

If ever implemented, it must include:

* Strong authentication
* Restricted server roots
* Permission controls
* Secure transport
* Audit logs
* Rate limits

It should not be rushed.

---

# Phase 28 — MinePort Mobile Companion

A future companion application could allow basic monitoring from a phone.

Example:

```text
Klassic SMP

● ONLINE

Players
12 / 50

RAM
4.2 / 8 GB

CPU
38%

[ Restart ]
```

This remains a long-term possibility rather than a core requirement.

---

# Phase 29 — Public API

MinePort may eventually expose a secure local or remote API for integrations.

Potential use cases:

```text
Discord bots
Dashboards
Automation
Monitoring
Development tools
```

Authentication would be mandatory for any remotely accessible API.

---

# Phase 30 — Automation

Future automation could include:

```text
Start at 10:00
Stop at 02:00
Backup every hour
Restart every six hours
Send command at scheduled time
```

MinePort should provide clear visibility into scheduled actions.

---

# Phase 31 — Performance Tools

More advanced server monitoring could eventually expose:

```text
TPS
MSPT
GC activity
Heap usage
Player latency
Loaded chunks
Entity counts
```

Some metrics may require integration with specific server software.

---

# Phase 32 — Performance Recommendations

MinePort could eventually identify obvious configuration problems.

Example:

```text
View distance is configured to 32.

This may significantly increase server CPU and memory usage.
```

Recommendations should remain transparent and never silently change server settings.

---

# Phase 33 — Server Health

A future health overview could provide:

```text
Server Health

CPU
Normal

Memory
Normal

Disk
Normal

Console Errors
2

Backup
42 minutes ago
```

This should summarize real measurements rather than inventing a meaningless "health score."

---

# Phase 34 — Better Release Management

MinePort releases may include:

```text
Stable
Beta
Nightly
```

Normal users should default to:

```text
Stable
```

Developers can opt into experimental releases.

---

# Phase 35 — Community Contributions

As MinePort grows, community contributions may expand support for:

```text
New server providers
Linux distributions
UI improvements
Translations
Testing
Documentation
Performance diagnostics
```

The architecture should remain approachable enough for contributors to understand.

---

# Possible Future Integrations

Ideas under consideration include:

```text
Discord status integration
Server icon editor
MOTD editor
Whitelist UI
Operator UI
Ban management
Player history
Backup destinations
Plugin configuration shortcuts
```

These are not guaranteed features.

---

# What MinePort Will Not Become

MinePort is not intended to become:

* A cryptocurrency miner
* An advertising platform
* A telemetry-heavy launcher
* A credential collector
* A mandatory cloud platform
* A hidden remote administration tool

The user's server belongs to the user.

---

# Priority Order

The current conceptual priority is:

```text
1. Stable Java process control

2. Real-time console

3. Professional Flet interface

4. CPU / RAM monitoring

5. Multiple servers

6. File Manager

7. Startup configuration

8. Backups

9. Additional server software

10. Packaging / installer

11. Optional public tunnel

12. Remote management
```

The public tunnel should not delay making the local application excellent.

---

# Version 1.0 Goal

MinePort 1.0 should ideally provide:

* [ ] Professional desktop UI
* [ ] Vanilla server creation
* [ ] Official version selection
* [ ] Automatic server download
* [ ] Java detection
* [ ] RAM configuration
* [ ] Multiple server instances
* [ ] Start / stop / restart
* [ ] Real-time console
* [ ] Command input
* [ ] CPU monitoring
* [ ] RAM monitoring
* [ ] Performance graphs
* [ ] File Manager
* [ ] Text editor
* [ ] Startup configuration
* [ ] Basic backups
* [ ] Persistent settings
* [ ] Windows executable
* [ ] Solid documentation

If those features are stable, MinePort already provides meaningful value without requiring any remote infrastructure.

---

# Beyond 1.0

After the local foundation becomes reliable, MinePort can expand into:

```text
Paper
Fabric
NeoForge
Automatic backups
Public tunneling
Custom domains
Remote administration
Automation
Advanced monitoring
```

---

# Roadmap Is Not a Promise

Items on this page represent the current direction of the project.

Features may:

```text
Change
Move
Be redesigned
Be postponed
Be removed
```

depending on technical constraints and project priorities.

Reliability takes priority over checking boxes.

---

# Want to Help?

Contributors can help with:

* Implementation
* Testing
* UI/UX
* Documentation
* Security review
* Minecraft compatibility
* Linux compatibility

See:

➡️ [[Development]]

---

## Next Page

The next documentation section covers MinePort's security model and the boundaries between Minecraft, the operating system and future network services.

➡️ **[[Security]]**
