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

## 1. Initial Setup & User Creation

### Create a dedicated user:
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
```

**Verify user:**
```bash
id openclaw
# Result: uid=501(openclaw) gid=20(staff) groups=20(staff),...
```

---

## 2. SSH Key Setup (Key-Based Authentication)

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

## 3. SSH Server Hardening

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

> **Note**: `AllowTcpForwarding yes` is needed so you can SSH-tunnel into the OpenClaw gateway from your other Mac (see step 17).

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

## 4. Firewall Configuration (PF - Packet Filter)

### OpenClaw Port Reference

OpenClaw uses these ports (all bound to **localhost** by default):

| Port | Service | Description |
|------|---------|-------------|
| 18789 | Gateway | Main WebSocket + HTTP entry point |
| 18791 | Control Service | Internal control (gateway port + 2) |
| 18792 | CDP Relay | Browser extension bridge (gateway port + 3) |
| 18800+ | Managed Browsers | One port per browser profile |

> Since OpenClaw binds to 127.0.0.1, these ports are **not exposed** to the network. No firewall rules are needed for them. Access from your other Mac is done via SSH tunnel (see step 17).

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

## 5. Security Status Summary

| Feature | Status | Details |
|---------|--------|---------|
| **Static IP** | Set | `192.168.6.41` via System Settings |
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

## 6. Install Node.js v22 via Homebrew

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

## 7. Install pnpm Globally

```bash
npm install -g pnpm

# Verify installation
pnpm -v
```

---

## 8. Create /opt/openclaw Directory

```bash
sudo mkdir -p /opt/openclaw
sudo chown openclaw:staff /opt/openclaw
cd /opt/openclaw
```

---

## 9. Clone OpenClaw Repository

```bash
git clone https://github.com/openclaw/openclaw.git .
ls -la
```

---

## 10. Install Dependencies

```bash
pnpm install --frozen-lockfile
```

---

## 11. Build OpenClaw

```bash
pnpm run build
```

---

## 12. Configure Gateway Mode

```bash
node dist/index.js config set gateway.mode local
```

---

## 13. Install OpenClaw Gateway as LaunchAgent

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

## 14. Start the Gateway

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

## 15. Verify Gateway is Running

```bash
# Check LaunchAgent status
launchctl list | grep openclaw

# Watch the log file
tail -f ~/.openclaw/logs/gateway.log

# Check via CLI
node dist/index.js gateway status
```

---

## 16. Test Autoload After Reboot

```bash
# After rebooting your Mac Mini, verify:
launchctl list | grep openclaw   # Should show a PID
tail -f ~/.openclaw/logs/gateway.log   # Should show startup logs
```

---

## 17. Post-Install Security Hardening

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

## 18. Accessing OpenClaw from Your M4 Mac (SSH Tunnel)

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
| `~/.openclaw/config.json` | Configuration file |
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

# --- Config ---
node dist/index.js config get              # View config
node dist/index.js config set gateway.mode local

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
```

---

## What's Not Configured Yet

- Tailscale (alternative to SSH tunnel for remote access)
- HTTPS/TLS termination (not needed when using SSH tunnel)
- Token auto-rotation schedule (currently manual)
