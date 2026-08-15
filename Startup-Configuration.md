The **Startup Configuration** page controls how MinePort launches the Minecraft Java process.

This is where you configure:

* Java executable
* Initial memory
* Maximum memory
* Server JAR
* JVM arguments
* Server arguments
* Startup command preview

These settings are separate from Minecraft's own gameplay configuration.

---

## `server.cfg` vs `server.properties`

This distinction is important.

### `server.cfg`

Used by **MinePort**.

Controls how the Minecraft process starts.

Example:

```ini
java_path=C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

### `server.properties`

Used by **Minecraft**.

Controls gameplay and server settings.

Example:

```properties
motd=My Minecraft Server
gamemode=survival
difficulty=normal
max-players=20
server-port=25565
online-mode=true
```

Do not use `server.cfg` to configure Minecraft gameplay settings.

---

# Opening Startup Configuration

Select a server and open:

```text
Startup
```

or:

```text
Startup Configuration
```

depending on the MinePort version.

MinePort loads the startup configuration belonging to the selected server.

Example:

```text
Server
Survival

Java Runtime
Java 21

Initial Memory
1 GB

Maximum Memory
4 GB

Server JAR
server.jar
```

---

# Java Runtime

Minecraft servers require Java.

MinePort stores the Java executable used by each server.

Example:

```text
Java Runtime

Java 21
Eclipse Adoptium

C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

---

## Detect Java

MinePort can attempt to locate installed Java runtimes automatically.

A button may be available:

```text
Detect Java
```

MinePort can inspect the system and identify available Java installations.

---

## Select Java Manually

If MinePort cannot detect Java automatically, select:

```text
Select Executable
```

On Windows, choose:

```text
java.exe
```

Example:

```text
C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

---

# Java Version Compatibility

Different Minecraft versions may require different Java versions.

Using an incompatible Java runtime can cause startup errors.

One common error is:

```text
UnsupportedClassVersionError
```

If Minecraft exits immediately with an error related to class versions, verify the configured Java runtime.

---

# Memory Configuration

MinePort allows you to configure Java heap memory.

Two values are commonly used:

```text
Xms
Xmx
```

---

## Initial Memory

`Xms` controls the initial Java heap size.

Example:

```text
Initial Memory

1 GB
```

This produces:

```text
-Xms1G
```

---

## Maximum Memory

`Xmx` controls the maximum Java heap size.

Example:

```text
Maximum Memory

4 GB
```

This produces:

```text
-Xmx4G
```

---

# Example

A server configured with:

```text
Initial Memory
1 GB

Maximum Memory
4 GB
```

is launched with:

```text
-Xms1G -Xmx4G
```

---

# Memory Recommendations

More memory is not always better.

The correct amount depends on:

* Minecraft version
* player count
* world size
* plugins
* mods
* view distance
* chunk generation
* server software

Avoid assigning all system RAM to Minecraft.

---

## Example Allocations

### Small Vanilla Server

```text
2 GB
```

Suitable for basic testing or a small number of players.

### Medium Server

```text
4 GB
```

A common starting point for a normal survival server.

### Larger Server

```text
6 GB - 8 GB
```

May be appropriate for larger worlds, more players or additional server software.

Actual requirements vary.

---

# System Memory

MinePort may display system memory information.

Example:

```text
System RAM
16 GB

Available
10.4 GB

Configured Server Maximum
4 GB
```

This helps prevent accidental over-allocation.

---

# Server JAR

MinePort launches the file configured as the server executable.

Default:

```text
server.jar
```

Example configuration:

```ini
jar=server.jar
```

The file normally exists inside:

```text
servers/<server-name>/
```

---

# Vanilla Server

For a normal MinePort Vanilla server, the executable is usually:

```text
server.jar
```

MinePort downloads this file when the server instance is created.

---

# Missing Server JAR

If the configured file does not exist, MinePort should refuse to start the server.

Example error:

```text
Server JAR not found:

servers/survival/server.jar
```

The application should not silently report that the server started.

---

# JVM Arguments

Advanced users can provide additional Java Virtual Machine arguments.

Example:

```text
JVM Arguments

[ -XX:+UseG1GC ]
```

MinePort places these arguments before:

```text
-jar
```

Conceptually:

```text
java
-Xms1G
-Xmx4G
-XX:+UseG1GC
-jar
server.jar
nogui
```

---

# Be Careful With JVM Flags

Invalid JVM arguments can prevent Java from starting.

Example:

```text
Unrecognized VM option
```

If the server stops working after changing JVM arguments, remove the recently added flags and try again.

MinePort should not silently insert large collections of "performance flags" without the user's knowledge.

---

# Server Arguments

Server arguments are placed after the JAR.

The default Minecraft server argument is commonly:

```text
nogui
```

Example:

```text
Server Arguments

nogui
```

Result:

```text
java -Xms1G -Xmx4G -jar server.jar nogui
```

---

# Why `nogui`?

Minecraft's built-in Java GUI is unnecessary when MinePort already provides its own console and controls.

Using:

```text
nogui
```

keeps server management inside MinePort.

---

# Startup Command Preview

MinePort can display a read-only preview of the resulting startup command.

Example:

```text
Startup Command

