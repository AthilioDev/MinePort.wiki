The **File Manager** lets you browse and manage the files of the currently selected Minecraft server without leaving MinePort.

Each MinePort server instance has its own isolated directory.

Example:

```text
servers/
└── survival/
    ├── server.jar
    ├── server.properties
    ├── server.cfg
    ├── eula.txt
    ├── logs/
    ├── libraries/
    ├── versions/
    └── world/
```

MinePort only exposes files belonging to the selected server instance.

---

## Opening the File Manager

Select a server and open:

```text
Files
```

or:

```text
File Manager
```

depending on the MinePort version.

The page displays the contents of that server's root directory.

Example:

```text
Survival Server

/home/server/

Name                   Size        Modified
------------------------------------------------
📁 libraries            --          Today
📁 logs                 --          Today
📁 versions             --          Today
📁 world                --          Today
📄 eula.txt              11 B        Today
📄 ops.json              2 B         Today
📄 server.jar            53.7 MB     Today
📄 server.properties     1.7 KB      Today
📄 whitelist.json        2 B         Today
```

---

# Server Root

Every server managed by MinePort has its own root directory.

Example:

```text
servers/survival/
```

The File Manager treats this directory as the highest accessible location for that server.

Users should not be able to navigate above it.

For example, this must never allow access to:

```text
C:\
C:\Users\
Desktop\
Documents\
```

through path traversal.

---

# Navigation

Double-click or select a folder to enter it.

Example:

```text
world/
```

may contain:

```text
world/
├── advancements/
├── data/
├── datapacks/
├── entities/
├── playerdata/
├── poi/
├── region/
├── stats/
├── level.dat
└── session.lock
```

---

## Breadcrumbs

MinePort can display the current location as a breadcrumb.

Example:

```text
server > world > datapacks
```

Selecting an earlier segment should navigate back to that directory.

Example:

```text
server > world > datapacks
         ↑
```

returns to:

```text
world/
```

---

# Refresh

Use:

```text
Refresh
```

to reload the current directory.

This is useful when Minecraft, a plugin or another application creates or modifies files while MinePort is open.

---

# Open Server Folder

MinePort can provide:

```text
Open Folder
```

or:

```text
Open in Explorer
```

On Windows, this opens the selected server directory in File Explorer.

Example:

```text
C:\...\MinePort\servers\survival\
```

This is useful when you need tools or operations that are not available inside the MinePort File Manager.

---

# Creating a Folder

Select:

```text
New Folder
```

Enter a name.

Example:

```text
plugins
```

MinePort creates:

```text
servers/survival/plugins/
```

if the name is valid.

---

## Invalid Folder Names

MinePort should reject names that could escape the server directory or produce unsafe paths.

Examples that should not be accepted:

```text
../
../../Windows
C:\
..\..\Desktop
```

---

# Creating a File

Select:

```text
New File
```

Enter a filename.

Example:

```text
notes.txt
```

MinePort creates:

```text
servers/survival/notes.txt
```

New text files can then be opened in the built-in editor.

---

# Renaming Files

Select a file or folder and choose:

```text
Rename
```

Example:

```text
notes.txt
```

becomes:

```text
server-notes.txt
```

MinePort should validate the new filename before applying the change.

---

# Deleting Files

Select the file or directory and choose:

```text
Delete
```

MinePort should ask for confirmation before permanently removing data.

Example:

```text
Delete "old-config.yml"?

This action cannot be undone.

[ Cancel ] [ Delete ]
```

---

## Dangerous Files

Extra caution should be used with important Minecraft files and directories.

Examples:

```text
world/
server.properties
server.jar
eula.txt
ops.json
whitelist.json
```

Deleting or modifying them can affect server operation.

---

# File Information

The File Manager can display information such as:

```text
Name
Type
Size
Modified
```

Example:

```text
server.properties

Type:
Properties file

Size:
1.7 KB

Modified:
15 Aug 2026 04:21
```

---

# File Sizes

Files should use readable units.

Examples:

```text
11 B
1.7 KB
53.7 MB
1.4 GB
```

Folders do not necessarily need to have their complete recursive size calculated immediately.

Large world directories can contain thousands of files, so calculating their full size every time the File Manager opens may be unnecessarily expensive.

---

# Built-in Text Editor

MinePort can open supported text files directly inside the application.

