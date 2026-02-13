# OpenClaw - Mac Mini Setup Guide

---

## 0. Set a Static IP on the Mac Mini

> This is done through **macOS System Settings**, not the terminal.

1. Open **System Settings** > **Network** > **Wi-Fi** (or **Ethernet**, depending on your connection)
2. Click **Details...** on your active connection
3. Go to the **TCP/IP** tab
4. Change **Configure IPv4** to **Manually**
5. Set the following:
   - **IP Address**: `192.168.6.41` your IP
   - **Subnet Mask**: `255.255.255.0`
   - **Router**: `192.168.6.1` (your gateway/router IP)
6. Go to the **DNS** tab and add your DNS servers (e.g. `1.1.1.1`, `8.8.8.8`)
7. Click **OK** to apply

> Adjust the IP, subnet, and router values to match your network. The IP `192.168.6.41` is used throughout this guide.

---

## 1. Prevent Sleep & Server Power Settings

> The Mac Mini must stay awake 24/7 to run the OpenClaw gateway. Configure both System Settings (GUI) and `pmset` (CLI).

### A. System Settings (GUI)

1. Open **System Settings** > **Energy Saver** (or **Battery** > **Options** on laptops)
2. Set **Turn display off after** to **Never** (or a short time if headless -- the Mac stays awake either way with the settings below)
3. Enable **Prevent automatic sleeping when the display is off**
4. Enable **Wake for network access** (Wake on LAN)
5. Enable **Start up automatically after a power failure**

### B. Apply via pmset (CLI)

```bash
# Prevent system sleep entirely (0 = never)
sudo pmset -a sleep 0

# Prevent disk sleep
sudo pmset -a disksleep 0

# Prevent display sleep (set to 0 for never, or a few minutes if headless)
sudo pmset -a displaysleep 0

# Wake on network access (Wake on LAN)
sudo pmset -a womp 1

# Auto-restart after power failure
sudo pmset -a autorestart 1

# Auto-restart if the system freezes
sudo pmset -a restoredefaults 0
sudo pmset -a hibernatemode 0
```

### C. Verify settings:
```bash
pmset -g
```

**Expected key values:**
```
sleep          0
disksleep      0
displaysleep   0
womp           1
autorestart    1
```

---

## 2. Create Dedicated User

```bash
# Set username variable
OPENCLAW_USER=openclaw

# Create user via dscl
sudo dscl . -create /Users/$OPENCLAW_USER
sudo dscl . -create /Users/$OPENCLAW_USER UserShell /bin/bash
sudo dscl . -create /Users/$OPENCLAW_USER RealName "OpenClaw AI"
sudo dscl . -create /Users/$OPENCLAW_USER UniqueID "$(dscl . -list /Users UniqueID | awk '{print $2}' | sort -n | tail -1 | awk '{print $1+1}')"
sudo dscl . -create /Users/$OPENCLAW_USER PrimaryGroupID 20
sudo dscl . -create /Users/$OPENCLAW_USER NFSHomeDirectory /Users/$OPENCLAW_USER
sudo createhomedir -c -u $OPENCLAW_USER

# Set a password for the user (required for auto-login and sudo)
sudo dscl . -passwd /Users/$OPENCLAW_USER
# You'll be prompted to enter a password -- choose a strong one
```

**Verify user:**
```bash
id openclaw
# Result: uid=501(openclaw) gid=20(staff) groups=20(staff),...
```

---

## 3. Enable Auto-Login for the openclaw User

> Without auto-login, the Mac Mini will sit at the login screen after a reboot and the LaunchAgent won't start (LaunchAgents run per-user, only after login).

### Via System Settings (GUI):

1. Open **System Settings** > **Users & Groups**
2. Click the **info (i)** button next to **Automatic login**
3. Select the **openclaw** user
4. Enter the user's password when prompted

### Or via CLI:
```bash
# Enable auto-login for the openclaw user
sudo defaults write /Library/Preferences/com.apple.loginwindow autoLoginUser openclaw
```

