---
name: actionlink-ble
description: Guide public ActionLink users through BLE workflows with ActionLink Portal devices, including scan, handshake, binding, session, HID mode switching, doctor checks, and basic troubleshooting. Use when the user mentions ActionLink BLE, Portal device setup, Bluetooth permissions, session key handshake, or actionlink ble commands.
---

# ActionLink BLE workflows

Use this skill for public BLE workflows with ActionLink Portal devices through
the `actionlink ble` command group.

## Readiness

```bash
actionlink --version
actionlink doctor --section env
actionlink status
```

On macOS, if BLE scan hangs or returns no devices, check System Settings ->
Privacy & Security -> Bluetooth and allow the terminal app.

## First pairing flow

```bash
actionlink login
actionlink ble scan
actionlink ble handshake <peripheral-id> --use-login --session
```

If the user is not logged in, use an explicit phone number instead:

```bash
actionlink ble handshake <peripheral-id> --phone <phone-number> --session
```

The handshake stores a bond for the Portal device. Later sessions can use the
stable device ID shown by scan or bind commands.

## Daily session flow

```bash
actionlink ble bind list
actionlink ble session --device-id <device-id>
```

Inside a session, users can send HID commands, switch modes, and inspect
status. Use `help` inside the session for the current command list.

## Useful public commands

```bash
actionlink ble scan
actionlink ble bind list
actionlink ble bind show <device-id>
actionlink ble bind remove <device-id>
actionlink ble session --device-id <device-id>
actionlink ble mode set kbm
actionlink ble mode set nspro
actionlink ble mode set xbox360
actionlink ble hid kbm --text "hello"
```

## Troubleshooting

- Stop any long-running BLE session before starting a new handshake.
- If mode switching reboots the Portal, wait for it to reconnect before sending
  input.
- If a device was reset or paired to another account, remove the old bond and
  run handshake again.
- Use `actionlink doctor --section env` first for host-side setup issues.
