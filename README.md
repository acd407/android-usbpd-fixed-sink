# android-usbpd-fixed-sink

A small kernel patch that makes an Android phone's USB-C port behave like the
port of a real USB stick: **a passive, fixed sink**.

It targets Qualcomm's USB PD policy engine
(`drivers/usb/pd/policy_engine.c`) and is meant for phones that are used as
USB mass-storage gadgets (for example with
[SimpleBoot](https://github.com/acd407/SimpleBoot)).

---

## Why

A phone used as a USB stick has to look like one on the wire. A real stick:

- presents `Rd` on CC and never drives `Rp`;
- never sources VBUS;
- never runs a USB host stack;
- keeps no state across VBUS power cycles — power off, power on, it starts
  from scratch as a plain sink.

Qualcomm's PD engine does the opposite by default:

- the port is DRP and competes for the source role;
- it restores `POWER_SUPPLY_TYPEC_PR_DUAL` on every disconnect;
- if it ever ran as host, switching back to device tears down the xHCI host
  stack.

When a host powers up **with the cable already attached**, it may therefore
see a device that keeps trying to become the source. Some host firmwares
respond by refusing to supply VBUS or to enumerate the device at all. Plugging
the cable in after the host is up happens to produce a clean attach event,
which is why "replug it" often works — but that is not how a USB stick
behaves.

## What the patch does

Adds a `device_only` module parameter (default **on**) that pins the Type-C
port to a fixed sink:

| Location | Behaviour with `device_only=1` |
|---|---|
| probe | charger Type-C power role is set to sink before the port starts |
| `set_power_role()` | a `PR_SRC` request is rewritten to `PR_SINK` |
| `usbpd_process_typec_mode()` | does not take the source role when a sink is attached |
| `start_usb_host()` | returns immediately; the xHCI host stack is never started |
| disconnect handling | keeps `PR_SINK` instead of restoring `PR_DUAL`, and keeps `forced_pr` at sink |
| `usbpd_typec_port_type_set()` | `dual` keeps sink; `sink` configures the charger directly; timeouts keep sink |

The result is a port that, from kernel probe time on (before Android
userspace and any app is running), only ever presents `Rd`, never outputs
VBUS, and never enters host mode — electrically indistinguishable from a
passive USB stick.

## Apply

The patch is against a 4.19-era Qualcomm kernel tree. Check it first:

```sh
git apply --check patches/0001-usbpd-device-only-sink.patch
git apply patches/0001-usbpd-device-only-sink.patch
```

or, to keep authorship:

```sh
git am patches/0001-usbpd-device-only-sink.patch
```

Function names and surrounding context differ between vendor trees; if the
patch does not apply cleanly, the six call sites listed above are the ones to
port by hand.

## Build and flash

Build the kernel exactly as you normally would for the device and flash the
resulting boot image. If you only replace the kernel and keep the existing
vendor modules, keep the kernel release string identical to the running one
so module versioning still matches (for example by pinning
`CONFIG_LOCALVERSION` and `scripts/setlocalversion`).

## Verify

With no cable attached (or a host that is powered off):

```sh
cat /sys/class/power_supply/usb/typec_power_role    # expect: sink
ls /sys/bus/usb/devices/                            # no usb1/usb2 xHCI root hubs
cat /sys/module/policy_engine/parameters/device_only # expect: Y
```

Then mount the mass-storage gadget and power on the host **without
replugging**: the host should see the disk through a normal cold boot.

## Trade-off: no USB host / OTG

While `device_only=1` the phone cannot act as a USB host. That is intentional —
a stick does not become a host. To use OTG:

```sh
echo 0 > /sys/module/policy_engine/parameters/device_only
echo dual > /sys/class/typec/port0/port_type
```

To make host mode the default, change the initialiser to
`static bool device_only = false;` and rebuild.

## Related

- [SimpleBoot](https://github.com/acd407/SimpleBoot) — the app side: its own
  gadget, UDC exclusivity, guards, and the full design write-up:
  <https://github.com/acd407/SimpleBoot/blob/master/docs/usb-stick.md>.
- The patch is kernel code and stays under GPL-2.0.