> **Note**: Auto-login requires FileVault to be **off**. If FileVault is on, you'll need to enter a password at boot regardless. For a headless server on a secure local network, disabling FileVault is a reasonable trade-off.

### Verify auto-login is set:
```bash
sudo defaults read /Library/Preferences/com.apple.loginwindow autoLoginUser
# Should output: openclaw
```

---

## 4. Enable Remote Login (SSH)

> macOS has SSH **off** by default. You must enable it before any SSH steps will work.

### Via System Settings (GUI):

1. Open **System Settings** > **General** > **Sharing**
2. Turn on **Remote Login**
3. Under **Allow access for**, select **Only these users** and add the **openclaw** user

### Or via CLI:
```bash
# Enable SSH server
sudo systemsetup -setremotelogin on

# Verify it's running
sudo launchctl list | grep ssh
```

---

## 5. SSH Key Setup (Key-Based Authentication)

### On your client Mac:
```bash
# Generate SSH key (if one doesn't exist)
ssh-keygen -t ed25519 -C "your-name@your-mac"

# Copy public key to the Mac Mini
ssh-copy-id openclaw@192.168.6.41
```

**Test connection:**
```bash
ssh openclaw@192.168.6.41  # Should work without a password
```

---

## 6. SSH Server Hardening

### Back up original config:
```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### Apply hardened SSH config:
```bash
sudo tee /etc/ssh/sshd_config > /dev/null <<'EOF'
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
LogLevel VERBOSE
X11Forwarding no
AllowTcpForwarding yes
PermitTunnel no
MaxAuthTries 3
EOF
```

> **Note**: `AllowTcpForwarding yes` is needed so you can SSH-tunnel into the OpenClaw gateway from your other Mac (see step 24).

### Test and restart SSH:
```bash
sudo sshd -t  # Should show no errors
sudo launchctl unload /System/Library/LaunchDaemons/ssh.plist
sudo launchctl load -w /System/Library/LaunchDaemons/ssh.plist
```

**Verify:**
```bash
sudo launchctl list | grep ssh
# Result: exit status 0 (running correctly)
```

---

## 7. Firewall Configuration (PF - Packet Filter)

### OpenClaw Port Reference

OpenClaw uses these ports (all bound to **localhost** by default):

| Port | Service | Description |
|------|---------|-------------|
| 18789 | Gateway | Main WebSocket + HTTP entry point |
| 18791 | Control Service | Internal control (gateway port + 2) |
| 18792 | CDP Relay | Browser extension bridge (gateway port + 3) |
| 18800+ | Managed Browsers | One port per browser profile |

> Since OpenClaw binds to 127.0.0.1, these ports are **not exposed** to the network. No firewall rules are needed for them. Access from your other Mac is done via SSH tunnel (see step 24).

### Create firewall anchor file:
```bash
sudo tee /etc/pf.anchors/com.openclaw > /dev/null <<'EOF'
# Loopback - skip filtering
set skip on lo0

# Default deny inbound
block in all

# Allow all outbound (updates, API calls, etc.)
pass out all keep state

# Allow established/related inbound connections
pass in proto tcp from any to any flags S/SA keep state
pass in proto udp from any to any keep state

# SSH - only from local network
pass in proto tcp from 192.168.0.0/16 to any port 22 keep state
EOF
```

> **Why no port 18789 rule?** OpenClaw binds to localhost only. You access it from your M4 Mac via SSH tunnel -- no need to open it in the firewall. This is the most secure approach.

### Add anchor to main PF config:
```bash
# Back up original
sudo cp /etc/pf.conf /etc/pf.conf.bak

# Add anchor (ensure it's added only once)
sudo tee -a /etc/pf.conf > /dev/null <<'EOF'

