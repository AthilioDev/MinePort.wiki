Security is a core design requirement of **MinePort**.

MinePort manages Java processes, Minecraft server files, local configuration and potentially, in future versions, public network connectivity.

Because of that, the project must maintain clear boundaries between:

* Minecraft commands
* Operating-system commands
* Server files
* MinePort files
* Downloaded binaries
* Future remote services

---

## Security Principles

MinePort follows several basic principles:

```text
Never trust arbitrary paths
Never execute Minecraft commands through the system shell
Never silently execute downloaded files
Never collect credentials
Never expose server files outside their instance
Never enable remote access without explicit consent
```

---

# Process Execution

MinePort launches Minecraft using a Java subprocess.

Conceptually:

```python
subprocess.Popen(
    [
        java_path,
        "-Xms1G",
        "-Xmx4G",
        "-jar",
        "server.jar",
        "nogui",
    ],
    cwd=server_directory,
)
```

Arguments should be passed directly to the process.

MinePort should avoid:

```python
shell=True
```

unless a specific implementation genuinely requires it.

---

# Minecraft Commands

Commands entered in the MinePort console belong to Minecraft.

Example:

```text
say Hello
```

MinePort sends this to Java stdin.

Conceptually:

```python
process.stdin.write("say Hello\n")
process.stdin.flush()
```

It must **not** execute the command through:

```text
cmd.exe
PowerShell
bash
sh
```

---

# Why This Matters

A Minecraft command such as:

```text
say hello
```

must never become an operating-system command.

The console input is a Minecraft administration interface, not a shell.

---

# File Manager Sandbox

Each server has a dedicated filesystem root.

Example:

```text
C:\MinePort\servers\survival\
```

The MinePort File Manager must remain inside that directory.

---

## Path Traversal

Requests such as:

```text
../
../../
..\..\Windows
C:\
```

must be rejected.

A user browsing:

```text
servers/survival/
```

must not be able to escape into arbitrary system directories through MinePort.

---

# Resolved Paths

Path validation should use resolved filesystem paths rather than only checking strings.

Conceptually:

```text
Requested Path
      ↓
Resolve
      ↓
Verify descendant of server root
      ↓
Allow / Reject
```

---

# Symbolic Links

Symbolic links can potentially point outside a server directory.

MinePort should validate resolved destinations before performing sensitive operations.

This is especially important for:

* Reading
* Writing
* Renaming
* Deleting
* Extracting archives

---

# Server Separation

Suppose MinePort manages:

```text
servers/
├── survival/
└── testing/
```

Operations while `survival` is selected must not affect:

```text
testing/
```

Each instance requires isolated:

* File paths
* Process references
* Console buffers
* Metrics
* Configuration

---

# Download Security

MinePort downloads server software required for Minecraft instances.

Downloads should follow a safe process.

```text
Resolve expected download
        ↓
Download temporary file
        ↓
Verify
        ↓
Move into place
```

Example temporary filename:

```text
server.jar.part
```

Only after successful validation should MinePort create:

```text
server.jar
```

---

# Hash Verification

When official metadata provides a cryptographic hash, MinePort should verify it.

Example workflow:

```text
Downloaded SHA-1
      ↓
Expected SHA-1
      ↓
Compare
      ↓
Valid / Reject
```

A failed verification should prevent the JAR from becoming active.

---

# No Bundled Minecraft Binaries

MinePort should not commit Minecraft server binaries to the source repository.

Do not commit:

```text
server.jar
```

or other proprietary Minecraft files.

The application downloads required server software through the appropriate distribution process.

---

# Java Executable Validation

Before launching a server, MinePort should verify that the configured Java executable exists.

Example:

```text
C:\Program Files\Eclipse Adoptium\jdk-21\bin\java.exe
```

MinePort should not blindly execute arbitrary command strings stored inside configuration files.

---

# JVM Arguments

Advanced users may configure JVM arguments.

Example:

```text
-XX:+UseG1GC
```

