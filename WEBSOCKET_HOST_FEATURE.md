# WebSocket Host Configuration Feature

## Overview

Added configurable WebSocket host/bind address to Pomotroid, allowing the WebSocket server to be accessible from other machines on the local network. This enables dual-machine OBS setups where Pomotroid runs on one machine (e.g., Mac) and OBS overlay runs on another (e.g., Linux).

## Changes Made

### Backend (Rust)

#### 1. Settings Module (`src-tauri/src/settings/mod.rs`)
- Added `websocket_host: String` field to `Settings` struct
- Default value: `"127.0.0.1"` (localhost only, safe default)
- Added to `Settings::default()` implementation

#### 2. Settings Defaults (`src-tauri/src/settings/defaults.rs`)
- Added `("websocket_host", "127.0.0.1")` to `DEFAULTS` array

#### 3. WebSocket Module (`src-tauri/src/websocket/mod.rs`)
- Modified `start()` function to accept `host: String` parameter
- Parse host as `IpAddr` and bind to `{host}:{port}`
- Emit `websocket:error` event if host is invalid or port is in use
- Updated documentation to reflect configurable host

#### 4. Commands Module (`src-tauri/src/commands.rs`)
- Updated `settings_set()` to restart WebSocket server when `websocket_host` changes
- Added `get_lan_ip()` command to retrieve machine's LAN IP address
  - Uses UDP socket trick to determine which interface would be used for external connections
  - Returns `Option<String>` (None if unavailable)

#### 5. Main Module (`src-tauri/src/lib.rs`)
- Updated WebSocket server startup to pass `host` parameter
- Registered `get_lan_ip` command in invoke_handler

### Frontend (TypeScript/Svelte)

#### 1. Types (`src/lib/types.ts`)
- Added `websocket_host: string` to `Settings` interface

#### 2. Settings Store (`src/lib/stores/settings.ts`)
- Added `websocket_host: "127.0.0.1"` to default settings

#### 3. IPC Module (`src/lib/ipc/index.ts`)
- Added `getLanIp()` function to call `get_lan_ip` Tauri command

#### 4. System Settings UI (`src/lib/components/settings/sections/SystemSection.svelte`)
- Added host input field with validation
- Added security warning when host is `0.0.0.0`
- Added dynamic endpoint display showing LAN IP when host is `0.0.0.0`
- Validation rules:
  - `127.0.0.1` (localhost only)
  - `0.0.0.0` (all interfaces, LAN accessible)
  - Valid IPv4 addresses (e.g., `192.168.1.100`)
  - Valid IPv6 addresses
- CSS styles for host input and warning message

## Security Considerations

1. **Default is Safe**: Default host is `127.0.0.1` (localhost only)
2. **Warning Displayed**: When user sets host to `0.0.0.0`, a prominent warning is shown:
   > ⚠️ **Warning:** Allowing LAN access lets other devices on your network read timer state. Do not expose this port to the internet.
3. **No Authentication**: WebSocket protocol has no authentication - only use on trusted networks
4. **Read-Only**: WebSocket clients can only read timer state, not control it

## Configuration

### Settings Location
- Settings are stored in the SQLite database at `~/.local/share/pomotroid/pomotroid.db` (Linux)
- Settings UI: Settings → System → Integrations

### Available Host Options

| Host Value | Description | Use Case |
|------------|-------------|----------|
| `127.0.0.1` | Localhost only (default) | Local testing, same machine |
| `0.0.0.0` | All interfaces | LAN access from other machines |
| `192.168.x.x` | Specific IP | Bind to specific network interface |

### Port Configuration
- Default port: `1314`
- Valid range: `1024-65535`
- Port can be changed in Settings → System → Integrations

## Testing Instructions

### Test 1: Localhost (Default)

1. **On the Pomotroid machine:**
   ```bash
   # Install the .deb package
   sudo dpkg -i src-tauri/target/release/bundle/deb/Pomotroid_1.7.1_amd64.deb
   
   # Or run from source
   npm run tauri dev
   ```

2. **Open Settings → System → Integrations**
   - Enable WebSocket
   - Verify host is `127.0.0.1`
   - Verify port is `1314`
   - Note the endpoint: `ws://127.0.0.1:1314/ws`