Typical supported formats include:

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

Possible future support may include additional text-based formats.

---

# Opening `server.properties`

Double-click:

```text
server.properties
```

MinePort opens it in the built-in editor.

Example:

```properties
#Minecraft server properties
motd=My MinePort Server
gamemode=survival
difficulty=normal
max-players=20
online-mode=true
server-port=25565
view-distance=10
simulation-distance=10
```

---

# Editor Layout

A typical editor layout may look like:

```text
server.properties

────────────────────────────────────────────

motd=My MinePort Server
gamemode=survival
difficulty=normal
max-players=20
server-port=25565

────────────────────────────────────────────

Unsaved changes

[ Reload ] [ Save ] [ Close ]
```

---

# Saving Changes

After modifying a text file, click:

```text
Save
```

MinePort writes the updated content to the selected file.

The editor should indicate whether there are unsaved changes.

Example:

```text
● Unsaved changes
```

After saving:

```text
✓ Saved
```

---

# Reload

Use:

```text
Reload
```

to discard unsaved changes and reload the file from disk.

MinePort should warn before discarding modified content.

Example:

```text
You have unsaved changes.

Reloading will discard them.

[ Cancel ] [ Reload ]
```

---

# Binary Files

MinePort should not attempt to open arbitrary binary files as text.

Examples:

```text
server.jar
level.dat
*.mca
*.class
*.png
*.zip
```

Instead, MinePort can display file information or offer to open the containing directory.

---

# Large Files

Very large text files can consume significant memory.

MinePort may limit built-in editing for extremely large files.

For example:

```text
latest.log
```

could become hundreds of megabytes on a heavily used server.

In that situation, MinePort may provide:

```text
Open externally
```

instead of loading the entire file into the editor.

---

# `server.properties`

One of the most important files available through the File Manager is:

```text
server.properties
```

Minecraft uses this file for server configuration.

Common settings include:

```properties
motd=My Server
gamemode=survival
difficulty=normal
hardcore=false
pvp=true
max-players=20
online-mode=true
server-port=25565
view-distance=10
simulation-distance=10
spawn-protection=16
enable-command-block=false
```

---

## Important

Some `server.properties` changes only take effect after restarting Minecraft.

After saving changes, restart the server if necessary.

---

# `server.cfg`

MinePort may also store:

```text
server.cfg
```

inside each server instance.

Unlike `server.properties`, this belongs to MinePort.

Example:

```ini
java_path=C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
jar=server.jar
xms=1G
xmx=4G
jvm_args=
server_args=nogui
```

For most users, this file should be managed through:

➡️ [[Startup Configuration]]

instead of being manually edited.

---

# EULA

The file:

```text
eula.txt
```

may contain:

```properties
eula=true
```

This indicates that the user accepted the Minecraft EULA when creating the server.

MinePort should never silently change this value from `false` to `true` without user consent.

---

# Operators

Minecraft stores operators in:

```text
ops.json
```

Example:

```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "PlayerName",
    "level": 4,
    "bypassesPlayerLimit": false
  }
]
```

For normal administration, using Minecraft's:

```text
op PlayerName
```

command is generally safer than manually editing the file while the server is running.

---

# Whitelist

Whitelist information is stored in:

```text
whitelist.json
```

MinePort's console can also manage this through commands.

Example:

```text
whitelist add PlayerName
whitelist remove PlayerName
whitelist list
```

Manual file editing while Minecraft is running may be overwritten by the server.

---

# Ban Files

Minecraft can maintain:

```text
banned-players.json
banned-ips.json
```

These are normally better managed through Minecraft commands.

Examples:

```text
ban PlayerName
pardon PlayerName
ban-ip 192.0.2.10
pardon-ip 192.0.2.10
```

---

# World Directory

The main world is commonly stored in:

```text
world/
```

This directory contains critical world data.

MinePort should treat it carefully.

Avoid manually deleting or modifying world files while the server is running.

---

# Do Not Edit Active World Files

Files such as:

```text
level.dat
region/*.mca
entities/*.mca
poi/*.mca
```

should not normally be manually modified while Minecraft is active.

Doing so may cause:

* lost progress
* corrupted chunks
* inconsistent world state

Stop the server before performing low-level world file operations.

---

# Logs

Minecraft logs are usually stored under:

```text
logs/
```

