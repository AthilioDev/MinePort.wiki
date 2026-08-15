This guide walks you through installing **MinePort**, preparing Java and creating your first local Minecraft Java Edition server.

MinePort is designed to keep the process simple:

```text
Install MinePort
      ↓
Detect Java
      ↓
Create Server
      ↓
Choose Version
      ↓
Choose RAM
      ↓
Download server.jar
      ↓
Start Server
```

---

## Requirements

Before starting, make sure your system has the following:

### Operating System

MinePort currently targets:

* Windows 10
* Windows 11

Linux support may be expanded in future releases.

---

### Python

For development builds, MinePort requires:

```text
Python 3.12+
```

Check your installed version:

```bash
python --version
```

Example:

```text
Python 3.12.4
```

---

### Java

Minecraft Java Edition servers require a compatible Java runtime.

The required Java version depends on the Minecraft version you want to run.

MinePort attempts to detect installed Java runtimes automatically.

You can check Java manually with:

```bash
java -version
```

Example:

```text
openjdk version "21"
OpenJDK Runtime Environment
OpenJDK 64-Bit Server VM
```

If Java is not detected, MinePort can allow you to select the Java executable manually.

---

## Installation from Source

Clone the MinePort repository:

```bash
git clone https://github.com/AthilioDev/MinePort.git
```

Enter the project directory:

```bash
cd MinePort
```

---

## Create a Virtual Environment

Using a virtual environment is recommended for development.

### Windows

Create:

```bash
python -m venv .venv
```

Activate:

```bash
.venv\Scripts\activate
```

### Linux / macOS

Create:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

---

## Install Dependencies

Install the project dependencies:

```bash
pip install -r requirements.txt
```

MinePort currently relies on technologies such as:

* Flet for the desktop interface
* psutil for process and system metrics
* HTTP libraries for Minecraft metadata and downloads

---

## Start MinePort

Run:

```bash
python -m app.main
```

MinePort should open as a desktop application.

---

## First Launch

If no server instances exist yet, MinePort should present an option similar to:

```text
Create Your First Server
```

Select it to begin the server creation process.

---

## Create Your First Server

The creation dialog asks for the main server settings.

### Server Name

Choose a recognizable name.

Example:

```text
My Survival Server
```

MinePort creates a dedicated directory for the instance.

Example:

```text
servers/my-survival-server/
```

---

### Minecraft Version

Select the Minecraft version you want to run.

MinePort retrieves available Vanilla versions dynamically rather than relying on a permanently hardcoded list.

Example:

```text
Minecraft Version
1.21.x
```

---

### Memory Allocation

MinePort detects the amount of RAM installed on your system and allows you to configure the maximum memory allocated to Minecraft.

Example:

```text
System RAM
16 GB

Server Memory
4 GB
```

MinePort should avoid allocating all available system memory to Minecraft.

A reasonable amount of memory must remain available for:

* Windows or Linux
* MinePort itself
* Java overhead
* background applications

---

### Server Port

The default Minecraft Java Edition port is:

```text
25565
```

For your first server, leaving the default is usually appropriate.

When creating multiple servers, each simultaneously running instance must use a different port.

Example:

```text
Server 1
25565

Server 2
25566
```

---

## Minecraft EULA

Before MinePort can create a runnable Minecraft server, you must accept the Minecraft EULA.

The creation dialog should include an explicit confirmation.

Example:

```text
[ ] I have read and accept the Minecraft EULA.
```

MinePort should not silently accept the EULA on your behalf.

After acceptance, the server directory can contain:

```text
eula.txt
```

with:

```properties
eula=true
```

---

## Server Download

After confirming the server settings, MinePort downloads the selected Vanilla Minecraft server JAR.

The resulting structure may look like:

```text
servers/
└── my-survival-server/
    ├── server.jar
    ├── eula.txt
    └── server.cfg
```

On the first successful Minecraft launch, Minecraft itself creates additional files and directories.

Example:

```text
libraries/
logs/
versions/
world/
server.properties
ops.json
whitelist.json
banned-players.json
banned-ips.json
```

---

## Start the Server

Select the newly created server and open the **Console** page.

Click:

```text
Start
```

MinePort launches the Java process using the configured memory settings.

Conceptually:

```text
java -Xms1G -Xmx4G -jar server.jar nogui
```

MinePort should construct process arguments safely and execute Java directly rather than sending the command through a system shell.

---

## Wait for Minecraft to Finish Starting

The real-time console should begin showing output from the Java process.

Example:

```text
[Server thread/INFO]: Starting minecraft server version 1.21.x
[Server thread/INFO]: Loading properties
[Server thread/INFO]: Preparing level "world"
```

The server is ready when you see something similar to:

```text
Done (8.421s)! For help, type "help"
```

---

## Send Your First Command

Use the command field below the console.

Try:

```text
list
```

Minecraft should return the current player count.

You can also test:

```text
say Hello from MinePort!
```

The command is sent directly to the Minecraft process through stdin.

---

## Stop the Server Correctly

Do not force-close the Java process during normal operation.

Use MinePort's:

```text
Stop
```

button.

MinePort sends:

```text
stop
```

to the Minecraft console.

Minecraft then saves the world before exiting.

Typical output:

```text
Stopping the server
Saving players
Saving worlds
ThreadedAnvilChunkStorage: All dimensions are saved
```

---

## Server Directory

Each MinePort instance remains isolated inside its own folder.

Example:

```text
servers/
├── survival/
├── creative/
└── testing/
```

Do not manually mix files between instances unless you understand the consequences.

---

## Existing Minecraft Servers

If MinePort supports importing existing instances, use the corresponding import function instead of copying random files into another active server.

A typical existing server directory includes:

```text
server.jar
server.properties
eula.txt
world/
```

Always make a backup before importing or modifying an existing world.

---

## Common First-Launch Problems

### Java was not detected

Run:

```bash
java -version
```

If the command is not found, install a Java runtime compatible with the Minecraft version you want to use.

If Java is installed somewhere custom, select the executable manually through MinePort.

---

### Port already in use

If MinePort reports:

```text
Port 25565 is already in use.
```

another application or Minecraft server is already using that port.

Choose another port such as:

```text
25566
```

---

### Server immediately exits

Open the MinePort console and inspect the real Java output.

Common causes can include:

* incompatible Java version
* invalid JVM arguments
* missing server JAR
* invalid server configuration
* insufficient memory

Do not rely only on a generic "server failed" message. The actual Java output is the most useful diagnostic information.

---

### Server JAR download fails

Check:

* internet connection
* firewall rules
* temporary connectivity issues

MinePort should not leave a partially downloaded file pretending to be a valid server JAR.

Downloads should only become the active `server.jar` after successful completion and verification.

---

## Recommended First Test

After creating your first server:

1. Start it.
2. Wait for `Done`.
3. Send:

```text
list
```

4. Send:

```text
say MinePort test
```

5. Stop the server through MinePort.
6. Start it again.
7. Confirm the world loads normally.

If all of these work, your first MinePort server is ready.

---

## Next Step

Now that MinePort is installed and your first server can run:

➡️ Continue to **[[Creating a Server]]**

That page explains every server creation option in more detail.
