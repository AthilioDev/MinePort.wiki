MinePort is designed to manage multiple Minecraft Java Edition server instances from a single application.

Each server remains isolated with its own:

* Minecraft version
* Server JAR
* Java configuration
* RAM allocation
* Port
* Console
* World files
* Logs
* Startup configuration
* Process state

This allows MinePort to behave more like a local hosting control panel than a simple Minecraft launcher.

---

## Overview

A MinePort installation can contain multiple servers.

Example:

```text
MinePort

Servers
├── Klassic SMP
├── Survival
├── Creative
├── Development
└── Vanilla Test
```

Each entry represents a completely separate Minecraft server instance.

---

# Server Selector

MinePort provides a server selector inside the interface.

Example:

```text
Klassic SMP ▼
```

Opening it may display:

```text
Klassic SMP
Survival
Creative
Development

──────────────

+ Create Server
```

Selecting another server switches the active MinePort context.

---

# Switching Servers

When changing from:

```text
Klassic SMP
```

to:

```text
Development
```

MinePort should update the interface to display the selected server's:

```text
Console
Files
Startup Configuration
Status
CPU
RAM
PID
Uptime
Players
```

Data from different servers must never be mixed.

---

# Directory Isolation

Every MinePort server uses its own directory.

Example:

```text
servers/
├── klassic-smp/
│   ├── server.jar
│   ├── server.cfg
│   ├── server.properties
│   ├── eula.txt
│   ├── logs/
│   └── world/
│
├── survival/
│   ├── server.jar
│   ├── server.cfg
│   ├── server.properties
│   ├── logs/
│   └── world/
│
└── development/
    ├── server.jar
    ├── server.cfg
    ├── server.properties
    ├── logs/
    └── world/
```

A server should never depend on another instance's directory.

---

# Independent Minecraft Versions

Different MinePort servers can use different Minecraft versions.

Example:

```text
Klassic SMP
Minecraft 1.21.x
```

```text
Development
Minecraft 1.20.x
```

Each server stores its own server executable and metadata.

Changing the version of one instance must not affect another.

---

# Independent RAM Configuration

Each server has its own Java memory configuration.

Example:

```text
Klassic SMP

Xms
2 GB

Xmx
8 GB
```

while:

```text
Testing

Xms
1 GB

Xmx
2 GB
```

MinePort loads the correct configuration whenever a server is selected or started.

---

# Independent Java Runtime

Servers may also use different Java installations when necessary.

Example:

```text
Modern Server
Java 21
```

```text
Legacy Server
Java 17
```

MinePort stores the Java path per server.

---

# Server Ports

Multiple Minecraft servers cannot normally listen on the same local IP and port simultaneously.

The default Minecraft Java Edition port is:

```text
25565
```

The first server may use:

```text
Klassic SMP
25565
```

A second server can use:

```text
Development
25566
```

A third:

```text
Creative
25567
```

---

# Port Conflict Detection

MinePort should detect port conflicts before launching a server.

Example:

```text
Port 25565 is already in use.
```

MinePort must not launch another server that would immediately fail because the configured port is occupied.

---

## Suggested Port

When creating another server, MinePort may suggest the next available port.

Example:

```text
25565
Already in use

Suggested
25566
```

---

# Running Multiple Servers

MinePort can manage more than one active Minecraft Java process when system resources allow it.

Example:

```text
Klassic SMP
● ONLINE

PID
18420

Port
25565
```

```text
Development
● ONLINE

PID
19284

Port
25566
```

Both processes remain independent.

---

# System Resources

Running multiple Minecraft servers simultaneously can consume significant CPU and memory.

Example:

```text
Computer RAM
32 GB

Klassic SMP
8 GB maximum

Development
4 GB maximum

Testing
2 GB maximum
```

MinePort should help users understand the total amount of memory configured across running instances.

---

# Memory Overcommit

Consider this configuration:

```text
System RAM
16 GB

Server A
8 GB

Server B
8 GB

Server C
4 GB
```

That represents:

```text
20 GB
```

of configured maximum Java memory on a 16 GB machine.

MinePort should warn the user before starting too many resource-heavy instances.

---

## Example Warning

```text
High Memory Allocation

Running this server may cause total configured
Minecraft memory to exceed available system RAM.

Configured across active servers:
14 GB

Available system memory:
12.3 GB

[ Cancel ] [ Start Anyway ]
```

The user may still be allowed to continue, but MinePort should make the risk clear.

---

# Independent Processes

Every running server has its own Java process.

Example:

```text
Klassic SMP
PID 18240
```

```text
Development
PID 19681
```

```text
Creative
PID 20104
```

