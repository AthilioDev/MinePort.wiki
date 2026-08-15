The **Server Console** is the main control center for a Minecraft server running through MinePort.

From this page you can:

* Start the server
* Stop the server safely
* Restart the server
* View the real Minecraft console
* Send commands
* Monitor CPU usage
* Monitor RAM usage
* View process information
* Track uptime
* View basic player information

MinePort does not simulate console output.

The console should display the actual output produced by the Minecraft Java process.

---

## Console Overview

A typical MinePort console layout looks conceptually like this:

```text
┌───────────────────────┐   ┌──────────────────────────────────────────────┐
│ MinePort Server       │   │ Console                                      │
│                       │   │                                              │
│ ● ONLINE              │   │ [12:42:01 INFO]: Starting Minecraft...       │
│                       │   │ [12:42:03 INFO]: Loading properties           │
│ Minecraft: 1.21.x     │   │ [12:42:04 INFO]: Preparing level "world"     │
│ Java: 21              │   │ [12:42:12 INFO]: Done!                       │
│ PID: 18240            │   │                                              │
│                       │   │                                              │
│ CPU: 18.4%            │   │                                              │
│ RAM: 2.4 / 4 GB       │   │                                              │
│ Uptime: 01:14:21      │   │                                              │
│ Players: 2 / 20       │   └──────────────────────────────────────────────┘
│                       │
│ Start Restart Stop    │   $ Enter a command...                    Send
└───────────────────────┘

                            Memory Usage       CPU Usage
                            ────────────       ─────────
                               chart              chart
```

The exact interface may evolve between MinePort releases.

---

# Server Status

MinePort tracks the state of each server instance.

Common states include:

```text
OFFLINE
STARTING
ONLINE
STOPPING
CRASHED
```

---

## Offline

```text
● OFFLINE
```

The Minecraft Java process is not running.

Available actions normally include:

```text
Start
```

---

## Starting

```text
● STARTING
```

MinePort has started the Java process and Minecraft is still initializing.

During this stage the console may show:

```text
Starting minecraft server version 1.21.x
Loading properties
Preparing level "world"
Preparing spawn area
```

Do not assume the server is fully ready just because the Java process exists.

---

## Online

```text
● ONLINE
```

The Minecraft process is running.

A successful Minecraft startup normally reaches a message similar to:

```text
Done (8.421s)! For help, type "help"
```

At this point players can normally connect to the server.

---

## Stopping

```text
● STOPPING
```

MinePort has requested a graceful Minecraft shutdown.

The server may still be saving:

* players
* chunks
* dimensions
* world data

Do not force-close MinePort during this stage unless absolutely necessary.

---

## Crashed

```text
● CRASHED
```

The Java process exited unexpectedly.

MinePort should preserve the console output so the error can be inspected.

Possible causes include:

* invalid Java version
* plugin errors
* mod errors
* insufficient memory
* invalid JVM arguments
* corrupted server files
* port conflicts

---

# Starting a Server

Select your server and click:

```text
Start
```

MinePort launches the configured Java executable.

Conceptually:

```text
java -Xms1G -Xmx4G -jar server.jar nogui
```

The actual command depends on the server's [[Startup Configuration]].

---

## Working Directory

MinePort launches Java from inside the selected server directory.

Example:

```text
servers/survival/
```

This is important because Minecraft expects files such as:

```text
server.jar
server.properties
eula.txt
world/
```

to be relative to the server directory.

---

# Real-time Console

MinePort captures the actual standard output of the Minecraft process.

Typical output:

```text
[12:42:01] [ServerMain/INFO]: Starting minecraft server version 1.21.x
[12:42:02] [ServerMain/INFO]: Loading properties
[12:42:02] [Server thread/INFO]: Default game type: SURVIVAL
[12:42:03] [Server thread/INFO]: Starting Minecraft server on *:25565
[12:42:05] [Server thread/INFO]: Preparing level "world"
[12:42:12] [Server thread/INFO]: Done (9.735s)! For help, type "help"
```

This output comes from the Java process itself.

---

## Log Levels

MinePort may visually distinguish common log levels.

### INFO

Normal server activity.

