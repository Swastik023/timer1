# Testing WebSocket Host Configuration Feature

## Summary of Changes

This feature adds configurable WebSocket host/bind address to allow LAN access for dual-machine setups (e.g., Pomotroid on Mac, OBS overlay on Linux).

### Modified Files

**Backend (Rust):**
1. `src-tauri/src/settings/mod.rs` - Added `websocket_host` field to Settings struct
2. `src-tauri/src/settings/defaults.rs` - Added default value "127.0.0.1"
3. `src-tauri/src/websocket/mod.rs` - Modified to accept configurable host parameter
4. `src-tauri/src/commands.rs` - Added `get_lan_ip()` command and WebSocket restart logic
5. `src-tauri/src/lib.rs` - Updated initialization and registered new command

**Frontend (TypeScript/Svelte):**
1. `src/lib/types.ts` - Added `websocket_host` to Settings interface
2. `src/lib/stores/settings.ts` - Added default value
3. `src/lib/ipc/index.ts` - Added `getLanIp()` function
4. `src/lib/components/settings/sections/SystemSection.svelte` - Added UI controls

### Build Status
- ✅ Rust compilation: 0 errors
- ✅ TypeScript/Svelte check: 0 errors, 0 warnings

## Testing Instructions

### Prerequisites
- **Mac machine**: Running Pomotroid
- **Linux machine**: Running OBS with WebSocket client/bridge
- Both machines on the same LAN network

### Step 1: Build the Application

On your Ubuntu machine where you cloned the repo:

```bash
cd pomotroid
npm run tauri build
```

The build will create:
- `.deb` package: `src-tauri/target/release/bundle/deb/Pomotroid_1.7.1_amd64.deb`
- AppImage: `src-tauri/target/release/bundle/appimage/Pomotroid_1.7.1_amd64.AppImage`

### Step 2: Install on Mac

Transfer the appropriate package to your Mac and install it, or build directly on Mac:

```bash
# On Mac
npm run tauri build
```

### Step 3: Configure WebSocket Host on Mac

1. Launch Pomotroid on your Mac
2. Open Settings (gear icon)
3. Scroll to "System" section
4. Find "WebSocket Integration" settings
5. Change **WebSocket Host** from `127.0.0.1` to `0.0.0.0`
6. Note the displayed endpoint (e.g., `ws://192.168.1.100:1314/ws`)
7. Click outside the input to save (settings auto-save)

**Security Warning:** You should see a warning message:
> ⚠️ Warning: Binding to 0.0.0.0 allows any device on your network to connect. Only use this on trusted networks.

### Step 4: Test from Linux Machine

From your Linux OBS machine, connect to the WebSocket endpoint using the displayed IP address.

#### Using `websocat` (recommended for testing):

```bash
# Install websocat if not already installed
# Ubuntu/Debian:
sudo apt install websocat

# Connect to Mac's WebSocket server (replace with your Mac's IP)
websocat ws://192.168.1.100:1314/ws
```

Once connected, send a test message:

```json
{"type":"getState"}
```

**Expected Response:**
```json
{
  "type": "state",
  "round": "work",
  "minutes": 25,
  "seconds": 0,
  "running": false
}
```

#### Using Node.js WebSocket Client:

```javascript
const WebSocket = require('ws');

const ws = new WebSocket('ws://192.168.1.100:1314/ws');

ws.on('open', () => {
  console.log('Connected to Pomotroid');
  ws.send(JSON.stringify({ type: 'getState' }));
});

ws.on('message', (data) => {
  console.log('Received:', data.toString());
});

ws.on('error', (error) => {
  console.error('WebSocket error:', error);
});
```

#### Using Python WebSocket Client:

```python
import asyncio
import websockets
import json

async def test_pomotroid():
    uri = "ws://192.168.1.100:1314/ws"  # Replace with your Mac's IP
    
    async with websockets.connect(uri) as websocket:
        print("Connected to Pomotroid")
        
        # Request current state
        await websocket.send(json.dumps({"type": "getState"}))
        
        # Receive response
        response = await websocket.recv()
        print(f"Received: {response}")

asyncio.run(test_pomotroid())
```

### Step 5: Test Real-Time Updates

1. On Mac, start a Pomodoro timer in Pomotroid
2. On Linux, keep the WebSocket connection open
3. You should receive `roundChange` events when the timer transitions between work/break periods

**Example `roundChange` event:**
```json
{
  "type": "roundChange",
  "round": "shortBreak",
  "minutes": 5,
  "seconds": 0
}
```

### Step 6: Test with Specific IP Address (Optional)

Instead of `0.0.0.0`, you can bind to your Mac's specific LAN IP:

1. In Pomotroid settings, set WebSocket Host to your Mac's IP (e.g., `192.168.1.100`)
2. This is more secure than `0.0.0.0` as it only binds to that specific interface
3. Test connection from Linux machine as before

### Step 7: Verify Security (Default Behavior)

1. Reset WebSocket Host to `127.0.0.1` (default)
2. Try connecting from Linux machine - connection should **fail** (connection refused)
3. This confirms the default secure behavior is preserved

## Validation Checklist

- [ ] Default host is `127.0.0.1` (secure by default)
- [ ] Can change host to `0.0.0.0` for LAN access
- [ ] Security warning appears when host is `0.0.0.0`
- [ ] Endpoint display shows actual LAN IP when host is `0.0.0.0`
- [ ] Can connect from Linux machine when host is `0.0.0.0`
- [ ] `getState` request returns current timer state
- [ ] Receive `roundChange` events during timer transitions
- [ ] Cannot connect from remote machine when host is `127.0.0.1`
- [ ] Settings persist after app restart
- [ ] No TypeScript or Rust compilation errors

## Troubleshooting

### Cannot connect from Linux machine

1. **Check firewall on Mac:**
   ```bash
   # Temporarily disable firewall for testing
   sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate off
   
   # Re-enable after testing
   sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on
   ```

2. **Verify Mac's IP address:**
   ```bash
   ifconfig | grep "inet " | grep -v 127.0.0.1
   ```

3. **Test network connectivity:**
   ```bash
   # From Linux machine
   ping 192.168.1.100  # Replace with Mac's IP
   ```

4. **Check if WebSocket server is listening:**
   ```bash
   # On Mac
   lsof -i :1314
   ```

### WebSocket connection closes immediately

- Ensure you're sending valid JSON messages
- Check that the message format matches: `{"type":"getState"}`
- Verify the WebSocket endpoint includes `/ws` path

### Settings not saving

- Check file permissions for settings database
- Look for errors in Pomotroid's console (if running in dev mode)
- Try resetting settings to defaults and reconfiguring

## Protocol Reference

### Client → Server Messages

```json
{"type": "getState"}
```

### Server → Client Messages

**State Response:**
```json
{
  "type": "state",
  "round": "work" | "shortBreak" | "longBreak",
  "minutes": 25,
  "seconds": 0,
  "running": false
}
```

**Round Change Event:**
```json
{
  "type": "roundChange",
  "round": "work" | "shortBreak" | "longBreak",
  "minutes": 25,
  "seconds": 0
}
```

**Error Response:**
```json
{
  "type": "error",
  "message": "Invalid message format"
}
```

## Next Steps

Once testing is complete and successful:

1. Create a feature branch: `git checkout -b feature/configurable-websocket-host`
2. Stage changes: `git add` (modified files only, exclude `.kiro/` directory)
3. Commit: `git commit -m "feat: add configurable WebSocket host for LAN access"`
4. Fork the repository on GitHub
5. Push to your fork: `git push origin feature/configurable-websocket-host`
6. Create a Pull Request with the description from `WEBSOCKET_HOST_FEATURE.md`
