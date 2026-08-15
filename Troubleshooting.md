This page covers common problems that may occur while installing, configuring or running Minecraft servers through MinePort.

MinePort should always prefer displaying the **real underlying error** instead of hiding it behind generic messages.

When something fails, the first places to check are:

```text
MinePort Console
Minecraft Console
Application Logs
Minecraft logs/latest.log
```

---

## Quick Diagnostic Checklist

Before investigating a more complex issue, verify:

* MinePort starts without an exception
* Java is installed
* The configured Java path exists
* `server.jar` exists
* The Minecraft EULA was accepted
* The configured server port is available
* Enough memory is available
* The server directory is writable
* Startup arguments are valid

---

# MinePort Does Not Start

Run MinePort from a terminal:

```bash
python -m app.main
```

This allows Python and Flet errors to remain visible.

If MinePort closes immediately, inspect the traceback.

---

## Python Not Found

Example:

```text
'python' is not recognized as an internal or external command
```

Verify Python installation:

```bash
python --version
```

or:

```bash
py --version
```

MinePort development builds require a supported Python installation.

---

# Missing Dependencies

Example:

```text
ModuleNotFoundError: No module named 'flet'
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If you are using a virtual environment, make sure it is activated first.

Windows:

```bash
.venv\Scripts\activate
```

---

# Flet UI Errors

MinePort uses Flet for its desktop interface.

If the application reports an error such as:

```text
Unhandled error in main() handler
```

read the traceback carefully.

Common causes include:

* incompatible Flet API
* dependency version mismatch
* invalid control parameters
* updating a control before it is mounted
* old code written for another Flet version

---

## Control Must Be Added to the Page First

Example:

```text
RuntimeError:
ServerStatusCard(...) Control must be added to the page first
```

This usually means a Flet control attempted to call:

```python
control.update()
```

before it was attached to a page.

The correct solution is to fix the control lifecycle.

Do not hide the problem using:

```python
try:
    control.update()
except RuntimeError:
    pass
```

Lifecycle-dependent operations should run only after the control has been mounted.

---

## Unexpected Keyword Argument

Example:

```text
TypeError:
Button.__init__() got an unexpected keyword argument 'text'
```

This usually indicates MinePort is using an API incompatible with the installed Flet version.

Check:

```bash
python -c "import flet as ft; print(ft.__version__)"
```

The source code and dependency configuration should target the same Flet API.

---

# Java Not Found

MinePort may report:

```text
Java executable not found.
```

Check Java manually:

```bash
java -version
```

If Windows cannot find Java, either install a compatible runtime or configure MinePort with the full Java executable path.

Example:

```text
C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

---

# Wrong Java Version

Minecraft versions may require specific Java releases.

A common error is:

```text
UnsupportedClassVersionError
```

This usually means the server was compiled for a newer Java version than the runtime being used.

Select a compatible Java runtime in:

➡️ [[Startup Configuration]]

---

# `server.jar` Missing

MinePort cannot start a server if the configured JAR does not exist.

Expected location:

```text
servers/<server>/server.jar
```

Example:

```text
servers/survival/server.jar
```

If it is missing, recreate or re-download the server executable.

---

# Server JAR Download Failed

Possible causes:

* connection interrupted
* remote service unavailable
* firewall interference
* DNS failure
* invalid metadata
* disk write failure

MinePort should download to a temporary file first.

Example:

```text
server.jar.part
```

Only after successful completion and verification should it become:

```text
server.jar
```

---

# Invalid Server JAR

Symptoms may include:

```text
Invalid or corrupt jarfile server.jar
```

Possible causes:

* incomplete download
* damaged file
* incorrect file selected as server executable

Delete the invalid temporary file and download the server again.

---

# EULA Error

Minecraft may display:

```text
You need to agree to the EULA in order to run the server.
```

Check:

```text
eula.txt
```

Expected content after explicit user acceptance:

```properties
eula=true
```

MinePort should never silently accept the EULA without confirmation.

---

# Server Starts and Immediately Stops

Inspect the console output.

Common causes include:

```text
Wrong Java version
Invalid JVM arguments
Missing server.jar
EULA not accepted
Port conflict
Memory allocation failure
Minecraft configuration error
Plugin or mod failure
```

The final lines before Java exits are usually the most useful.

---

# Failed to Bind to Port

Example:

```text
FAILED TO BIND TO PORT
```

or:

```text
Address already in use
```

Another program is already using the configured Minecraft port.

Default:

```text
25565
```

Choose another port:

```text
25566
```

or stop the process currently using the original port.

---

## Windows Port Check

You can inspect port usage with:

```bash
netstat -ano | findstr :25565
```

The last number is the PID using the port.

---

# Server Is Running but Players Cannot Connect

First determine whether the player is connecting locally or remotely.

For local testing, try:

```text
localhost
```

or:

```text
127.0.0.1
```

If another computer on the same network is connecting, use the host machine's local network IP.

Public internet access may require:

* router port forwarding
* firewall configuration
* public IP connectivity
* future MinePort tunneling features

MinePort's base local mode does not automatically make a server publicly reachable.

---

# Windows Firewall

Windows may ask whether Java should be allowed through the firewall.

If local network players cannot connect, verify firewall rules for the Java executable.

Do not disable the entire firewall just to fix Minecraft connectivity.

---

# Server Uses Too Much RAM

MinePort may show:

```text
RAM
6.8 GB / 8 GB
```

Possible causes include:

* many loaded chunks
* high view distance
* plugins
* mods
* large player count
* memory leaks in server software or plugins

Increasing RAM is not always the correct fix.

Investigate the actual server workload.

---

