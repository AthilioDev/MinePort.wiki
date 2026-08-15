<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MinePort Plugin Marketplace</h1><h3>Discover. Verify. Install.</h3><p>Manage Minecraft server plugins directly from MinePort using trusted distribution providers.</p><hr><h2>Overview</h2><p>The <strong>MinePort Plugin Marketplace</strong> allows server administrators to discover and install Minecraft server plugins without manually browsing multiple websites, downloading random JAR files or moving files between folders.</p><p>Instead of maintaining a fake or hardcoded plugin catalog, MinePort connects to external distribution providers and retrieves current project information directly from their APIs.</p><pre><code class="language-text">MinePort
   │
   ├── Modrinth API
   │      ├── Search
   │      ├── Project metadata
   │      ├── Compatible versions
   │      ├── Download files
   │      └── File hashes
   │
   └── CurseForge API
          ├── Search
          ├── Categories
          ├── Minecraft versions
          ├── Project files
          └── Download URLs
</code></pre><p>The result is a plugin browser integrated directly into the server-management experience.</p><hr><blockquote><p>[!IMPORTANT]<br>MinePort does <strong>not maintain or redistribute the plugins displayed in the marketplace</strong>.</p><p>Projects remain hosted and distributed by their respective providers and authors.</p></blockquote><hr><h1>Marketplace Interface</h1><p>The Marketplace is available for the currently selected Minecraft server.</p><p>Conceptually:</p><pre><code class="language-text">┌─────────────────────────────────────────────────────────────────┐
│ PLUGINS                                                         │
├─────────────────────────────────────────────────────────────────┤
│ Provider      Server Software       Search                      │
│                                                                  │
│ All ▼         Paper ▼               LuckPerms...       Search   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│ LuckPerms            ViaVersion            EssentialsX          │
│ Permissions          Compatibility         Server tools         │
│                                                                  │
│ Downloads: 8M        Downloads: 7M         Downloads: 5M        │
│                                                                  │
│ [ View ] [ Install ] [ View ] [ Install ] [ View ] [ Install ] │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
</code></pre><hr><h1>Supported Providers</h1><p>MinePort currently integrates with two major Minecraft distribution platforms.</p>
Provider | Search | Installation | API Key
-- | -- | -- | --
Modrinth | Yes | Yes | Not required for normal public reads
CurseForge | Yes | Yes | Required

<hr><h1>Search Pagination</h1><p>Provider APIs may return more projects than can be shown at once.</p><p>MinePort may use pagination such as:</p><pre><code class="language-text">Showing 1 - 20

[ Previous ]   Page 1   [ Next ]
</code></pre><p>This prevents enormous search responses from freezing the interface.</p><hr><h1>Network Errors</h1><p>If a provider becomes unavailable, MinePort should report the provider failure instead of pretending no plugins exist.</p><p>Example:</p><pre><code class="language-text">Modrinth could not be reached.

Check your internet connection and try again.
</code></pre><p>or:</p><pre><code class="language-text">CurseForge authentication failed.

Verify your API key.
</code></pre><hr><h1>Provider Independence</h1><p>A failure from one provider should not destroy the entire marketplace.</p><p>Example:</p><pre><code class="language-text">Modrinth
✓ Connected

CurseForge
✕ Invalid API key
</code></pre><p>MinePort can continue using Modrinth.</p><hr><h1>Offline Mode</h1><p>The Marketplace requires internet connectivity for searches and downloads.</p><p>However:</p><pre><code class="language-text">Existing Minecraft Servers
Console
Files
Startup Configuration
Local Server Management
</code></pre><p>should continue working without marketplace connectivity.</p><p>The Marketplace is an additional feature, not a requirement for MinePort's core operation.</p><hr><h1>API Rate Limits</h1><p>External providers may restrict request volume.</p><p>MinePort should therefore avoid unnecessary API requests.</p><p>Good behavior includes:</p><pre><code class="language-text">Search only when required
Cache short-lived metadata
Avoid refreshing every second
Reuse resolved provider information
Use pagination
</code></pre><p>The Marketplace should never behave like an uncontrolled web crawler.</p><hr><h1>Modrinth User-Agent</h1><p>MinePort identifies itself when communicating with Modrinth.</p><p>Conceptually:</p><pre><code class="language-http">User-Agent: MinePort/&lt;version&gt;
</code></pre><p>This allows the provider to identify the software generating requests.</p><p>MinePort should not impersonate a browser or another application unnecessarily.</p><hr><h1>API Key Privacy</h1><p>The CurseForge API key belongs to the user or MinePort deployment configuring it.</p><p>MinePort should never transmit that key to:</p><pre><code class="language-text">Modrinth
Minecraft servers
Plugin authors
Discord
Analytics providers
</code></pre><p>It is used only when communicating with the service that requires it.</p><hr><h1>No Credentials Inside Server Files</h1><p>The CurseForge key should not be written to:</p><pre><code class="language-text">servers/&lt;name&gt;/
</code></pre><p>Minecraft plugins do not need the MinePort provider key.</p><hr><h1>Future Marketplace Features</h1><p>The current integration provides the foundation for much more.</p><p>Potential future features include:</p><h3>Installed Plugins</h3><pre><code class="language-text">Installed

LuckPerms
5.4.152
Up to date

ViaVersion
5.2.1
Update available
</code></pre><hr><h3>Automatic Update Detection</h3><p>MinePort could hash installed plugin files and compare them against provider metadata.</p><pre><code class="language-text">Installed JAR
     │
     ▼
Calculate Hash
     │
     ▼
Provider API
     │
     ▼
Identify Project
     │
     ▼
Check Latest Compatible Version
</code></pre><hr><h3>One-Click Updates</h3><pre><code class="language-text">ViaVersion