anchor "com.openclaw"
load anchor "com.openclaw" from "/etc/pf.anchors/com.openclaw"
EOF
```

### Verify no duplicates:
```bash
grep -c "com.openclaw" /etc/pf.conf
# Result: 2 (correct - one anchor line, one load line)
```

### Load and enable firewall:
```bash
sudo pfctl -d          # Disable
sudo pfctl -F all      # Flush rules
sudo pfctl -f /etc/pf.conf  # Load config
sudo pfctl -e          # Enable
```

**Verify rules loaded:**
```bash
sudo pfctl -a com.openclaw -sr
```

**Expected result:**
```
block drop in all
pass out all flags S/SA keep state
pass in proto tcp all flags S/SA keep state
pass in proto udp all keep state
pass in inet proto tcp from 192.168.0.0/16 to any port = 22
```

---

## 8. Security Status Summary

| Feature | Status | Details |
|---------|--------|---------|
| **Static IP** | Set | `192.168.6.41` via System Settings |
| **Sleep Prevention** | Disabled | pmset sleep/disksleep/displaysleep = 0 |
| **Wake on LAN** | Enabled | pmset womp = 1 |
| **Auto-Restart** | Enabled | Restarts after power failure or freeze |
| **Auto-Login** | Enabled | openclaw user logs in at boot |
| **Remote Login** | Enabled | SSH server active |
| **SSH Authentication** | Keys Only | Password auth disabled |
| **SSH Access** | Internal Only | Restricted to 192.168.0.0/16 |
| **SSH Encryption** | Strong Crypto | Modern algorithms only |
| **SSH Tunneling** | Enabled | For remote OpenClaw access |
| **Root Login** | Disabled | PermitRootLogin no |
| **Firewall** | Active | PF enabled & configured |
| **Inbound Traffic** | Blocked by Default | Only SSH from LAN allowed |
| **OpenClaw Ports** | Localhost Only | 18789, 18791, 18792, 18800+ not exposed |
| **Outbound Traffic** | Allowed | Updates, API calls, downloads |

---

## 9. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After install, follow the instructions to add Homebrew to your PATH:
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Verify:**
```bash
brew --version
```

---

## 10. Install Node.js v22 via Homebrew

```bash
# Install Node.js v22
brew install node@22

# Link it to make it the default
brew link --overwrite --force node@22

# Verify installation
node -v   # Output: v22.x.x
npm -v    # Output: 10.x.x
```

---

## 11. Install pnpm Globally

```bash
npm install -g pnpm

# Verify installation
pnpm -v
```

---

## 12. Create /opt/openclaw Directory

```bash
sudo mkdir -p /opt/openclaw
sudo chown openclaw:staff /opt/openclaw
cd /opt/openclaw
```

---

## 13. Clone OpenClaw Repository

```bash
git clone https://github.com/openclaw/openclaw.git .
ls -la
```

---

## 14. Install Dependencies

```bash
pnpm install --frozen-lockfile
```

---

## 15. Build OpenClaw

```bash
pnpm run build
```

---

## 16. Run the Onboarding Wizard

The onboarding wizard configures your LLM provider, model, authentication, and workspace in one step. It writes `~/.openclaw/openclaw.json` and bootstraps the workspace.

### QuickStart mode (recommended for local):
```bash
cd /opt/openclaw
node dist/index.js onboard --install-daemon
```

### Or run as the dedicated user:
```bash
sudo -u openclaw /opt/homebrew/bin/node /opt/openclaw/dist/index.js onboard --install-daemon
```

The wizard will prompt you for:

| Prompt | What to enter | Notes |
|--------|--------------|-------|
| **Flow** | `quickstart` | Applies sensible defaults |
| **Gateway port** | `18789` (default) | Press Enter to accept |
| **Bind mode** | `loopback` | Keeps gateway on 127.0.0.1 only |
| **Auth mode** | `token` (default) | Auto-generates a 48-char hex token |
| **LLM provider** | `anthropic`, `ollama`, `openai`, etc. | Pick your provider |
| **Model** | e.g. `claude-sonnet-4-5`, `llama3` | Your primary model |
| **API key** | Your API key | Press Enter for Ollama (no key needed) |
| **Channels** | Skip for now | Use `--skip-channels` if prompted |

### For Anthropic (cloud):
```bash
# When prompted:
# Provider: anthropic
# Model: claude-sonnet-4-5 (or claude-opus-4-6)
# API key: sk-ant-xxxxx (your Anthropic API key)
```

### For Ollama (fully local, no API key):
```bash
# Install Ollama first
brew install ollama
ollama pull llama3

