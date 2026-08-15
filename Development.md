MinePort is an open-source project and contributions are welcome.

This page explains how to prepare a development environment, understand the codebase and submit changes.

---

# Development Stack

MinePort is primarily built with:

```text
Python
Flet
psutil
Minecraft Java Server
```

Additional libraries may be used for:

```text
HTTP requests
Testing
Configuration
Packaging
```

---

# Requirements

Recommended development environment:

```text
Python 3.12+
Git
Compatible Java runtime
Windows 10/11
```

Linux development support may improve over time.

---

# Clone the Repository

```bash
git clone https://github.com/AthilioDev/MinePort.git
```

Enter the project:

```bash
cd MinePort
```

---

# Create a Virtual Environment

Windows:

```bash
python -m venv .venv
```

Activate:

```bash
.venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

If the project uses editable installation:

```bash
pip install -e .
```

may also be supported.

---

# Run MinePort

```bash
python -m app.main
```

During development, launching from a terminal is recommended because Python tracebacks remain visible.

---

# Verify Python

```bash
python --version
```

---

# Verify Flet

```bash
python -c "import flet as ft; print(ft.__version__)"
```

MinePort's dependency files should specify a compatible Flet release.

---

# Verify Java

```bash
java -version
```

A Minecraft server cannot be fully tested without a compatible Java runtime.

---

# Project Structure

A typical MinePort repository may look like:

```text
MinePort/
├── app/
│   ├── main.py
│   ├── constants.py
│   │
│   ├── core/
│   │   ├── server_manager.py
│   │   ├── process_manager.py
│   │   ├── minecraft_api.py
│   │   ├── downloader.py
│   │   ├── java_manager.py
│   │   ├── metrics.py
│   │   └── backup_manager.py
│   │
│   ├── models/
│   ├── services/
│   ├── ui/
│   └── utils/
│
├── data/
├── docs/
├── tests/
├── servers/
├── requirements.txt
├── pyproject.toml
├── README.md
└── LICENSE
```

The exact structure may change as MinePort evolves.

---

# Code Style

Contributions should prioritize readability.

Prefer:

```text
Clear names
Small functions
Type hints
Explicit errors
Focused classes
Minimal hidden behavior
```

Avoid unnecessary abstractions.

MinePort should remain understandable to contributors without requiring knowledge of a massive framework architecture.

---

# Type Hints

Public functions and important internal APIs should use Python type hints where useful.

Example:

```python
def start_server(server_id: str) -> None:
    ...
```

---

# Exceptions

Catch specific exceptions when possible.

Prefer:

```python
except FileNotFoundError:
    ...
```

over:

```python
except Exception:
    pass
```

Never silently swallow errors that prevent MinePort from working correctly.

---

# Logging

Use the Python logging system for technical diagnostics.

Example:

```python
logger.exception("Failed to start Minecraft server")
```

User-facing UI messages should remain understandable.

---

# Testing

Run:

```bash
pytest
```

before submitting a pull request.

Core logic should be tested without requiring a graphical UI whenever possible.

---

# Compile Check

A quick syntax check:

```bash
python -m compileall app
```

This catches syntax errors across the application.

---

# Import Checks

Example:

```bash
python -c "import app.main; print('MinePort import OK')"
```

And:

```bash
python -c "from app.ui.flet_ui import main; print('Flet UI import OK')"
```

---

# Recommended Test Areas

Important areas include:

```text
Minecraft version parsing
Download verification
Java version detection
RAM argument generation
Configuration persistence
Path traversal protection
server.properties parsing
Process lifecycle
Multiple-server isolation
```

---

# Avoid Huge Download Tests

Automated tests should not download a full Minecraft server JAR every time.

Mock HTTP responses when testing download logic.

Real integration tests can be performed separately.

---

# UI Development

MinePort uses Flet.

When changing the interface:

* verify the installed Flet version
* avoid deprecated APIs
* do not assume examples from older versions still work
* test lifecycle behavior
* keep controls responsive

---

# Flet Compatibility

Before using a Flet control API you are unsure about, inspect the installed version.

Example:

```bash
python -c "import flet as ft, inspect; print(inspect.signature(ft.Button))"
```

This is better than guessing.

---

# Control Lifecycle

Do not call:

```python
self.update()
```

inside a custom control before it has been added to the page.

Operations requiring an attached page must follow Flet lifecycle rules.

---

# UI Performance

Do not rebuild the entire interface every second.

Bad pattern:

```python
page.controls.clear()
rebuild_everything()
```

for every metrics update.

Instead, update only:

```text
CPU value
RAM value
Uptime
Charts
Console
Status
```

---

# Console Development

The MinePort console must represent actual Java output.

Do not add fake Minecraft output merely to make the UI look active.

The output source should be the real Java subprocess.

---

# Test Console Interaction

Useful development commands:

```text
list
say MinePort test
save-all
stop
```

These are safe basic commands for validating stdin/stdout.

---

# Process Development

When editing ProcessManager, test:

```text
Start
PID available
stdout received
stdin works
stop works
exit code captured
restart works
```

---

# Avoid Shell Execution

Minecraft startup arguments should be passed directly to `subprocess`.

Avoid:

```python
shell=True
```

unless there is a very specific reason.

---

# Filesystem Development

Any feature that accesses server files must respect the server sandbox.

Suppose root is:

```text
servers/testing/
```

Then:

```text
../../Windows/
```

must never be accessible through MinePort.

---

# Security Tests

Test:

```text
../
..\
absolute paths
nested traversal
symlink escape
```

File operations must remain inside the selected server root.

---

# Development Server

Do not test dangerous changes against your only important Minecraft world.

Create a temporary MinePort instance such as:

```text
Development Test
```

using a separate port.

Example:

```text
25566
```

---

# Never Commit Server Data

Do not commit:

```text
server.jar
world/
logs/
plugins/
mods/
eula.txt
user player data
```

These belong to local Minecraft instances.

---

# Git Status

Before committing:

```bash
git status
```

Inspect every staged file.

---

# Branch Naming

Examples:

```text
feature/flet-console
feature/file-manager
fix/server-stop
fix/path-traversal
docs/wiki
refactor/process-manager
```

---

# Commit Messages

Clear commit messages are preferred.

Examples:

```text
feat: add real-time process metrics
```

```text
fix: prevent duplicate Java process on restart
```

```text
fix: validate file manager paths
```

```text
docs: expand server console wiki
```

---

# Pull Requests

A good pull request should explain:

```text
What changed
Why it changed
How it was tested
Any limitations
Relevant screenshots
```

For UI changes, screenshots are strongly encouraged.

---

# Bug Fix Pull Requests

Bug fixes should include reproduction information.

Example:

```text
Before:
Selecting a server raised a Flet lifecycle error.