Installed
5.2.0

Available
5.2.1

[ View Changelog ] [ Update ]
</code></pre><hr><h3>Dependency Installation</h3><pre><code class="language-text">Plugin requires:

Vault
ProtocolLib

[ Install Dependencies ]
</code></pre><hr><h3>Plugin Backups</h3><p>Before replacing a JAR:</p><pre><code class="language-text">Current Plugin
      │
      ▼
Create Backup
      │
      ▼
Download Update
      │
      ▼
Verify
      │
      ▼
Replace
</code></pre><hr><h3>Rollback</h3><p>Future versions may allow:</p><pre><code class="language-text">Plugin History

5.2.1   Current
5.2.0   Previous
5.1.0

[ Roll Back ]
</code></pre><hr><h3>Changelog Viewer</h3><p>Provider changelogs could eventually appear directly inside MinePort.</p><pre><code class="language-text">ViaVersion 5.2.1

Changes

• Added support for ...
• Fixed ...
• Improved ...

[ Install Update ]
</code></pre><hr><h1>Provider Expansion</h1><p>The provider architecture makes future integrations possible.</p><p>Potential sources may be evaluated based on:</p><pre><code class="language-text">Public API quality
Project metadata
Download integrity
Compatibility metadata
Terms of service
Security model
Long-term reliability
</code></pre><p>MinePort should not add a provider simply because it has many downloadable JAR files.</p><hr><h1>Troubleshooting</h1><h2>Modrinth Returns No Results</h2><p>Check:</p><pre><code class="language-text">Minecraft version
Server software filter
Search query
Internet connection
</code></pre><p>Try broadening the query.</p><hr><h2>CurseForge Is Disabled</h2><p>CurseForge requires API authentication.</p><p>Configure:</p><pre><code class="language-text">MINEPORT_CURSEFORGE_API_KEY
</code></pre><p>and restart MinePort if necessary.</p><hr><h2>CurseForge Reports Unauthorized</h2><p>The key may be:</p><pre><code class="language-text">Missing
Invalid
Expired
Revoked
</code></pre><p>Verify the configured API key.</p><hr><h2>Installation Fails</h2><p>Possible causes include:</p><pre><code class="language-text">Network interruption
Provider unavailable
Disk permission error
No compatible version
Invalid download URL
Hash verification failure
plugins/ directory unavailable
</code></pre><p>MinePort should preserve the current server files when installation fails.</p><hr><h2>Hash Verification Failed</h2><p>MinePort should reject the downloaded file.</p><p>Do not rename the <code inline="">.part</code> file into the final plugin JAR.</p><p>Retry the download.</p><p>If verification repeatedly fails, report the provider/project information.</p><hr><h2>Plugin Installed but Does Not Appear</h2><p>Restart the Minecraft server.</p><p>Most plugin-based servers discover JAR files during startup.</p><hr><h2>Plugin Crashes the Server</h2><p>Remove the newly installed plugin and inspect:</p><pre><code class="language-text">logs/latest.log
</code></pre><p>Also inspect MinePort's real-time console.</p><p>A plugin being distributed through a supported provider does not guarantee compatibility with every Minecraft environment.</p><hr><h1>For Developers</h1><p>Marketplace provider logic should remain separate from Flet controls.</p><p>Recommended conceptual structure:</p><pre><code class="language-text">app/
├── core/
│   └── plugin_marketplace.py
│
└── ui/
    └── flet_ui.py
</code></pre><p>The core provider service handles:</p><pre><code class="language-text">HTTP
Search
Version selection
Downloads
Hashes
Provider normalization
</code></pre><p>The UI handles:</p><pre><code class="language-text">Search fields
Cards
Buttons
Progress
Messages
</code></pre><hr><h1>Provider Interface</h1><p>A future common interface may resemble:</p><pre><code class="language-python">class PluginProvider:
    def search(...):
        ...

    def versions(...):
        ...

    def resolve_download(...):
        ...

    def install(...):
        ...
</code></pre><p>This keeps provider-specific behavior isolated.</p><hr><h1>Security Requirements</h1><p>Any future marketplace contribution should preserve these rules:</p><pre><code class="language-text">HTTPS downloads
Provider-defined URLs
No shell execution
Safe filenames
Server-root sandbox
Temporary download files
Hash verification when available
Explicit user installation
No bundled API secrets
</code></pre><hr><h1>Privacy</h1><p>Searching providers necessarily sends search and compatibility information to those external services.</p><p>For example:</p><pre><code class="language-text">Search query
Minecraft version
Provider filters
</code></pre><p>may be transmitted when making a marketplace request.</p><p>Minecraft world files are not required for plugin discovery.</p><hr><h1>Marketplace Philosophy</h1><p>MinePort is not trying to become another plugin distribution platform.</p><p>The goal is simpler:</p><blockquote><p><strong>Bring trusted Minecraft distribution platforms into the server-management workflow without taking ownership away from the original authors and providers.</strong></p></blockquote><p>MinePort manages the installation experience.</p><p>The providers manage distribution.</p><p>The plugin authors own their projects.</p><p>The server owner remains in control.</p><hr><h2>MinePort Plugin Marketplace</h2><h3>Find it. Verify it. Install it.</h3><p><strong>No random JAR hunting required.</strong></p><hr><h2>Next Pages</h2><p>Continue reading:</p><p>➡️ <strong>[[File Manager]]</strong></p><p>➡️ <strong>[[Security]]</strong></p><p>➡️ <strong>[[Startup Configuration]]</strong></p><p>➡️ <strong>[[Roadmap]]</strong></p></body></html><!--EndFragment-->
</body>
</html>