3. **Test from same machine:**
   ```bash
   # Install websocat if not already installed
   # Ubuntu/Debian: sudo apt install websocat
   # Or: cargo install websocat
   
   # Connect to WebSocket
   websocat ws://127.0.0.1:1314/ws
   
   # Send getState command (type this and press Enter)
   {"type":"getState"}
   
   # You should receive a response like:
   # {"type":"state","payload":{"round_type":"work","previous_round_type":"short-break","elapsed_secs":0,"total_secs":1500,"is_running":false,"is_paused":false,"work_round_number":1,"work_rounds_total":4,"session_work_count":0}}
   ```

4. **Test broadcasts:**
   - Keep websocat connection open
   - Click play/pause in Pomotroid
   - You should see `started`, `paused`, `resumed` events
   - Skip to next round - you should see `roundChange` event

### Test 2: LAN Access (Dual-Machine Setup)

#### On Pomotroid Machine (Mac/Linux):

1. **Configure WebSocket for LAN access:**
   - Open Settings → System → Integrations
   - Enable WebSocket
   - Change host from `127.0.0.1` to `0.0.0.0`
   - Note the security warning appears
   - Note the endpoint display shows your LAN IP (e.g., `ws://192.168.1.100:1314/ws`)

2. **Find your LAN IP manually (if needed):**
   ```bash
   # Linux
   ip addr show | grep "inet " | grep -v 127.0.0.1
   
   # macOS
   ifconfig | grep "inet " | grep -v 127.0.0.1
   ```

3. **Verify WebSocket is listening:**
   ```bash
   # Check if port 1314 is listening on all interfaces
   sudo netstat -tulpn | grep 1314
   # Should show: tcp  0  0.0.0.0:1314  0.0.0.0:*  LISTEN
   ```

#### On OBS Machine (Linux):

1. **Install websocat for testing:**
   ```bash
   sudo apt install websocat
   # Or: cargo install websocat
   ```

2. **Connect from OBS machine:**
   ```bash
   # Replace 192.168.1.100 with your Pomotroid machine's LAN IP
   websocat ws://192.168.1.100:1314/ws
   
   # Send getState command
   {"type":"getState"}
   
   # You should receive the timer state
   ```

3. **Test with your OBS overlay:**
   - Update your OBS browser source or overlay script to use the LAN IP
   - Example JavaScript for browser source:
   ```javascript
   const ws = new WebSocket('ws://192.168.1.100:1314/ws');
   
   ws.onopen = () => {
     console.log('Connected to Pomotroid');
     ws.send(JSON.stringify({ type: 'getState' }));
   };
   
   ws.onmessage = (event) => {
     const data = JSON.parse(event.data);
     console.log('Received:', data);
     
     if (data.type === 'state' || data.type === 'roundChange') {
       // Update your overlay with data.payload
       updateOverlay(data.payload);
     }
   };
   ```

### Test 3: Specific IP Binding

1. **Find your specific network interface IP:**
   ```bash
   ip addr show
   # Look for your main network interface (e.g., eth0, wlan0)
   # Note the inet address (e.g., 192.168.1.100)
   ```

2. **Configure WebSocket:**
   - Open Settings → System → Integrations
   - Enable WebSocket
   - Set host to your specific IP (e.g., `192.168.1.100`)
   - Port: `1314`

3. **Test from another machine:**
   ```bash
   websocat ws://192.168.1.100:1314/ws
   {"type":"getState"}
   ```

### Test 4: Error Handling

1. **Invalid host:**
   - Set host to `invalid.host`
   - Save settings
   - Check logs: `~/.local/share/pomotroid/logs/`
   - Should see error: "Invalid host address"

2. **Port in use:**
   - Start another service on port 1314
   - Enable WebSocket in Pomotroid
   - Should see error event in logs

3. **Firewall blocking:**
   - If connection fails from another machine, check firewall:
   ```bash
   # Ubuntu/Debian - allow port 1314
   sudo ufw allow 1314/tcp
   
   # Check firewall status
   sudo ufw status
   ```

## WebSocket Protocol

### Client → Server Messages

```json
{
  "type": "getState"
}
```

### Server → Client Messages

#### State Response (reply to getState)
```json
{
  "type": "state",
  "payload": {
    "round_type": "work",
    "previous_round_type": "short-break",
    "elapsed_secs": 60,
    "total_secs": 1500,
    "is_running": true,
    "is_paused": false,
    "work_round_number": 1,
    "work_rounds_total": 4,
    "session_work_count": 1
  }
}
```