# When prompted during onboard:
# Provider: ollama
# Model: llama3
# API key: (press Enter, none needed)
# Ollama server: http://127.0.0.1:11434 (default)
```

### Useful onboard flags:
```bash
--flow quickstart      # Minimal prompts, sensible defaults
--flow advanced        # Full control over every option
--mode local           # Local gateway (default)
--skip-channels        # Skip messaging platform setup
--skip-skills          # Skip skills installation
--accept-risk          # Skip security warning prompt
--install-daemon       # Install as LaunchAgent automatically
```

### Verify the config was written:
```bash
cat ~/.openclaw/openclaw.json
```

**Expected structure:**
```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/workspace",
      "model": { "primary": "anthropic/claude-sonnet-4-5" }
    }
  },
  "gateway": {
    "port": 18789,
    "bind": "loopback",
    "auth": { "mode": "token", "token": "[auto-generated]" }
  }
}
```

> The wizard also creates workspace files: `IDENTITY.md`, `SOUL.md`, `TOOLS.md`, `AGENTS.md` in `~/.openclaw/workspace/`. See [AGENT_SETUP.md](AGENT_SETUP.md) for how to customize these.

---

## 17. Install OpenClaw Gateway as LaunchAgent

> If you used `--install-daemon` during onboarding, the LaunchAgent is already installed. Skip to step 18.

```bash
node dist/index.js gateway install
```

**Result:**
- Auto-generated gateway token
- LaunchAgent installed at: `~/Library/LaunchAgents/ai.openclaw.gateway.plist`
- Logs location: `~/.openclaw/logs/gateway.log`

### Verify the LaunchAgent plist:
```bash
plutil -lint ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

**Key plist settings:**
- **Port**: 18789
- **RunAtLoad**: true (starts at login)
- **KeepAlive**: true (auto-restart if crashes)
- **Node path**: `/opt/homebrew/bin/node`
- **Script path**: `/opt/openclaw/dist/index.js`

---

## 18. Start the Gateway

### Option A - Via LaunchAgent (recommended for production):
```bash
launchctl load -w ~/Library/LaunchAgents/ai.openclaw.gateway.plist

# Verify it's loaded
launchctl list | grep openclaw
```

### Option B - Manually in foreground (for testing):
```bash
node dist/index.js gateway --port 18789
```

---

## 19. Verify Gateway is Running

```bash
# Check LaunchAgent status
launchctl list | grep openclaw

# Watch the log file
tail -f ~/.openclaw/logs/gateway.log

# Check via CLI
node dist/index.js gateway status
```

---

## 20. Test Autoload After Reboot

```bash
# After rebooting your Mac Mini, verify:
launchctl list | grep openclaw   # Should show a PID
tail -f ~/.openclaw/logs/gateway.log   # Should show startup logs
```

---

## 21. Verify the Web UI

### On the Mac Mini itself:
Open a browser and go to:
```
http://localhost:18789/__openclaw__/canvas/
```

### From your M4 Mac (via SSH tunnel -- see step 24):
```bash
ssh -N -L 18789:127.0.0.1:18789 openclaw@192.168.6.41
```
Then open:
```
http://localhost:18789/__openclaw__/canvas/
```

You should see the OpenClaw login/canvas screen.

---

## 22. Full Verification Checklist