# Java Cannot Reserve Memory

Example:

```text
Could not reserve enough space for object heap
```

The configured:

```text
-Xmx
```

value may be too high for available system memory.

Reduce maximum memory.

---

# Server CPU Usage Is High

Minecraft can heavily use CPU during:

* startup
* chunk generation
* world generation
* large redstone systems
* many entities
* plugin workloads
* mod workloads
* autosaves

Check MinePort's process metrics and observe whether usage remains high after startup.

---

# MinePort CPU Usage Is High

MinePort itself should remain lightweight compared with the Minecraft Java process.

If the desktop application consumes excessive CPU:

* check for aggressive polling loops
* ensure charts are not rebuilt continuously
* ensure the entire page is not recreated every second
* inspect console update frequency
* inspect filesystem scanning loops

Only controls whose values changed should be updated.

---

# Console Is Empty

If Start was clicked but no Minecraft output appears:

1. Verify Java process creation.
2. Verify `stdout` is captured.
3. Verify the process is still running.
4. Verify console reader thread/queue is active.
5. Inspect application logs.

MinePort should capture the real process output.

A message such as:

```text
Server started
```

by itself is not proof that Minecraft actually started.

---

# Console Shows Duplicate Lines

Duplicate output can happen if:

* more than one stdout reader exists
* callbacks are registered twice
* the same buffer is appended in multiple places
* an internal MinePort message duplicates Java output

Each Java output line should normally be processed once.

---

# Commands Do Not Work

Try:

```text
list
```

If nothing happens:

* confirm Java is still running
* confirm stdin is connected
* confirm stdin is writable
* flush after writing
* confirm Minecraft completed startup

Conceptually:

```python
process.stdin.write("list\n")
process.stdin.flush()
```

---

# Restart Creates Two Servers

This is a serious process-management bug.

Restart must perform:

```text
Stop current process
       ↓
Wait for Java to exit
       ↓
Start new process
```

MinePort must not launch another Java process while the previous instance is still active.

---

# Stop Does Not Work

MinePort should first send:

```text
stop
```

through Minecraft stdin.

If the process remains active, wait for the configured graceful shutdown timeout.

Force termination should only be used as a last resort.

---

# Server Crashed

A crashed instance should preserve:

* console output
* exit code
* process information
* Minecraft logs

Example:

```text
CRASHED

Exit Code
1
```

Inspect:

```text
logs/latest.log
```

and the MinePort console.

---

# World Does Not Load

Possible causes:

* damaged world data
* incompatible Minecraft version
* version downgrade
* incorrect `level-name`
* world copied incorrectly

Never experiment on the only copy of an important world.

Create a backup first.

---

# World Corruption

Possible signs include:

* server crashes while loading chunks
* missing regions
* invalid NBT errors
* world fails to start after version changes

Stop the server immediately and restore from a known working backup when possible.

---

# Minecraft Version Changed and Server Broke

Minecraft upgrades can migrate world data.

Downgrades are especially risky.

If a server fails after changing version:

1. Stop the server.
2. Restore the previous JAR.
3. Restore a backup if necessary.
4. Start using the previous Minecraft version.

Never assume worlds are safely reversible between versions.

---

# File Manager Cannot Open a File

Possible causes:

* unsupported binary file
* file too large
* permission denied
* file locked
* file removed externally

Use:

```text
Open in Explorer
```

for files that MinePort cannot safely edit internally.

---

# Permission Denied

Windows may reject file operations when:

* another program owns the file
* antivirus blocks the operation
* MinePort lacks filesystem permission
* directory is read-only

Check the actual path and operating-system permissions.

---

# File Changed Externally

Minecraft and plugins can modify files while MinePort is open.

If a file changed after the editor loaded it, reload the latest version before overwriting it.

---

# Wrong Files Appear After Switching Servers

This indicates server-context isolation is broken.

Each selected server must have its own:

```text
directory
console
process
metrics
startup configuration
```

See:

➡️ [[Multiple Servers]]

---

# Metrics Stay at Zero

If Minecraft is running but CPU and RAM remain at zero:

* verify MinePort has the correct Java PID
* confirm the process still exists
* verify psutil can access the process
* ensure metrics are not reading the MinePort process instead of Java

Metrics must target the selected server's Java process.

---

# Incorrect RAM Value

MinePort should display actual process memory usage separately from configured maximum memory.

Example:

```text
RAM
2.3 GB / 4 GB
```

where:

```text
2.3 GB
```

is current usage and:

```text
4 GB
```

is configured `Xmx`.

---

# Application Configuration Is Corrupted

If a local MinePort configuration file becomes invalid, avoid immediately deleting server directories.

MinePort metadata and Minecraft server data are different things.

For example:

```text
data/servers.json
```

may contain MinePort instance metadata, while:

```text
servers/survival/
```

contains the actual Minecraft server.

Always preserve the server directory.

---

# Reporting a Bug

When opening a MinePort issue, include:

```text
MinePort version
Operating system
Python version
Flet version
Java version
Minecraft version
Relevant traceback
Relevant console output
Steps to reproduce
```

Do not include:

* private tokens
* passwords
* personal files
* private IP information unless necessary
* world data unless explicitly needed

---

## Useful Version Commands

Python:

```bash
python --version
```

Flet:

```bash
python -c "import flet as ft; print(ft.__version__)"
```

Java:

```bash
java -version
```

---

# Before Opening an Issue

Try to reproduce the issue with a temporary test server.

If the problem only occurs with a specific plugin, mod or custom server build, mention that clearly.

---

## Next Step

Want to understand how MinePort is built internally?

Continue to:

➡️ **[[Architecture]]**