MinePort should treat these as Java arguments, not shell expressions.

They should be tokenized and passed to Java without invoking an operating-system shell.

---

# Local Configuration

MinePort may store configuration under:

```text
data/
```

Examples:

```text
servers.json
settings.json
```

These files should contain MinePort configuration only.

They should not contain:

* Discord tokens
* Browser cookies
* User passwords
* Minecraft account credentials
* Authentication secrets unrelated to MinePort

---

# No Credential Collection

MinePort has no reason to inspect unrelated user credentials.

The project must not scan:

```text
Browser profiles
Discord databases
Authentication tokens
Cookies
Password stores
Unrelated application data
```

This behavior is outside the purpose of MinePort.

---

# Logging

Logs are useful for debugging but must remain responsible.

MinePort may log:

```text
Server started
Server stopped
Download failed
Java process exited
Configuration error
```

MinePort should avoid logging sensitive information unnecessarily.

---

# User-Supplied Paths

Whenever the user selects:

* Java executable
* Import directory
* Backup destination
* Server directory

MinePort should validate the resulting path before using it.

---

# Backup Restore Security

Restoring archives requires special care.

Malicious archives may contain entries such as:

```text
../../Windows/example
```

Archive extraction must prevent directory traversal.

Every extracted path must remain inside the target server directory.

---

# Destructive Operations

Operations such as:

```text
Delete Server
Delete World
Restore Backup
Replace server.jar
```

must require clear confirmation.

A server deletion should not happen from a single accidental click.

---

# Server Deletion

A permanent delete confirmation may require typing the server name.

Example:

```text
Delete "Survival"?

This will permanently delete the server files.

Type:
Survival

[ Cancel ] [ Delete Permanently ]
```

---

# Graceful Shutdown

MinePort should stop Minecraft through:

```text
stop
```

before considering process termination.

Immediate process killing may interrupt world writes.

Force Kill should remain a last-resort operation.

---

# Future Public Tunnel Security

The optional MinePort public tunnel introduces a much larger security boundary.

Future tunnel infrastructure should include:

* Authenticated clients
* Encrypted control connections
* Server ownership verification
* Rate limiting
* Connection limits
* Abuse detection
* Gateway isolation
* Revocable credentials

---

# Tunnel Authentication

A MinePort gateway must never allow anyone to claim an arbitrary server tunnel.

Conceptually:

```text
MinePort Client
      ↓
Authenticate
      ↓
Server ownership validation
      ↓
Tunnel registration
```

---

# Public Address Ownership

If MinePort supports:

```text
survival.mineport.example
```

only the owner of that MinePort instance should be allowed to register that address.

---

# Custom Domains

Future custom domain support must include ownership verification.

MinePort should not allow users to claim domains they do not control.

---

# Remote Management

Remote server administration is significantly more sensitive than public Minecraft traffic.

If introduced, remote management must require:

```text
Strong authentication
Encrypted connections
Authorization
Session expiration
Rate limits
Audit events
```

---

# Remote Console

Remote console access effectively grants Minecraft administrative control.

It should never be exposed anonymously.

---

# Remote File Manager

Remote filesystem access represents an even larger security boundary.

If implemented, it must preserve the same server-directory sandbox used locally.

Remote users must never gain access to arbitrary host-machine files.

---

# Reporting Security Issues

If you discover a vulnerability, please report it responsibly.

Examples include:

```text
Path traversal
Command injection
Arbitrary file write
Arbitrary file deletion
Unsafe archive extraction
Authentication bypass
Tunnel impersonation
Remote code execution
Unsafe process handling
```

Avoid publicly publishing working exploitation steps before maintainers have had reasonable time to investigate.

---

# Security Is Ongoing

Security is not a feature that becomes "finished."

As MinePort expands into:

```text
Remote management
Public tunneling
Plugin management
Automatic updates
```

new security boundaries will need dedicated review.

---

## Next Page

Learn what MinePort stores and what remains on your computer:

➡️ **[[Privacy]]**
