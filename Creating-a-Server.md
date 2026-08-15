This page explains how MinePort creates a new Minecraft Java Edition server and what each option means.

The goal is to make server creation simple enough for a first-time user while still giving experienced users control over the important settings.

---

## Overview

Creating a server in MinePort should follow this flow:

```text
Create Server
      ↓
Server Name
      ↓
Minecraft Version
      ↓
Memory Allocation
      ↓
Server Port
      ↓
Java Runtime
      ↓
Minecraft EULA
      ↓
Download server.jar
      ↓
Create Server Files
      ↓
Ready to Start
```

MinePort stores each server as an isolated local instance.

Example:

```text
servers/
├── survival/
├── creative/
└── testing/
```

Each server has its own configuration, files, world and Java process.

---

## Opening the Create Server Dialog

From the MinePort interface, click:

```text
Create Server
```

or:

```text
+ New Server
```

The exact button location may change as the interface evolves, but both actions should open the server creation dialog.

---

# Server Name

The first field defines the name shown inside MinePort.

Example:

```text
Server Name

[ Klassic SMP ]
```

This name is used to identify the server in the MinePort interface.

MinePort also creates a safe directory name from it.

For example:

```text
Klassic SMP
```

may become:

```text
servers/klassic-smp/
```

---

## Naming Rules

Server names should be human-readable.

Good examples:

```text
Survival
Klassic SMP
Development Server
Vanilla 1.21
Friends Server
```

MinePort should sanitize names before using them as directory names.

Characters that are unsafe for the operating system should not be used directly in filesystem paths.

---

# Minecraft Version

Choose the Minecraft Java Edition version that should run on the server.

Example:

```text
Minecraft Version

[ 1.21.11 ▼ ]
```

MinePort should retrieve available versions dynamically from the official Minecraft version metadata instead of maintaining a permanently hardcoded list.

---

## Releases

Normal stable releases should be the default choice.

Example:

```text
1.21.11
1.21.10
1.21.9
```

For most users, a release version is recommended.

---

## Snapshots

Development snapshots may also be available.

Snapshots are experimental Minecraft builds and can:

* contain unfinished features
* change world formats
* contain bugs
* behave differently from stable releases

MinePort may hide snapshots by default behind an option such as:

```text
[✓] Releases only
```

Disable this option only if you intentionally want to run a snapshot server.

---

# Official Server Download

After selecting a Minecraft version, MinePort obtains the corresponding Vanilla server download information.

The normal process is:

```text
Version Manifest
      ↓
Version Metadata
      ↓
Official Server Download
      ↓
server.jar
```

The downloaded file is stored inside the newly created server directory.

Example:

```text
servers/klassic-smp/server.jar
```

MinePort should never require users to manually place the Vanilla server JAR when the selected version is available through the official distribution metadata.

---

## Download Verification

When metadata provides verification information, MinePort should validate the downloaded server file before using it.

The intended process is:

```text
server.jar.part
      ↓
download completes
      ↓
verify
      ↓
server.jar
```

This prevents a partially downloaded JAR from being treated as a valid Minecraft server.

---

# Memory Allocation

Minecraft servers run inside a Java process.

MinePort lets you choose how much memory Java may use.

Example:

```text
System RAM
16 GB

Server Memory
4 GB
```

---

## System RAM Detection

MinePort detects the amount of physical memory available on the computer.

Example:

```text
System RAM: 16 GB
```

This information helps prevent users from assigning unreasonable amounts of RAM to Minecraft.

---

## Default Memory

MinePort uses:

```text
2 GB
```

as a practical default for a newly created server.

The value can be changed before creating the server.

---

## Recommended Allocation

The correct amount depends on:

* Minecraft version
* number of players
* view distance
* world activity
* plugins
* mods
* server software

For a small Vanilla server, a few gigabytes may be sufficient.

MinePort should never automatically allocate all physical RAM to Minecraft.

The operating system and other applications need memory too.

---

## Memory Slider

The creation dialog may provide a control similar to:

```text
Memory Allocation

2 GB

1 GB ━━━●━━━━━━━━━━ 12 GB
```

The maximum selectable amount should depend on the amount of memory installed on the machine.

---

# Xms and Xmx

Java memory configuration is commonly expressed using:

```text
-Xms
```

and:

```text
-Xmx
```

Example:

```text
-Xms1G
-Xmx4G
```

`Xms` defines the initial Java heap size.

`Xmx` defines the maximum Java heap size.

For a simple MinePort server configuration, the creation dialog may expose only the maximum memory and automatically use a reasonable initial value.

Example:

```text
Selected RAM
4 GB

Startup
-Xms1G -Xmx4G
```

Advanced values can later be changed in [[Startup Configuration]].

---

# Server Port

Minecraft Java Edition uses:

```text
25565
```

as its default server port.

MinePort should pre-fill:

```text
Server Port

[ 25565 ]
```

for the first server.

---

## Multiple Servers

Two running server processes cannot normally listen on the same local port at the same time.

Example:

```text
Survival
25565

Creative
25566

Testing
25567
```

When creating another server, MinePort should detect configured or occupied ports and warn about conflicts.

---

# Java Runtime

Minecraft servers require Java.

MinePort should detect installed Java runtimes whenever possible.

Example:

