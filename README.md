# jarvis-cmd-bluetooth

Bluetooth device management for [Jarvis](https://github.com/alexberardi/jarvis-node-setup).

## Install

```bash
python scripts/command_store.py install --url https://github.com/alexberardi/jarvis-cmd-bluetooth
```

## Voice Commands

- "Scan for Bluetooth devices"
- "Pair my phone"
- "Connect to the JBL speaker"
- "Disconnect my phone"
- "Bluetooth status"
- "Forget the JBL speaker"

## Roles

| Role | Description |
|------|-------------|
| `phone` | Receive audio from a phone (A2DP Sink) |
| `speaker` | Send audio to a Bluetooth speaker (A2DP Source) |
| `bridge` | Phone → Pi → Bluetooth speaker (loopback) |

## Requirements

- Linux with `bluetoothctl` (Raspberry Pi OS)
- PulseAudio (for audio routing)

## Structure

```
commands/bluetooth/command.py   # Voice command interface
lib/bluetooth_service.py        # Pairing, routing, persistence
lib/bluetooth_provider.py       # Platform abstraction (bluetoothctl)
```
