MinePort is designed around a simple principle:

> **Your Minecraft server belongs to you.**

The base MinePort desktop application is local-first.

Your Minecraft world, server configuration and Java process remain on your computer.

---

# Local Data

MinePort may create local application data such as:

```text
data/
servers/
logs/
backups/
```

This data exists to operate the application.

---

# Minecraft Server Data

Each Minecraft instance may contain:

```text
world/
logs/
server.properties
server.jar
ops.json
whitelist.json
banned-players.json
banned-ips.json
```

These files remain inside the local server directory.

---

# Worlds

MinePort does not require uploading your Minecraft world to operate locally.

Example:

```text
servers/survival/world/
```

remains on your machine.

---

# Player Data

Minecraft itself may store information about players inside server files.

MinePort does not need to send that information anywhere for normal local operation.

---

# Console Logs

Minecraft console output may be displayed inside MinePort.

Minecraft itself also writes logs under:

```text
logs/
```

These logs remain local unless the user explicitly shares or uploads them.

---

# Application Logs

MinePort may keep technical logs for diagnosing application problems.

Example:

```text
logs/app.log
```

They may contain information such as:

```text
Server started
Java executable not found
Download failed
Process exited
```

They should avoid unnecessary personal information.

---

# No Advertising

MinePort's local application is not designed around advertising.

The project should not require ad tracking to operate.

---

# No Mandatory Telemetry

The base application should work without silently transmitting analytics about user behavior.

Examples of unnecessary telemetry include:

```text
How often users start servers
Names of local servers
Installed plugins
World names
Minecraft usernames
File lists
Console history
```

MinePort should not transmit this information by default.

---

# No Credential Collection

MinePort must not collect unrelated credentials.

It has no reason to inspect:

```text
Browser passwords
Discord tokens
Cookies
Minecraft account passwords
Saved application credentials
```

---

# No Mandatory Account

Local MinePort functionality should not require an online account.

Users should be able to:

```text
Create Server
Start Server
Manage Files
View Console
Monitor Performance
```

without signing into a MinePort service.

---

# Optional Online Features

Some future features may require network services.

Examples:

```text
Public Tunnel
Remote Management
Update Checks
Custom Public Addresses
```

These features should remain clearly distinguishable from local functionality.

---

# Public Tunnel

If the user enables an optional public tunnel, MinePort necessarily needs to communicate with the tunnel infrastructure.

Possible information required may include:

```text
MinePort installation/session identity
Server tunnel identifier
Requested public address
Gateway connection information
Tunnel connection state
```

The actual Minecraft world does not need to be uploaded to provide a TCP tunnel.

---

# Traffic Through a Relay

With future tunnel functionality:

```text
Player
  ↓
MinePort Gateway
  ↓
Owner's Computer
```

Minecraft network traffic would pass through MinePort infrastructure.

Users must be clearly informed when this mode is enabled.

---

# What Still Runs Locally?

Even when a public relay is used:

```text
Minecraft Process
Owner's PC

CPU
Owner's PC

RAM
Owner's PC

World
Owner's PC

Plugins
Owner's PC

Server Files
Owner's PC
```

The gateway provides connectivity rather than Minecraft compute resources.

---

# Remote Management

If future remote management exists, additional account/session data may become necessary.

Examples:

```text
Authentication information
Device/session identifiers
Authorization data
Audit records
```

MinePort should document these requirements before enabling the feature.

---

# Transparency

If an optional feature transmits data externally, MinePort should clearly document:

```text
What is sent
Why it is required
Where it goes
How long it is retained
How users can disable it
```

---

# Update Checks

MinePort may eventually check whether a new version is available.

A simple update check should require very little information.

The project should avoid attaching unrelated tracking identifiers to update requests.

---

# Crash Reports

Automatic crash uploading should not be enabled silently.

If MinePort ever supports sending crash reports, users should be able to review or opt into the information being transmitted.

---

# Server Names

Server names can contain information chosen by users.

MinePort should treat them as local data unless a feature specifically requires a public identifier.

---

# Public Subdomains

A future public tunnel may allow something like:

```text
friends.mineport.example
```

The chosen public hostname is necessarily visible to MinePort infrastructure and internet clients using it.

Users should avoid putting private information into public hostnames.

---

# Custom Domains

If users configure:

```text
play.example.com
```

MinePort may need to store enough information to verify and route that domain.

This would be part of the optional public connectivity service.

---

# Backups

Local backups remain local by default.

Example:

```text
backups/
```

A future optional remote backup provider would require separate privacy documentation.

---

# Open Source

MinePort's open-source nature allows users and contributors to inspect how the application handles local data.

Privacy-sensitive functionality should remain understandable rather than being hidden behind opaque behavior.

---

# Removing MinePort

Uninstalling the application should not automatically delete Minecraft worlds.

Application removal and server-data deletion are different actions.

MinePort should make this distinction explicit.

---

# Deleting Server Data

If users explicitly choose:

```text
Delete Server Permanently
```

MinePort may remove that server's local files after confirmation.

That operation should never happen as a side effect of uninstalling the application.

---

# Data Ownership

The user controls their local server files.

MinePort should not claim ownership over:

```text
Worlds
Configuration
Plugins
Mods
Backups
Server logs
```

---

# Future Privacy Changes

If MinePort introduces features requiring more remote data, this page should be updated before those features become generally available.

Local-first operation should remain available whenever practical.

---

## Next Page

Protecting server data also means making recovery simple.

Continue to:

➡️ **[[Backups]]**
