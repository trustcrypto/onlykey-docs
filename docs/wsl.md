---
title: Using OnlyKey with Windows Subsystem for Linux
description: How to use OnlyKey with Windows Subsystem for Linux (WSL 2)
slug: wsl
last_updated: Dec, 11, 2026
keywords: OnlyKey, WSL, WLS2, onlykey-agent
---

## Windows Subsystem for Linux (WSL 2) Support

WSL 2 does not have access to USB devices by default. OnlyKey is supported on WSL 2 by connecting it with the open-source [usbipd-win](https://github.com/dorssel/usbipd-win) project, as described in the Microsoft article [Connect USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb).

:::tip "💡 Pro Tip"
You may not need WSL at all: [onlykey-agent](/onlykey-agent#installation) works with the OpenSSH that comes with Windows and with Gpg4win, and [onlykey-cli](/command-line#installation) runs on Windows directly.
:::

### Step 1. Install WSL 2 and usbipd-win on Windows

- From an administrator PowerShell, install WSL 2 and the default Ubuntu distribution, then reboot when asked:
```
> wsl --install
```
- Install usbipd-win (version 4 or later):
```
> winget install --interactive --exact dorssel.usbipd-win
```

### Step 2. Install onlykey-agent and onlykey-cli in WSL

Open Ubuntu (WSL) and install the dependencies, the OnlyKey udev rule, and the OnlyKey tools.

:::note
Current Ubuntu releases mark the system Python as externally-managed ([PEP 668](https://peps.python.org/pep-0668/)), so the commands below install the tools with **pipx** instead of a system `pip3 install`.
:::

```
$ sudo apt update && sudo apt upgrade -y
$ sudo apt install pipx python3-tk libusb-1.0-0-dev libudev-dev -y
$ pipx install onlykey
$ pipx install --system-site-packages onlykey-agent
$ pipx ensurepath
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && sudo udevadm trigger
```

With usbipd-win 4 or later and a current WSL kernel, nothing else (such as `linux-tools` or `usbip`) has to be installed in Linux.

### Step 3. Attach OnlyKey to WSL

- From an administrator PowerShell, share the OnlyKey once (this setting stays until you remove it):
```
> usbipd bind --hardware-id 1d50:60fc
```
- From a normal PowerShell, attach it to WSL. Do this each time you plug in the OnlyKey or restart WSL:
```
> usbipd attach --wsl --hardware-id 1d50:60fc
```
  To re-attach it automatically whenever it is plugged in, add `--auto-attach` and leave the window open.
- While attached, the OnlyKey is not available to Windows. To give it back, run `usbipd detach --hardware-id 1d50:60fc` or unplug it.

Then run any [onlykey-cli](/command-line) or [onlykey-agent](/onlykey-agent) commands as described in the [documentation](/index#apps).
