# Pairing a Logitech Pebble K380s on Linux (no passkey shown)

## Symptom
- PC finds and connects to the keyboard, but **no 6-digit passkey ever appears**
  (neither in the desktop Bluetooth settings nor in `bluetoothctl`).
- Pairing ends after ~30 s with `Failed to pair: org.bluez.Error.AuthenticationCanceled`.
- Keyboard shows as `Connected: yes` but `Paired: no` and keystrokes don't work.

Seen on: Acer Aspire E5-573G, **Qualcomm Atheros QCA9377** Bluetooth (USB 04ca:3015),
BlueZ 5.72, Linux 7.0.

## Root cause (found with btmon)
`sudo btmon -w ~/k380s.snoop` during a pairing attempt showed:

1. PC sends SMP Pairing Request (KeyboardDisplay, **Secure Connections**).
2. Keyboard answers Pairing Response (KeyboardOnly, SC, MITM) — fine.
3. PC sends its **Pairing Public Key**.
4. Keyboard **never sends its public key back**, waits ~30 s, then disconnects
   (`Remote User Terminated Connection`).

The passkey is only generated after the public keys are exchanged, so it never
shows up. The LE Secure Connections exchange between this controller and the
keyboard is what breaks.

## Fix: turn off Secure Connections, then pair (legacy passkey pairing)

```bash
# 1. Disable LE Secure Connections on the adapter (temporary, until reboot/bluetoothd restart)
sudo btmgmt power off && sudo btmgmt sc off && sudo btmgmt power on

# 2. Remove any stale half-paired entry
bluetoothctl devices                # find the keyboard's MAC
bluetoothctl remove <MAC>

# 3. Put the keyboard in pairing mode:
#    hold an Easy-Switch key (1/2/3) ~3 s until its LED blinks fast

# 4. Pair. Either use the desktop Bluetooth settings, or bluetoothctl:
bluetoothctl
  agent KeyboardDisplay      # if it says "Failed to register agent", do `agent off` first
  default-agent
  scan on                    # wait for "Pebble K380s"
  scan off
  pair <MAC>                 # a passkey is shown -> type it on the K380s, press Enter
  trust <MAC>
  connect <MAC>
  quit

# 5. Check
bluetoothctl info <MAC> | grep -E "Paired|Bonded|Connected"   # all should be "yes"

# 6. (Optional) turn Secure Connections back on — the existing bond keeps working
sudo btmgmt power off && sudo btmgmt sc on && sudo btmgmt power on
```

## Notes
- `sc off` only lasts until reboot or a bluetoothd restart; the pairing (bond) stays.
- The `sc on/off` commands power-cycle the adapter, so the keyboard **disconnects briefly**.
  If Bluetooth stays off afterwards (e.g. `power on` didn't run because sudo re-prompted),
  just switch Bluetooth back on — the keyboard reconnects and stays paired.
  Check the setting with `sudo btmgmt info | grep "current settings"` (`secure-conn` = on).
- Legacy pairing is weaker: someone sniffing Bluetooth **during the pairing moment**
  could in theory derive the key. Pair somewhere you're not worried about that.
- Try the normal way first on a new PC — many controllers (e.g. Intel) pair fine with SC on.
- If pairing still fails, try a different Easy-Switch channel, and capture with
  `sudo btmon -w file.snoop` and read it with `btmon -r file.snoop | grep -A8 SMP:`
  to see where the exchange stops.
- When running `bluetoothctl` from a script, pipe it through `script -qfc bluetoothctl /dev/null`
  so it gets a terminal; otherwise its pairing agent may fail to register.