```text
[INFO]: Preparing level "world"
```

### WARN

Potential issues that do not necessarily stop the server.

```text
[WARN]: Can't keep up! Is the server overloaded?
```

### ERROR

Errors from Minecraft, plugins, mods or Java.

```text
[ERROR]: Could not load plugin
```

Color highlighting in MinePort is visual only.

The original console output should remain unchanged in log files.

---

# Sending Commands

Use the command field below the console.

Example:

```text
$ list
```

Press:

```text
Enter
```

or click:

```text
Send
```

MinePort sends the command directly to the Minecraft process.

---

## Important

Commands are sent to Minecraft through Java stdin.

They are **not** executed through:

```text
CMD
PowerShell
Bash
```

This prevents Minecraft console commands from accidentally becoming operating-system shell commands.

---

# Useful Commands

## List players

```text
list
```

Minecraft returns the current connected player count.

Example:

```text
There are 2 of a max of 20 players online: Steve, Alex
```

---

## Send a server message

```text
say Hello everyone!
```

Players receive the message in-game.

---

## Save the world

```text
save-all
```

For a stronger immediate save:

```text
save-all flush
```

---

## Add a player to the whitelist

```text
whitelist add Steve
```

---

## Remove a player from the whitelist

```text
whitelist remove Steve
```

---

## Enable whitelist

```text
whitelist on
```

---

## Disable whitelist

```text
whitelist off
```

---

## Operator permissions

```text
op Steve
```

Remove operator:

```text
deop Steve
```

---

## Kick a player

```text
kick Steve
```

With a reason:

```text
kick Steve Server restart
```

---

## Stop

```text
stop
```

Normally you should use MinePort's **Stop** button instead of manually typing this command.

---

# Command History

MinePort may keep a local history of recently executed commands.

This makes repeated administrative commands faster to access.

Examples:

```text
list
save-all
whitelist list
say Restart in 5 minutes
```

Command history belongs to the MinePort interface and is separate from Minecraft's log files.

---

# Stopping the Server

Use:

```text
Stop
```

MinePort should first send:

```text
stop
```

to Minecraft.

Minecraft then performs its normal shutdown procedure.

Typical output:

```text
Stopping the server
Saving players
Saving worlds
Saving chunks for level 'ServerLevel[world]'
All dimensions are saved
```

Only after Java exits should the MinePort status become:

```text
● OFFLINE
```

---

## Why Graceful Shutdown Matters

Killing the Java process immediately can interrupt world writes.

This can increase the risk of:

* lost progress
* incomplete chunk saves
* corrupted world data

MinePort therefore prefers graceful shutdown.

---

# Force Kill

If Minecraft becomes completely unresponsive, MinePort may eventually provide a:

```text
Force Kill
```

action.

This should only be used when normal shutdown fails.

MinePort should display a warning before terminating Java forcefully.

---

# Restarting

Click:

```text
Restart
```

MinePort should perform:

```text
Send "stop"
      ↓
Wait for Java to exit
      ↓
Start Java again
```

It should never start a second Java process for the same server before the first one has finished shutting down.

---

# Process Information

MinePort can display runtime information about the Minecraft process.

Example:

```text
PID
18240

Java
21

CPU
17.3%

RAM
2.41 GB / 4 GB

Uptime
01:24:17
```

---

# PID

PID means:

```text
Process Identifier
```

It identifies the Java process created for the selected Minecraft server.

Example:

```text
PID: 18240
```

A new PID is normally assigned each time the server starts.

---

# CPU Usage

MinePort monitors the Minecraft Java process.

Example:

```text
CPU: 24.7%
```

This should represent the server process rather than simply displaying the entire computer's CPU usage.

CPU usage naturally changes depending on:

* player activity
* chunk generation
* entities
* redstone
* plugins
* mods
* world saves
* startup activity

---

# RAM Usage

MinePort can display both current Java memory usage and the configured maximum.

Example:

```text
RAM
2.41 GB / 4 GB
```

In this example:

```text
2.41 GB
```

is the current memory used by the process.

```text
4 GB
```

is the configured maximum memory.

---

# Memory Graph

MinePort can maintain a short history of memory usage.