| Component | Command | Expected Result |
|-----------|---------|-----------------|
| **Static IP** | System Settings > Network | `192.168.6.41` |
| **Sleep prevention** | `pmset -g \| grep sleep` | `sleep 0` |
| **Auto-login** | `sudo defaults read /Library/Preferences/com.apple.loginwindow autoLoginUser` | `openclaw` |
| **SSH** | `ssh openclaw@192.168.6.41` (from M4 Mac) | Connects without password |
| **PF firewall** | `sudo pfctl -a com.openclaw -sr` | Shows block-all + SSH pass rule |
| **Homebrew** | `brew --version` | Version number |
| **Node.js** | `node -v` | `v22.x.x` |
| **pnpm** | `pnpm -v` | Version number |
| **OpenClaw version** | `cd /opt/openclaw && node dist/index.js --version` | `>= 2026.1.29` |
| **Onboarding config** | `cat ~/.openclaw/openclaw.json` | JSON with provider, model, gateway |
| **LaunchAgent** | `launchctl list \| grep openclaw` | Shows PID |
| **Gateway port** | `lsof -iTCP:18789 -sTCP:LISTEN` | `127.0.0.1:18789` |
| **Web UI** | Open `http://localhost:18789/__openclaw__/canvas/` | Canvas screen loads |
| **Logs** | `tail -5 ~/.openclaw/logs/gateway.log` | Recent log entries, no errors |

---

## 23. Post-Install Security Hardening (More CVE's Coming)

### A. Verify you're on a patched version (CVE-2026-25253)

> **Critical**: Versions before 2026.1.29 have a 1-click RCE vulnerability that allows token theft even when bound to localhost. A malicious link can pivot through your browser into the local gateway.

```bash
cd /opt/openclaw && node dist/index.js --version
# Must be >= 2026.1.29
```

If you're on an older version, update immediately:
```bash
cd /opt/openclaw
git pull origin main
pnpm install --frozen-lockfile
pnpm run build
node dist/index.js gateway stop
launchctl load -w ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### B. Lock down file permissions

```bash
# Config directory - owner only
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/config.json

# Installation directory
chmod 700 /opt/openclaw
```

### C. Verify gateway is bound to localhost only

```bash
lsof -iTCP:18789 -sTCP:LISTEN
# Should show 127.0.0.1:18789 or localhost:18789
# If you see *:18789 or 0.0.0.0:18789, the gateway is exposed -- fix immediately
```

### D. Rotate the gateway token

```bash
cd /opt/openclaw
node dist/index.js gateway token rotate
```

> Rotate tokens periodically (every 7-30 days) or immediately if you suspect compromise.

### E. Enable log redaction

This prevents sensitive data (tokens, API keys, internal URLs) from appearing in logs:
```bash
node dist/index.js config set logging.redactSensitive tools
```

---

## 24. Accessing OpenClaw from Your M4 Mac (SSH Tunnel)

Since the gateway is bound to localhost on the Mac Mini, use an SSH tunnel to securely access it from your other Mac:

### Open the tunnel:
```bash
ssh -N -L 18789:127.0.0.1:18789 openclaw@192.168.6.41
```

This forwards your local port 18789 to the Mac Mini's localhost:18789.

### Then open in your browser:
```
http://localhost:18789/__openclaw__/canvas/
```

### Optional: Create an SSH config shortcut

Add this to `~/.ssh/config` on your M4 Mac:
```
Host openclaw-tunnel
    HostName 192.168.6.41
    User openclaw
    LocalForward 18789 127.0.0.1:18789
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

Then just run:
```bash
ssh -N openclaw-tunnel
```

---

## Key File Locations

| File/Directory | Purpose |
|----------------|---------|
| `/opt/openclaw/` | OpenClaw installation directory |
| `/opt/openclaw/dist/index.js` | Main executable |
| `~/Library/LaunchAgents/ai.openclaw.gateway.plist` | LaunchAgent for autostart |
| `~/.openclaw/openclaw.json` | Main configuration (from onboarding) |
| `~/.openclaw/workspace/` | Agent workspace (SOUL.md, AGENTS.md, etc.) |
| `~/.openclaw/logs/gateway.log` | Gateway logs |
| `~/.openclaw/logs/gateway.err.log` | Gateway error logs |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/pf.anchors/com.openclaw` | Firewall rules |
| `/etc/pf.conf` | Main PF config |

---

## OpenClaw Port Map

| Port | Service | Binding | Exposed? |
|------|---------|---------|----------|
| 22 | SSH | 0.0.0.0 (LAN only via PF) | LAN only |
| 18789 | Gateway | 127.0.0.1 | No (use SSH tunnel) |
| 18791 | Control Service | 127.0.0.1 | No |
| 18792 | CDP Relay | 127.0.0.1 | No |
| 18800+ | Managed Browsers | 127.0.0.1 | No |

---

## Quick Reference Commands

```bash
# --- Gateway ---
node dist/index.js gateway --port 18789   # Start manually
node dist/index.js gateway stop            # Stop
node dist/index.js gateway status          # Check status
node dist/index.js gateway token rotate    # Rotate token