After:
Status card initializes only after mounting.

Tested:
Windows 10
Python 3.x
Flet x.x
```

---

# Feature Pull Requests

Avoid combining many unrelated features into one enormous pull request.

Prefer focused contributions.

Example:

```text
PR 1
File Manager path validation

PR 2
File Manager text editor

PR 3
File Manager UI improvements
```

---

# Minecraft Compatibility

When changing version-handling code:

* do not hardcode a single release
* preserve version metadata logic
* verify Vanilla behavior
* avoid redistributing proprietary server files

---

# Server Software Providers

Future providers may include:

```text
Vanilla
Paper
Fabric
NeoForge
```

Keep provider-specific logic separated where practical.

Do not introduce an enormous abstraction layer before it is needed.

---

# Local-First Principle

New features should preserve MinePort's local-first nature when possible.

A feature should not suddenly require:

```text
Remote database
Mandatory account
Telemetry
Cloud backend
```

unless it is clearly optional and technically necessary.

---

# Future Online Services

Features such as a public MinePort tunnel may require remote infrastructure.

Those components should remain clearly separated from the base local server manager.

A user should still be able to run local Minecraft servers without using the optional service.

---

# Privacy

Contributions must not silently collect:

```text
Server files
World data
Console logs
Credentials
Tokens
Personal documents
```

Telemetry should not be introduced casually.

---

# Dependency Philosophy

New dependencies should provide meaningful value.

Before adding one, consider:

```text
Is it maintained?
Is it necessary?
Can Python/Flet already do this?
Does it significantly increase package size?
Does it create security risk?
```

Avoid dependency bloat.

---

# Performance

MinePort itself should remain lightweight.

Avoid:

* aggressive filesystem scanning
* sub-second unnecessary polling
* massive in-memory console buffers
* full UI rebuilds
* repeatedly reading entire log files
* unnecessary background threads

---

# Documentation

Update documentation when adding behavior that users need to understand.

Relevant areas include:

```text
README
Wiki
Troubleshooting
Architecture
Configuration examples
```

---

# Screenshots

UI screenshots can be stored under:

```text
docs/screenshots/
```

Possible files:

```text
console.png
files.png
startup.png
create-server.png
```

---

# Release Testing

Before a public release, validate at minimum:

```text
Fresh installation
Create server
Download server JAR
Start Minecraft
Console output
Command input
CPU metrics
RAM metrics
Stop
Restart
File Manager
Configuration persistence
Multiple servers
```

---

# Recommended Developer Smoke Test

1. Launch MinePort.
2. Create or select a test server.
3. Start it.
4. Wait for:

```text
Done
```

5. Send:

```text
list
```

6. Check CPU/RAM.
7. Open Files.
8. Open `server.properties`.
9. Return to Console.
10. Stop server.
11. Restart MinePort.
12. Verify the instance still exists.

---

# Contributions

Contributions are welcome in areas such as:

```text
UI/UX
Minecraft integration
Process management
Performance metrics
Testing
Documentation
Linux compatibility
Server software providers
Security
```

---

# Questions

Before implementing a large feature, consider opening an issue to discuss the design.

This helps avoid duplicated work and architectural conflicts.

---

## Next Step

Want to see where MinePort is going next?

Continue to:

➡️ **[[Roadmap]]**
