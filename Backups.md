Minecraft worlds contain hours, months or even years of progress.

MinePort's backup system is designed to make protecting server data simple and predictable.

A backup can preserve:

* Worlds
* Server configuration
* Player data
* Plugin configuration
* Mod configuration
* Whitelists
* Operator data
* Other server files

---

# Backup Overview

MinePort may provide a dedicated **Backups** interface.

Example:

```text
Backups

survival_2026-08-15_04-30-00.zip
842 MB
15 Aug 2026 04:30

survival_2026-08-15_03-30-00.zip
839 MB
15 Aug 2026 03:30

[ Create Backup ]
```

---

# Why Backups Matter

Minecraft servers continuously modify world files.

Problems can occur because of:

```text
Unexpected shutdown
Disk failure
Plugin bug
Mod bug
Bad update
World corruption
Accidental deletion
Version downgrade
Administrator mistake
```

A recent backup can turn a disaster into a five-minute restore.

---

# Manual Backup

Users should be able to click:

```text
Create Backup
```

MinePort then creates an archive of the selected server.

---

# Backup Naming

Example:

```text
survival_2026-08-15_04-30-00.zip
```

The filename contains:

```text
Server Name
Date
Time
```

This makes backups easy to identify outside MinePort.

---

# Backup Directory

Backups may be stored under:

```text
backups/
```

Example:

```text
backups/
└── survival/
    ├── survival_2026-08-15_03-30-00.zip
    └── survival_2026-08-15_04-30-00.zip
```

Keeping backups outside the active world directory makes accidental server deletion less dangerous.

---

# Offline Backup

The safest basic backup is created while Minecraft is stopped.

Flow:

```text
Stop Server
     ↓
Create Backup
     ↓
Start Server
```

When Java is offline, Minecraft cannot modify world files while MinePort copies them.

---

# Online Backup

Stopping a production server every time a backup is created may not be practical.

MinePort may support safe online backups.

---

## Online Backup Flow

Conceptually:

```text
save-off
     ↓
save-all flush
     ↓
Wait for save
     ↓
Create archive
     ↓
save-on
```

---

# `save-off`

The command:

```text
save-off
```

temporarily disables automatic world saving.

---

# `save-all flush`

Then MinePort sends:

```text
save-all flush
```

forcing Minecraft to write pending world data to disk.

---

# Create Archive

After the flush completes, MinePort copies the server files into the backup archive.

---

# `save-on`

After backup creation, MinePort must send:

```text
save-on
```

to restore normal Minecraft saving.

---

# Critical Requirement

Even if backup creation fails:

```text
save-on
```

must still be attempted.

Conceptually:

```python
try:
    create_backup()
finally:
    send_command("save-on")
```

Leaving a server indefinitely in `save-off` mode could cause future progress not to be written normally.

---

# Backup Progress

Large worlds can take time to archive.

MinePort should display progress.

Example:

```text
Creating Backup

Klassic SMP

██████████████░░░░░░ 72%

621 MB / 862 MB

Elapsed
18s
```

The desktop interface must remain responsive.

---

# Compression

MinePort may use ZIP or another portable archive format.

The initial priority should be:

```text
Reliable
Recoverable
Simple
Portable
```

rather than chasing maximum compression ratios.

---

# What Should Be Included?

A full server backup may include:

```text
world/
world_nether/
world_the_end/
server.properties
server.cfg
ops.json
whitelist.json
plugins/
mods/
config/
```

depending on server software.

---

# Files That May Be Excluded

Some files do not always need to be included.

Examples:

```text
logs/
cache/
temporary files
server.jar
libraries/
```

The exact backup policy may be configurable.

---

# Full Backup

A full backup prioritizes maximum recoverability.

Example:

```text
Include almost entire server directory
```

This uses more storage but simplifies restoration.

---

# World-Only Backup

Future MinePort versions may support:

```text
World Only
```

which focuses on world/player data.

This can reduce backup size significantly.

---

# Configuration Backup

Another possible mode:

```text
Configuration Only
```

could preserve:

```text
server.properties
server.cfg
plugins configuration
mods configuration
whitelist
operators
```

without copying large world region files.

---

# Backup List

MinePort should display:

```text
Name
Created
Size
Type
```

Example:

```text
survival_2026-08-15_04-30-00.zip

Created
15 Aug 2026 04:30

Size
842 MB

Type
Full
```

---

# Restore Backup

Select a backup and click:

```text
Restore
```

MinePort should require the server to be offline.

---

# Why Restore Requires Offline Server

Restoring files while Minecraft is running can create severe inconsistencies.

Minecraft may overwrite restored files while MinePort is replacing them.

Safe flow:

```text
Stop Server
     ↓
Restore Backup
     ↓
Start Server
```

---

# Pre-Restore Backup

Before overwriting the current server, MinePort should automatically create a recovery backup when possible.

Example:

```text
pre-restore_2026-08-15_04-42-16.zip
```

This provides a way back if the user restores the wrong archive.

---

# Restore Confirmation

Example:

```text
Restore Backup?

Backup:
survival_2026-08-14_23-00-00.zip

Current server files will be replaced.

A safety backup will be created first.

[ Cancel ] [ Restore ]
```

---

# Safe Restore

MinePort should not directly destroy the current server before validating the backup.

A safer conceptual process:

```text
Validate Archive
      ↓
Create Safety Backup
      ↓
Extract To Temporary Directory
      ↓
Validate Extraction
      ↓
Replace Server Files
```

---

# Archive Path Traversal

Backup archives must be treated as potentially unsafe.

An archive containing:

```text
../../Windows/system32/example
```

must never be allowed to escape the restore directory.

Every extracted path must remain inside the target server folder.

---

# Corrupted Backup

MinePort should validate that an archive can be read before attempting restoration.

If invalid:

```text
Backup could not be restored.

The archive appears to be damaged.
```

The current server must remain untouched.

---

# Delete Backup

Users may delete old archives.

Example:

```text
Delete Backup?

survival_2026-07-01_03-00-00.zip
4.2 GB

[ Cancel ] [ Delete ]
```

Deleting a backup does not delete the active Minecraft server.

---

# Scheduled Backups

Future MinePort versions may support automatic schedules.

Examples:

```text
Every 30 minutes
Every hour
Every 6 hours
Every day
On server shutdown
Before Minecraft update
```

---

# Retention Policy

Automatic backups can quickly consume disk space.

MinePort may support policies such as:

```text
Keep latest 10 backups
```

or:

```text
Keep:

24 hourly
7 daily
4 weekly
```

---

# Disk Space Check

Before creating a large backup, MinePort should check available storage when practical.

Example:

```text
Estimated Backup Size
8.2 GB

Available Disk Space
5.1 GB

Not enough disk space.
```

---

# Backup Location

Future versions may allow selecting another local disk.

Example:

```text
Backup Location

D:\MinePort Backups\
```

This can be useful when Minecraft runs on an SSD but backups are stored on a larger HDD.

---

# External Drives

Backups may be stored on external drives.

MinePort should handle disconnected drives gracefully.

Example:

```text
Backup destination is unavailable.
```

It should not silently redirect important backups somewhere unexpected.

---

# Remote Backups

Cloud backup integration may be considered in the future.

Examples might include:

```text
S3-compatible storage
User-controlled remote server
Other backup providers
```

Remote backup support should remain optional.

---

# Privacy

Local backup archives remain on the user's machine.

MinePort should not upload backups without an explicit user action or configured remote backup feature.

---

# Server Version Updates

MinePort should strongly encourage backups before updating Minecraft.

Example:

```text
Minecraft Version Change

1.21.10
   ↓
1.21.11

Create a backup before continuing?

[ Create Backup and Update ]
```

---

# Downgrades

Downgrading Minecraft versions is particularly dangerous.

MinePort should display a stronger warning.

Example:

```text
WARNING

You are attempting to downgrade this server.

World data may not be compatible with the older version.

Creating a backup is strongly recommended.
```

---

# Plugin Updates

Future plugin-management functionality may also create automatic safety backups before significant changes.

---

# Modpack Changes

Modded servers are especially sensitive to:

```text
Removed mods
Changed world-generation mods
Changed dimensions
Changed registries
```

Creating backups before changing modpacks is strongly recommended.

---

# Backup Integrity

Future versions may store hashes for backup archives.

Example:

```text
SHA-256
f39ab...
```

This can help detect corruption.

---

# Backup Metadata

MinePort may store metadata such as:

```json
{
  "server": "survival",
  "created_at": "2026-08-15T04:30:00",
  "minecraft_version": "1.21.x",
  "type": "full",
  "size": 882837420
}
```

This makes the backup browser more informative.

---

# Backup Naming Conflicts

Timestamps normally prevent duplicate names.

MinePort should still safely handle collisions instead of overwriting an existing backup.

---

# Backup Failure

If creation fails, MinePort should show the actual reason.

Examples:

```text
Disk full
Permission denied
File disappeared
Archive write failed
Backup destination unavailable
```

A failed backup must never be displayed as successful.

---

# Recommended Backup Strategy

For an important Minecraft server:

```text
Frequent automatic backups
+
Backups before updates
+
Occasional backup on another disk
```

provides significantly better protection than relying on a single archive.

---

# The 3-2-1 Principle

For especially important worlds, administrators may choose to follow the common **3-2-1 backup principle**:

```text
3 copies of important data

2 different storage types

1 copy stored separately
```

MinePort can help with local backup creation, while users may choose how to store additional copies.

---

# Recommended Backup Test

Before trusting any backup system:

1. Create a temporary test server.
2. Generate a world.
3. Create a backup.
4. Change the world or configuration.
5. Stop the server.
6. Restore the backup.
7. Start Minecraft.
8. Confirm the previous state returned.

A backup system is only useful if restoration actually works.

---

## Next Page

MinePort's most ambitious future feature is making locally hosted servers publicly accessible without traditional port forwarding.

Continue to:

➡️ **[[Public Tunnel]]**