The current log is commonly:

```text
logs/latest.log
```

Older logs may be compressed.

Example:

```text
2026-08-15-1.log.gz
```

---

# Libraries

Modern Minecraft servers may create:

```text
libraries/
```

This contains runtime dependencies downloaded or extracted for the server.

Normal users should generally leave this directory alone.

---

# Versions

Minecraft can create:

```text
versions/
```

containing version-specific runtime files.

MinePort may display these files, but users normally do not need to edit them manually.

---

# Server JAR

The main server executable is:

```text
server.jar
```

MinePort downloads this during server creation for supported Vanilla versions.

Do not edit this file using the text editor.

---

# Replacing `server.jar`

Replacing the server JAR manually can change the server software or Minecraft version.

This should only be done when you understand the compatibility implications.

Possible consequences include:

* incompatible world versions
* startup failures
* plugin incompatibility
* Java version requirements changing

Back up the server first.

---

# File Manager While Server Is Running

Some files can safely be viewed while the server is online.

Examples:

```text
logs/latest.log
server.properties
plugin configuration files
```

However, not every file should be modified while Minecraft is running.

MinePort may display warnings for sensitive operations.

---

# Recommended Rule

When modifying important configuration or world files:

```text
Stop Server
     ↓
Edit Files
     ↓
Save
     ↓
Start Server
```

This reduces the chance of Minecraft overwriting your changes or conflicting with the editor.

---

# Path Security

MinePort's File Manager should be sandboxed to the selected server.

If the selected server root is:

```text
C:\MinePort\servers\survival\
```

then a requested path such as:

```text
..\..\Windows\
```

must be rejected.

---

## Path Traversal

MinePort should defend against:

```text
../
..\
absolute paths
unexpected symlinks
directory escapes
```

This is especially important if future MinePort features allow remote server management.

---

# Symlinks

Symbolic links can potentially point outside the selected server directory.

MinePort should validate resolved filesystem paths before reading, editing or deleting files.

The effective path must remain inside the server root.

---

# File Operations and Server Separation

Suppose MinePort manages:

```text
servers/
├── survival/
└── testing/
```

When:

```text
survival
```

is selected, the File Manager must not accidentally operate on:

```text
testing/
```

Every operation must be scoped to the active server instance.

---

# Multiple Servers

Switching the server selector should also switch the File Manager root.

Example:

```text
Survival ▼
```

shows:

```text
servers/survival/
```

Changing to:

```text
Testing
```

must show:

```text
servers/testing/
```

---

# Refresh After Server Startup

The first Minecraft startup creates many files automatically.

Before first launch:

```text
server.jar
eula.txt
server.cfg
```

After first launch:

```text
server.properties
world/
logs/
libraries/
versions/
ops.json
whitelist.json
```

If the File Manager was already open, use:

```text
Refresh
```

to see the newly generated files.

---

# File Manager Errors

## Permission denied

MinePort may display an error if Windows or the operating system refuses access to a file.

Possible causes include:

* another process locking the file
* insufficient permissions
* antivirus interference
* read-only files

---

## File not found

A file may have been removed or renamed by Minecraft or another program after the directory was loaded.

Use:

```text
Refresh
```

and try again.

---

## File changed externally

If a file changes on disk while it is open in MinePort, the editor may warn you before overwriting the newer version.

Example:

```text
This file was modified outside MinePort.

Reload the latest version before saving?
```

---

## Invalid filename

Windows does not allow certain characters in filenames.

MinePort should validate names before creating or renaming files.

---

# Recommended File Manager Test

To verify the MinePort File Manager:

1. Select a test server.
2. Open **Files**.
3. Confirm real Minecraft files are displayed.
4. Open:

```text
server.properties
```

5. Change:

```properties
motd=MinePort Test
```

6. Save the file.
7. Reload it.
8. Confirm the value persisted.
9. Start Minecraft.
10. Confirm the server still starts normally.

For testing destructive operations, use temporary files instead of important world data.

---

# Safety Tips

Before major file changes:

* stop the Minecraft server
* create a backup
* verify the selected server
* avoid deleting unfamiliar Minecraft files
* do not modify binary world data unless you know what you are doing

---

## Next Step

Now that you can manage your server files, learn how MinePort controls Java, memory and startup arguments:

➡️ **[[Startup Configuration]]**
