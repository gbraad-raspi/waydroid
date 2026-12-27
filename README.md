Waydroid on Raspberry Pi 4
==========================


This used the latest Raspberry Pi OS release as of writing
  - Debian 13 trixie, kernel 6.18.65+rpt-rpi-v8  
    https://downloads.raspberrypi.com/raspios_arm64/images/raspios_arm64-2026-12-24/2026-12-24-raspios-trixie-arm64.img.xz


## Install Waydroid

```sh
curl -s https://repo.waydro.id | sudo bash
sudo apt-get update
sudo apt install waydroid
waydroid
```

Aftr this you install the Android OS image.

```sh
waydroid start
```

```sh
waydroid show-full-ui
```

will not work.

There were two separate problems.


## Problem 1: waydroid-net.sh fails

`waydroid-net.sh` sets up the `waydroid0` bridge and NAT rules.
It failed with:

```
modprobe: FATAL: Module ip_tables not found
iptables v1.8.11 (legacy): can't initialize iptables table `filter'
```

### Cause

The script checks for `iptables-legacy` first, and only uses `iptables` when `iptables-legacy` is missing:

```
IPTABLES_BIN="$(command -v iptables-legacy)"
if [ ! -n "$IPTABLES_BIN" ]; then
    IPTABLES_BIN="$(command -v iptables)"
fi
```

Debian installs `iptables-legacy` from the `iptables` package, so the script always picks it.
This Raspberry Pi kernel has no legacy xtables support:

```
# CONFIG_NETFILTER_XTABLES_LEGACY is not set
```

There is no `ip_tables` module in `/lib/modules/6.18.65+rpt-rpi-v8`.
Legacy iptables cannot work on this kernel.
nftables works, and `/usr/sbin/iptables` already points to `iptables-nft` through alternatives.

### Fix

Change the script to use `iptables-nft` and `ip6tables-nft` first.

```
sudo cp -a /usr/lib/waydroid/data/scripts/waydroid-net.sh /usr/lib/waydroid/data/scripts/waydroid-net.sh.orig
sudo sed -i 's/command -v iptables-legacy/command -v iptables-nft/; s/command -v ip6tables-legacy/command -v ip6tables-nft/' /usr/lib/waydroid/data/scripts/waydroid-net.sh
```

Check the result:

```
sed -n '35,42p' /usr/lib/waydroid/data/scripts/waydroid-net.sh
```

Now `waydroid-net.sh start` returns 0 and creates the bridge and NAT rule.
The `waydroid` package owns this script. A package upgrade would overwrite the patch.
Use `dpkg-divert` to keep the patched file after package upgrades:

```
sudo cp /usr/lib/waydroid/data/scripts/waydroid-net.sh /tmp/waydroid-net.sh.patched
sudo dpkg-divert --local --rename --divert /usr/lib/waydroid/data/scripts/waydroid-net.sh.distrib /usr/lib/waydroid/data/scripts/waydroid-net.sh
sudo install -m 755 -o root -g root /tmp/waydroid-net.sh.patched /usr/lib/waydroid/data/scripts/waydroid-net.sh
```

Check the diversion:

```
dpkg-divert --list | grep waydroid-net
```

Package upgrades now install the stock script as `waydroid-net.sh.distrib` and leave the patched `waydroid-net.sh` in place.


## Problem 2: container starts, then Android dies

After the network fix, the container started.
Then Android `init` aborted and the container stopped.
The kernel log showed:

```
init: Service 'lmkd' (pid 291) exited with status 0
init: critical process 'lmkd' exited 4 times before boot completed
init: InitFatalReboot: signal 6
```

### Cause

Android `lmkd` (low memory killer daemon) needs memory pressure data.
It reads `/proc/pressure/memory`.
The file did not exist.

Two kernel settings caused this:

1. The Pi kernel has `CONFIG_PSI_DEFAULT_DISABLED=y`, so PSI is off unless `psi=1` is on the kernel command line.
2. The Raspberry Pi device tree `chosen/bootargs` includes `cgroup_disable=memory`. The bootloader merges this with `cmdline.txt`, so the memory cgroup controller is off too.

Without PSI and without the memory cgroup, `lmkd` exits with status 0.
`init` treats this as a critical failure and reboots the container.

### Fix

Add `psi=1` to the kernel command line and reboot:

```
sudo cp -a /boot/firmware/cmdline.txt /boot/firmware/cmdline.txt.bak
sudo sed -i '1s/$/ psi=1/' /boot/firmware/cmdline.txt
sudo reboot
```

After the reboot, check:

```
cat /proc/pressure/memory
```

The file now exists. `ps` shows `lmkd` running.
`cgroup_disable=memory` is still in `/proc/cmdline`. Waydroid works with PSI alone.
The change is stored in `/boot/firmware/cmdline.txt` and survives reboot.


## Persistence

All fixes survive reboot:

- `/boot/firmware/cmdline.txt` keeps `psi=1`.
- `waydroid-net.sh` stays patched. `dpkg-divert` protects it from package upgrades.
- `waydroid-container.service` is enabled and starts at boot.

The Waydroid session is per user. Start it after login.
Android needs about one minute to configure the network after the container starts.
Ping or DNS can fail right after start until the boot completes.

## Start Waydroid

Log in on the Pi desktop and start the session:

```
waydroid session start
```

Or start the UI directly:

```
waydroid show-full-ui
```

From an SSH session, point the session at the desktop Wayland socket:

```
XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-0 waydroid session start
```

## Check the state

```
waydroid status
waydroid prop get sys.boot_completed
```

Expected:

```
Session:        RUNNING
Container:      RUNNING
IP address:     192.168.240.112
```

`sys.boot_completed` returns `1`.

## Changed files and settings

- `/usr/lib/waydroid/data/scripts/waydroid-net.sh` - use `iptables-nft` and `ip6tables-nft`. Protected with `dpkg-divert`; stock versions go to `waydroid-net.sh.distrib`. Original saved as `waydroid-net.sh.orig`.
- `/boot/firmware/cmdline.txt` - added `psi=1`. Original saved as `cmdline.txt.bak`.