```text
Java Runtime

Java 21
Eclipse Adoptium

C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

---

## Manual Java Selection

If Java is not detected automatically, MinePort should allow the user to choose the executable manually.

Example:

```text
Select Java Executable
```

On Windows, this normally points to:

```text
java.exe
```

MinePort should not silently continue with an invalid Java path.

---

# Minecraft EULA

Minecraft server software requires acceptance of the Minecraft EULA.

MinePort should display an explicit checkbox.

Example:

```text
[ ] I have read and accept the Minecraft EULA.
```

The final Create button should remain disabled until the user accepts it.

---

## EULA File

After acceptance, MinePort can create:

```text
eula.txt
```

containing:

```properties
eula=true
```

inside the server directory.

Example:

```text
servers/klassic-smp/eula.txt
```

MinePort should not silently accept the EULA without user confirmation.

---

# Creating the Server

After all required options are valid, click:

```text
Create Server
```

MinePort then performs the creation process.

Example:

```text
Creating Klassic SMP

Minecraft 1.21.11

Creating server directory...
Downloading server.jar...
Verifying download...
Writing configuration...
Preparing EULA...

Server ready.
```

---

## Server Directory

A newly created instance may initially contain:

```text
servers/
└── klassic-smp/
    ├── server.jar
    ├── eula.txt
    └── server.cfg
```

Additional Minecraft files appear after the server starts for the first time.

---

# First Minecraft Startup

When you click **Start**, Minecraft creates its normal runtime files.

After the first successful launch, the directory may contain:

```text
banned-ips.json
banned-players.json
eula.txt
libraries/
logs/
ops.json
server.jar
server.properties
usercache.json
versions/
whitelist.json
world/
```

This is normal.

These files belong to the Minecraft server instance, not to MinePort itself.

---

# `server.cfg`

MinePort can create:

```text
server.cfg
```

for launcher-specific settings.

Example:

```ini
java_path=C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

This file controls how MinePort launches the server.

---

# `server.properties`

Minecraft itself creates:

```text
server.properties
```

This is a completely different file.

It controls Minecraft settings such as:

```properties
motd=A Minecraft Server
gamemode=survival
difficulty=easy
max-players=20
server-port=25565
online-mode=true
```

Do not confuse:

```text
server.cfg
```

with:

```text
server.properties
```

---

# Selecting the New Server

After creation, the server should appear in MinePort's server selector.

Example:

```text
Klassic SMP ▼

Klassic SMP
Survival
Testing
```

Selecting it should switch MinePort to that server's:

* console
* metrics
* files
* startup configuration

---

# Starting the New Server

Open:

```text
Console
```

and click:

```text
Start
```

MinePort launches Java from inside the server directory.

Conceptually:

```text
java -Xms1G -Xmx4G -jar server.jar nogui
```

The actual command should use the Java path and memory configuration selected for that server.

---

# Real Console Output

After starting, MinePort should show the real Java output.

Example:

```text
[Server thread/INFO]: Starting minecraft server version 1.21.11
[Server thread/INFO]: Loading properties
[Server thread/INFO]: Starting Minecraft server on *:25565
[Server thread/INFO]: Preparing level "world"
```

Wait until:

```text
Done
```

appears.

At that point the Minecraft server is ready.

---

# Changing Server Settings Later

You do not need to recreate the server to change every option.

Java and startup settings can be changed from:

➡️ [[Startup Configuration]]

Minecraft gameplay and network settings can be changed through:

```text
server.properties
```

using:

➡️ [[File Manager]]

---

# Changing Minecraft Version

A future or supported MinePort version may allow changing the Minecraft version of an existing server.

This must be handled carefully.

Upgrading can introduce world changes.

Downgrading can be significantly more dangerous.

Always create a backup before changing server versions.

---

## Never Downgrade Blindly

Do not assume a world created by a newer Minecraft version can safely run on an older version.

Possible consequences include:

* missing blocks
* corrupted chunks
* lost entities
* world loading failures

Back up first.

---

# Multiple Server Example

A MinePort installation could contain:

```text
servers/
├── klassic-smp/
│   ├── server.jar
│   ├── server.properties
│   └── world/
│
├── development/
│   ├── server.jar
│   ├── server.properties
│   └── world/
│
└── vanilla-test/
    ├── server.jar
    ├── server.properties
    └── world/
```

Each instance remains independent.

---

# Creation Problems

## Version list does not load

Check the computer's internet connection.

MinePort needs network access to retrieve Minecraft version metadata and download a new Vanilla server JAR.

---

## Download fails

If the download fails, MinePort should report the real error.

Do not treat an incomplete file as a valid server.

Retry after checking connectivity.

---

## Java not found

Verify:

```bash
java -version
```

If Java is installed but MinePort does not detect it, select the executable manually.

---

## Port already in use

Choose another port.

Example:

```text
25566
```

You can also verify that another Minecraft instance is not already running.

---

## Not enough RAM

Reduce the configured server memory.

Do not assign nearly all system memory to Java.

---

## Server immediately crashes

Open the MinePort console and inspect the real Java error.

Possible causes include:

```text
Wrong Java version
Invalid JVM argument
Damaged server.jar
Invalid Minecraft configuration
Insufficient memory
Port already occupied
```

The Java console output is the primary source for diagnosing startup failures.

---

# Recommended Creation Test

For a new MinePort server:

1. Create the instance.
2. Confirm `server.jar` exists.
3. Confirm `eula.txt` exists.
4. Start the server.
5. Wait for `Done`.
6. Send:

```text
list
```

7. Send:

```text
say MinePort server creation test
```

8. Click Stop.
9. Start it again.
10. Confirm the world loads normally.

If all ten steps work, the instance was created successfully.

---

## Next Step

Your server exists. Now learn how to control it through MinePort's most important screen:

➡️ **[[Server Console]]**