MinePort associates each PID with the correct server instance.

---

# Process Management

The following actions must only affect the currently selected server:

```text
Start
Restart
Stop
Send Command
Force Kill
```

For example, clicking:

```text
Stop
```

while:

```text
Development
```

is selected must never stop:

```text
Klassic SMP
```

---

# Console Isolation

Each server maintains its own console output.

Example:

## Klassic SMP

```text
[INFO]: Starting minecraft server version 1.21.x
[INFO]: Preparing level "world"
[INFO]: Done!
```

## Development

```text
[INFO]: Starting minecraft server version 1.20.x
[INFO]: Preparing level "dev"
[INFO]: Done!
```

MinePort must never combine these logs into a single server console.

---

# Console Buffer Per Server

MinePort may maintain an in-memory console buffer for each server.

Conceptually:

```text
klassic-smp
    console buffer

development
    console buffer

creative
    console buffer
```

Switching server selection changes which buffer is displayed.

---

# Commands Per Server

Commands must always be sent to the selected server's Java process.

Example:

```text
Selected Server
Development
```

Command:

```text
say Hello!
```

must be sent only to Development's stdin.

It must not appear in any other instance.

---

# Metrics Per Server

MinePort monitors each Java process independently.

Example:

```text
Klassic SMP

CPU
32%

RAM
4.8 GB / 8 GB
```

```text
Development

CPU
8%

RAM
1.3 GB / 4 GB
```

Metrics must come from each server's own process.

---

# Graph History

CPU and RAM history should also belong to individual instances.

Switching servers should switch:

```text
CPU graph
RAM graph
```

to the selected process.

Historical points from different Java processes should not be combined.

---

# Independent File Managers

Each server has its own File Manager root.

Selecting:

```text
Klassic SMP
```

opens:

```text
servers/klassic-smp/
```

Selecting:

```text
Development
```

opens:

```text
servers/development/
```

MinePort must never accidentally expose files from another server instance.

---

# Startup Configuration Per Server

Startup configuration also belongs to each individual server.

Example:

## Klassic SMP

```text
Java 21
Xms 2 GB
Xmx 8 GB
server.jar
```

## Testing

```text
Java 21
Xms 1 GB
Xmx 2 GB
server.jar
```

Changing one must not modify the other.

---

# Creating Another Server

To create another instance, select:

```text
+ Create Server
```

Then follow the normal creation workflow:

```text
Name
↓
Minecraft Version
↓
RAM
↓
Port
↓
Java
↓
EULA
↓
Download
↓
Ready
```

See:

➡️ [[Creating a Server]]

---

# Server Metadata

MinePort keeps information about known server instances locally.

A conceptual entry may contain:

```json
{
  "id": "klassic-smp",
  "name": "Klassic SMP",
  "path": "servers/klassic-smp",
  "minecraft_version": "1.21.x",
  "port": 25565
}
```

This metadata is MinePort configuration.

Minecraft worlds and server files remain inside the server directory.

---

# Local Persistence

MinePort may store its instance list in a local file such as:

```text
data/servers.json
```

No SQL database is required for normal local server management.

---

# Last Selected Server

MinePort can remember which server was selected before the application closed.

Example:

```text
last_selected_server=klassic-smp
```

When MinePort starts again, it can automatically reopen that server.

---

# Server Status Overview

A future MinePort overview page may display several instances together.

Example:

```text
Klassic SMP
● ONLINE
4.7 GB RAM
31% CPU
6 Players

Development
● OFFLINE

Creative
● ONLINE
1.8 GB RAM
12% CPU
1 Player
```

This can help users quickly understand what is running on their computer.

---

# Starting All Servers

MinePort should be cautious about providing a global:

```text
Start All
```

action.

Launching several Minecraft servers simultaneously can cause large temporary CPU, RAM and disk spikes.

If implemented, MinePort should start instances carefully rather than blindly launching every Java process at exactly the same moment.

---

# Stopping All Servers

A future:

```text
Stop All
```

action should perform graceful shutdown for every running instance.

Conceptually:

```text
Server A → stop
Server B → stop
Server C → stop
```

MinePort should wait for Java processes to finish saving instead of force-killing them.

---

# Closing MinePort With Running Servers

If the user closes MinePort while Minecraft servers are still active, the application should warn them.

Example:

```text
Minecraft servers are still running.

Klassic SMP
Development

Stopping MinePort without shutting them down
may leave Java processes running.

[ Cancel ]
[ Stop Servers and Exit ]
```

MinePort should not silently destroy active Minecraft processes.

---

# Server Deletion

Deleting a MinePort server is significantly more dangerous than removing it from the application list.

The server directory may contain:

```text
Worlds
Player data
Configuration
Logs
Plugins
Mods
Backups
```

MinePort must request explicit confirmation.

---

## Remove vs Delete

A useful distinction is:

### Remove from MinePort

```text
Remove Server
```

Stops tracking the instance but leaves its files on disk.

### Delete Permanently

```text
Delete Server Files
```

Removes the server directory and its data.

These operations should never be treated as the same thing.

---

# Delete Confirmation

A destructive action should show something similar to:

```text
Delete "Klassic SMP"?

This will permanently remove:

C:\MinePort\servers\klassic-smp\

Worlds and server files may be lost.

Type the server name to confirm:

[                         ]

[ Cancel ] [ Delete Permanently ]
```

This reduces accidental world deletion.

---

# Importing Existing Servers

MinePort may support importing an existing server directory.

Example:

```text
Import Existing Server
```

The user selects:

```text
D:\Minecraft\MyServer\
```

MinePort can detect files such as:

```text
server.jar
server.properties
eula.txt
world/
```

and register the directory as a server instance.

---

# Import Safety

Importing an existing server should not automatically overwrite:

```text
server.jar
server.properties
world/
```

MinePort should preserve existing data unless the user explicitly requests a change.

---

# Duplicate Names

MinePort may allow servers with similar display names, but their internal identifiers and directories must remain unique.

For example:

```text
Survival
Survival
```

would be confusing.

A better approach is:

```text
Survival
Survival Test
```

or unique generated identifiers internally.

---

# Duplicate Directories

Two MinePort instances must never accidentally reference the same directory unless the user explicitly imports the same instance.

Otherwise:

```text
Server A
servers/survival/
```

and:

```text
Server B
servers/survival/
```

would operate on the same world and configuration files.

MinePort should prevent this.

---

# Multiple Versions

One of the advantages of MinePort's instance model is testing different Minecraft versions locally.

Example:

```text
Latest Release
1.21.x

Plugin Development
1.20.x

Legacy Test
1.19.x
```

Each environment remains separated.

This can be especially useful for:

* plugin developers
* mod developers
* server administrators
* compatibility testing

---

# Development Servers

Developers can use MinePort to maintain temporary test instances.

Example:

```text
Plugin Test
2 GB RAM
Port 25566

Production Clone
4 GB RAM
Port 25567
```

This avoids repeatedly creating manual `.bat` files and terminal windows.

---

# Resource Limits

MinePort manages processes but cannot create resources that the host machine does not have.

If the computer has:

```text
8 GB RAM
4 CPU cores
```

running five large Minecraft servers is unlikely to perform well.

MinePort should provide visibility and warnings rather than pretend every configuration is safe.

---

# Server Separation Principles

MinePort follows several important rules:

```text
One instance
One directory

One running instance
One Java process

One selected server
One active console context

One startup configuration
Per server

One file manager root
Per server
```

These rules prevent state from leaking between instances.

---

# Troubleshooting Multiple Servers

## Second server immediately crashes

Check the configured port.

The most common cause is:

```text
Address already in use
```

Change:

```properties
server-port=25565
```

to another available port.

---

## Wrong console appears

Verify that MinePort correctly associates each console buffer and Java process with the server ID.

Logs from different instances must never be mixed.

---

## Wrong files appear

Check that the selected instance path is correct.

Example:

```text
servers/development/
```

and not:

```text
servers/survival/
```

File operations must always remain scoped to the active server.

---

## RAM usage becomes extremely high

Multiple active Java processes may be consuming more memory than expected.

Stop unused servers or reduce their configured `Xmx`.

---

## CPU reaches 100%

Starting several Minecraft servers simultaneously can create a temporary CPU spike.

Chunk generation can also heavily load the processor.

Monitor individual server metrics to identify which process is consuming resources.

---

# Recommended Multiple Server Test

To validate multiple-server handling:

1. Create:

```text
Server A
```

with port:

```text
25565
```

2. Create:

```text
Server B
```

with port:

```text
25566
```

3. Start Server A.
4. Wait for `Done`.
5. Start Server B.
6. Wait for `Done`.
7. Switch between both servers.
8. Confirm their console outputs remain separate.
9. Compare their PIDs.
10. Compare their CPU and RAM metrics.
11. Send:

```text
say Server A
```

to Server A.

12. Confirm it does not appear in Server B.
13. Stop Server A.
14. Confirm Server B remains online.
15. Stop Server B normally.

If all steps succeed, MinePort's instance isolation is working correctly.

---

## Next Step

When something goes wrong, MinePort should make it possible to understand the real cause instead of hiding errors.

Continue to:

➡️ **[[Troubleshooting]]**