# --- Onboarding ---
node dist/index.js onboard --install-daemon  # First-time setup wizard
node dist/index.js onboard --flow advanced   # Re-run with full options

# --- Config ---
node dist/index.js config get              # View config
node dist/index.js config set gateway.mode local
cat ~/.openclaw/openclaw.json              # View full onboarding config

# --- LaunchAgent ---
launchctl load -w ~/Library/LaunchAgents/ai.openclaw.gateway.plist
launchctl unload ~/Library/LaunchAgents/ai.openclaw.gateway.plist
launchctl list | grep openclaw

# --- Logs ---
tail -f ~/.openclaw/logs/gateway.log
cat ~/.openclaw/logs/gateway.err.log

# --- SSH ---
sudo launchctl list | grep ssh
sudo launchctl unload /System/Library/LaunchDaemons/ssh.plist
sudo launchctl load -w /System/Library/LaunchDaemons/ssh.plist

# --- Firewall ---
sudo pfctl -s info | grep Status
sudo pfctl -a com.openclaw -sr
sudo pfctl -f /etc/pf.conf

# --- SSH Tunnel (from M4 Mac) ---
ssh -N -L 18789:127.0.0.1:18789 openclaw@192.168.6.41

# --- Power/Sleep ---
pmset -g                                   # View current power settings
sudo pmset -a sleep 0                      # Prevent sleep
sudo pmset -a womp 1                       # Wake on LAN

# --- Security Checks ---
lsof -iTCP:18789 -sTCP:LISTEN             # Verify localhost binding
node dist/index.js --version               # Check version (>= 2026.1.29)
```

---

## Gateway Information

- **Port**: 18789
- **WebSocket**: `ws://127.0.0.1:18789`
- **Canvas UI**: `http://127.0.0.1:18789/__openclaw__/canvas/`
- **Agent Model**: `anthropic/claude-opus-4-6`
- **Mode**: local
- **Binding**: localhost only (127.0.0.1)

---

## Troubleshooting

```bash
# Check if port is in use
lsof -iTCP:18789 -sTCP:LISTEN

# Kill process by PID
kill <PID>

# Validate plist syntax
plutil -lint ~/Library/LaunchAgents/ai.openclaw.gateway.plist

# Check for errors in error log
cat ~/.openclaw/logs/gateway.err.log

# Test SSH connection
ssh openclaw@192.168.6.41

# Check if gateway is accidentally exposed (should NOT show 0.0.0.0)
lsof -iTCP -sTCP:LISTEN | grep node

# Update OpenClaw
cd /opt/openclaw && git pull origin main && pnpm install --frozen-lockfile && pnpm run build

# Gateway exits immediately (wrong node path or config error)
cat ~/.openclaw/logs/gateway.err.log
which node  # Compare with path in the plist

# Model API key rejected
cat ~/.openclaw/openclaw.json  # Verify provider and key match

# Re-run onboarding to fix config
cd /opt/openclaw && node dist/index.js onboard --flow advanced

# controlToken crashes the gateway loop (known bug)
# Do NOT put controlToken in openclaw.json
# Use env var instead: CLAWDBOT_BROWSER_CONTROL_TOKEN
```

---

## What's Not Configured Yet

- Tailscale (alternative to SSH tunnel for remote access)
- HTTPS/TLS termination (not needed when using SSH tunnel)
- Token auto-rotation schedule (currently manual)