#### Started Event (broadcast)
```json
{
  "type": "started",
  "payload": {
    "total_secs": 1500
  }
}
```

#### Round Change Event (broadcast)
```json
{
  "type": "roundChange",
  "payload": {
    "round_type": "short-break",
    "previous_round_type": "work",
    "elapsed_secs": 0,
    "total_secs": 300,
    "is_running": true,
    "is_paused": false,
    "work_round_number": 1,
    "work_rounds_total": 4,
    "session_work_count": 1
  }
}
```

#### Paused Event (broadcast)
```json
{
  "type": "paused",
  "payload": {
    "elapsed_secs": 300
  }
}
```

#### Resumed Event (broadcast)
```json
{
  "type": "resumed",
  "payload": {
    "elapsed_secs": 300
  }
}
```

#### Reset Event (broadcast)
```json
{
  "type": "reset"
}
```

## Files Changed

### Backend (Rust)
- `src-tauri/src/settings/mod.rs` - Added websocket_host field
- `src-tauri/src/settings/defaults.rs` - Added default value
- `src-tauri/src/websocket/mod.rs` - Modified start() to accept host parameter
- `src-tauri/src/commands.rs` - Added get_lan_ip() command, updated settings_set()
- `src-tauri/src/lib.rs` - Updated WebSocket startup, registered get_lan_ip command

### Frontend (TypeScript/Svelte)
- `src/lib/types.ts` - Added websocket_host to Settings interface
- `src/lib/stores/settings.ts` - Added default value
- `src/lib/ipc/index.ts` - Added getLanIp() function
- `src/lib/components/settings/sections/SystemSection.svelte` - Added UI controls

## Build Artifacts

The following packages were built successfully:

1. **Debian Package** (recommended for Ubuntu):
   - Location: `src-tauri/target/release/bundle/deb/Pomotroid_1.7.1_amd64.deb`
   - Size: ~9.7 MB
   - Install: `sudo dpkg -i Pomotroid_1.7.1_amd64.deb`

2. **AppImage** (portable):
   - Location: `src-tauri/target/release/bundle/appimage/Pomotroid_1.7.1_amd64.AppImage`
   - Size: ~116 MB
   - Run: `chmod +x Pomotroid_1.7.1_amd64.AppImage && ./Pomotroid_1.7.1_amd64.AppImage`

3. **RPM Package** (Fedora/RHEL):
   - Location: `src-tauri/target/release/bundle/rpm/Pomotroid-1.7.1-1.x86_64.rpm`
   - Size: ~9.7 MB
   - Install: `sudo rpm -i Pomotroid-1.7.1-1.x86_64.rpm`

## Troubleshooting

### Connection Refused from Another Machine

1. **Check WebSocket is enabled:**
   - Settings → System → Integrations → Enable WebSocket

2. **Check host is set to 0.0.0.0 or specific IP:**
   - Settings → System → Integrations → Host field

3. **Check firewall:**
   ```bash
   sudo ufw allow 1314/tcp
   sudo ufw status
   ```

4. **Verify port is listening:**
   ```bash
   sudo netstat -tulpn | grep 1314
   ```

5. **Check logs:**
   ```bash
   tail -f ~/.local/share/pomotroid/logs/pomotroid.log
   ```

### Invalid Host Error

- Host must be one of:
  - `127.0.0.1` (localhost)
  - `0.0.0.0` (all interfaces)
  - Valid IPv4 address (e.g., `192.168.1.100`)
  - Valid IPv6 address

### Port Already in Use

- Change port in Settings → System → Integrations
- Or stop the conflicting service:
  ```bash
  sudo lsof -i :1314
  # Kill the process using the port
  ```

## Future Enhancements

Possible improvements for future versions:

1. **Authentication**: Add optional token-based authentication
2. **TLS/SSL**: Support secure WebSocket connections (wss://)
3. **Access Control**: Whitelist specific IP addresses
4. **Multiple Clients**: Track and display connected clients
5. **Bidirectional Control**: Allow clients to control timer (with authentication)

## References

- Original issue: Dual-machine OBS setup requirement
- WebSocket protocol: Unchanged from original implementation
- Security model: Read-only, no authentication (LAN only)