"C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe"
-Xms1G
-Xmx4G
-jar
server.jar
nogui
```

Or displayed on one line:

```text
"C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe" -Xms1G -Xmx4G -jar server.jar nogui
```

---

## Important

The preview is for visibility only.

MinePort should not execute the entire command as an untrusted shell string.

Internally, process arguments should be constructed as a list.

Conceptually:

```python
[
    java_path,
    "-Xms1G",
    "-Xmx4G",
    "-jar",
    "server.jar",
    "nogui",
]
```

---

# Why Avoid Shell Execution?

Passing process arguments directly is safer and avoids unnecessary shell parsing.

MinePort should avoid:

```python
shell=True
```

unless there is a specific and justified reason.

Minecraft console commands are also sent directly to Java stdin instead of being executed by the operating system shell.

---

# Saving Configuration

After changing startup settings, select:

```text
Save Configuration
```

MinePort writes the values to the selected server's configuration.

Example:

```text
servers/survival/server.cfg
```

---

# Example `server.cfg`

```ini
java_path=C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

---

# Configuration Per Server

Every MinePort server can have different startup settings.

Example:

```text
Survival
Java 21
4 GB RAM
25565
```

```text
Development
Java 21
2 GB RAM
25566
```

```text
Legacy Test
Different Java runtime
2 GB RAM
25567
```

Changing one server's startup configuration must not modify another server.

---

# Configuration Persistence

MinePort stores startup settings locally.

Closing and reopening the application should preserve:

* Java path
* memory configuration
* JAR filename
* JVM arguments
* server arguments

The user should not need to configure the same server again after every restart.

---

# Changing RAM

To increase maximum memory:

```text
Maximum Memory

4 GB
```

change it to:

```text
6 GB
```

Save the configuration.

The new value applies the next time the Java process starts.

---

## Restart Required

Changing:

```text
Xms
Xmx
Java path
JVM arguments
Server JAR
```

does not modify the already running Java process.

Restart the Minecraft server for the new startup configuration to take effect.

---

# Changing Java

Select another Java executable and save.

Example:

```text
Old
Java 17

New
Java 21
```

The new runtime is used the next time the server starts.

---

# Changing Server Software

MinePort may later support multiple server software providers.

Examples:

```text
Vanilla
Paper
Fabric
NeoForge
```

Changing the configured server JAR can effectively change the server software.

This should be handled carefully.

---

# Minecraft Version Changes

Changing Minecraft versions can affect world compatibility.

Upgrading may perform world conversions.

Downgrading can cause serious problems.

Possible consequences include:

* missing blocks
* corrupted chunks
* lost entities
* unsupported world format
* startup failure

---

## Recommended Procedure

Before changing Minecraft version:

```text
Stop Server
      ↓
Create Backup
      ↓
Download New Server JAR
      ↓
Verify Download
      ↓
Replace JAR
      ↓
Start Server
```

Never destroy the current working JAR before the replacement has been downloaded and verified.

---

# Port Configuration

The Minecraft network port itself normally belongs in:

```text
server.properties
```

Example:

```properties
server-port=25565
```

Do not confuse server port configuration with Java startup arguments.

---

# Startup Errors

## Java executable not found

MinePort may report:

```text
Java executable not found.
```

Verify the configured path.

Example:

```text
C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

---

## Invalid Java version

Minecraft may fail with an error related to class versions.

Verify that the selected Java release matches the Minecraft version requirements.

---

## Invalid JVM argument

Java may return:

```text
Unrecognized VM option
```

Remove or correct the invalid argument.

---

## Insufficient Memory

Java can fail if the configured heap cannot be reserved.

Example:

```text
Could not reserve enough space for object heap
```

Reduce:

```text
-Xmx
```

and try again.

---

## Xms Greater Than Xmx

A configuration such as:

```text
-Xms8G
-Xmx4G
```

is invalid.

MinePort should prevent:

```text
Initial Memory > Maximum Memory
```

---

# Safe Validation

Before saving, MinePort should validate settings such as:

```text
Java path exists
Server JAR exists
Xms > 0
Xmx > 0
Xms <= Xmx
Server directory exists
Arguments are valid strings
```

---

# Startup Configuration While Online

MinePort may allow editing startup settings while the server is running.

However, these changes only affect the next process start.

Example:

```text
Current process
-Xmx4G

Saved configuration
-Xmx6G
```

The running server remains at 4 GB until restarted.

---

# Restart After Changes

A convenient workflow is:

```text
Edit Startup Configuration
      ↓
Save
      ↓
Restart Server
```

MinePort then stops the current Java process gracefully and starts a new one using the updated configuration.

---

# Process Working Directory

MinePort must launch Java with the server instance directory as the working directory.

Example:

```text
servers/survival/
```

This ensures Minecraft correctly finds:

```text
server.properties
eula.txt
world/
logs/
libraries/
```

---

# Multiple Servers

Startup configuration belongs to the currently selected server.

Example:

```text
Survival ▼
```

may use:

```text
-Xmx4G
```

Switching to:

```text
Testing
```

may show:

```text
-Xmx2G
```

MinePort must never accidentally reuse the wrong server's Java path, JAR or memory configuration.

---

# Recommended Startup Test

After changing startup settings:

1. Select a test server.
2. Open **Startup Configuration**.
3. Set:

```text
Initial Memory
1 GB
```

4. Set:

```text
Maximum Memory
2 GB
```

5. Save.
6. Open **Console**.
7. Start the server.
8. Confirm Java starts.
9. Confirm MinePort displays the process PID.
10. Confirm RAM monitoring begins.
11. Stop the server normally.

If the process starts and stops correctly, the startup configuration is valid.

---

# Advanced Users

MinePort intentionally keeps advanced JVM configuration available without forcing it on normal users.

A beginner should be able to run a server using:

```text
Java
RAM
server.jar
nogui
```

An advanced administrator may additionally customize:

```text
JVM arguments
server arguments
alternative server software
```

The interface should support both without becoming unnecessarily complicated.

---

## Next Step

MinePort can manage more than one server instance.

Learn how instance isolation, server selection and port separation work:

➡️ **[[Multiple Servers]]**