Example:

```text
Memory Usage

4 GB ┤
     │
3 GB ┤                  ╭────
     │             ╭────╯
2 GB ┤       ╭─────╯
     │───────╯
1 GB ┤
     └────────────────────────
        Last 60 seconds
```

The graph should use real process metrics.

---

# CPU Graph

CPU history can also be displayed.

Example:

```text
CPU Usage

100% ┤
     │
 75% ┤
     │       ╭───╮
 50% ┤   ╭───╯   ╰──╮
     │───╯           ╰────
  0% └──────────────────────
          Last 60 seconds
```

The chart is intended to help identify spikes and unusual server load.

---

# Uptime

MinePort tracks how long the current Java process has been running.

Examples:

```text
42s
```

```text
18m 31s
```

```text
3h 12m 08s
```

The timer resets when the server process starts again.

---

# Disk Usage

MinePort may calculate the total size of the selected server directory.

Example:

```text
Disk
4.7 GB
```

This includes files such as:

* world data
* logs
* libraries
* server software
* plugins
* mods
* backups stored inside the instance

Because scanning a large world repeatedly can be expensive, disk usage does not need to update every second.

---

# Player Count

When available, MinePort can display:

```text
Players
2 / 20
```

The maximum player count normally comes from:

```text
server.properties
```

through:

```properties
max-players=20
```

The online player count can be obtained through Minecraft server information or console interaction.

MinePort should display an unknown value instead of inventing player data when it cannot determine the count.

---

# Console Buffer

Minecraft servers can generate enormous amounts of log output.

MinePort should avoid keeping unlimited console lines inside the interface.

A reasonable visible limit could be:

```text
5000 lines
```

Older lines can remain available through Minecraft log files.

---

# Auto Scroll

By default, MinePort can automatically keep the console positioned at the newest output.

Example:

```text
Auto Scroll: Enabled
```

When users manually inspect older logs, MinePort should avoid aggressively forcing them back to the bottom.

---

# Server Logs

Minecraft stores its own logs inside:

```text
logs/
```

For example:

```text
servers/survival/logs/latest.log
```

MinePort's live console and Minecraft's log files serve different purposes.

The live console is intended for immediate interaction.

The log files provide persistent historical information.

---

# Multiple Server Consoles

Each MinePort instance must maintain its own console state.

Example:

```text
Survival
Creative
Testing
```

Switching from:

```text
Survival
```

to:

```text
Testing
```

must not mix output from the two Java processes.

---

# Console Errors

## Nothing appears after Start

Check whether Java actually started.

MinePort should display the real process error instead of only saying:

```text
Server started
```

Possible causes include:

```text
Java executable not found
server.jar missing
invalid JVM arguments
permission error
```

---

## Server starts and immediately closes

Inspect the last console lines.

The Java process may have returned a non-zero exit code.

Common examples:

```text
UnsupportedClassVersionError
```

or:

```text
Failed to bind to port
```

---

## Address already in use

Minecraft may display an error similar to:

```text
FAILED TO BIND TO PORT
```

This usually means another application is already using the configured server port.

Check [[Startup Configuration]] and `server.properties`.

---

## Out of memory

Java or Minecraft may fail if insufficient memory is available.

Review the configured:

```text
-Xmx
```

value in [[Startup Configuration]].

---

## Console command does nothing

Confirm:

1. the server process is actually running
2. Minecraft has completed startup
3. stdin is still connected to the process
4. the command is valid

Try:

```text
list
```

as a basic test.

---

# Recommended Console Test

To validate a MinePort server console:

1. Select a server.
2. Click **Start**.
3. Confirm the PID appears.
4. Wait for:

```text
Done
```

5. Send:

```text
list
```

6. Confirm Minecraft responds.
7. Send:

```text
say MinePort console test
```

8. Watch CPU and RAM metrics change.
9. Click **Stop**.
10. Confirm Minecraft saves the world.
11. Confirm Java exits.
12. Confirm MinePort changes to:

```text
OFFLINE
```

If all steps succeed, the server console is operating correctly.

---

## Next Step

Now that you can control your server process, learn how to manage its files:

➡️ **[[File Manager]]**
