---
title: Using OnlyKey with Linux
description: Guide for using OnlyKey on Linux and creating a UDEV rule for OnlyKey.
slug: linux
last_updated: Dec, 11, 2026
keywords: OnlyKey, Linux, udev
---

## Using OnlyKey with Linux

### Step 1 - Linux UDEV Rule {#udev-rule}

Linux requires a UDEV rule in order for non-root users to be able to communicate with USB devices. Installing the [OnlyKey App .deb](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0_amd64.deb) will also install the UDEV rule automatically or to install manually:

- Go to [49-onlykey.rules](https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules) and download or create a copy of the file named `49-onlykey.rules` into the Linux directory: `/etc/udev/rules.d/`.

- Use the command `udevadm control --reload-rules && udevadm trigger` or restart system for changes to take effect

To complete this via terminal issue the following commands:

```
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && sudo udevadm trigger
```

### Step 2 - Install OnlyKey Desktop App {#install-app}

For Debian user's install the DEB below.

[**Linux**](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0_amd64.deb)

For other distributions, install the Flatpak, [OnlyKey_6.0.0_x86_64.flatpak](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0_x86_64.flatpak). It is a bundle file attached to the release (it is not on Flathub), and needs Flatpak installed:

```
$ flatpak install --user OnlyKey_6.0.0_x86_64.flatpak
$ flatpak run to.crp.OnlyKey
```

SHA-256 checksum: `164cf2b629a123a63d05fabcb0c89398ece4217681aca73f3877babfdfe64e12`

A Flatpak cannot install udev rules, so do [Step 1](#udev-rule) first. The in-app updater is off in the Flatpak; to update, install the newer bundle the same way.

:::warning "⚠️ Chrome App and snap"
The OnlyKey app was previously also available as a Chrome app for Brave/Chromium browsers, but Google has ended support for Chrome Apps, so this option is no longer available. The older snapcraft package was a beta that needed devmode and is no longer recommended. Use the `.deb`, the Flatpak, or **Extract and run directly** below.
:::

**Extract and run directly** method below instead.
:::

**Extract and run directly**
As an alternative you may also extract the .DEB and run the application directly:

```
$ ar xf OnlyKey*.deb
$ tar xf data.tar.xz
```

Copy the OnlyKey directory to where you want the app i.e.

```
$ sudo cp -r opt/OnlyKey/ /opt/
```

Fedora requires additional dependency

```
$ sudo dnf install libXScrnSaver
```

To launch the app run the nw file located in the OnlyKey directory, you may want to create a symlink to launch the nw file.

### Step 3 - Customization {#custom-app}

You may want to also install the OnlyKey CLI app. Follow instructions [here](/command-line)

This permits additional customizations such as scripting to automatically running commands when OnlyKey is inserted.

- One requirement of TOTP (Time-based One-time Password) is having the correct time. If OnlyKey is used on a system where the OnlyKey app is not running it will display “NOTSET” instead of the OTP code. Because OnlyKey has no battery it requires an app to send it the correct time to be able to generate TOTP codes. If you have OnlyKey command-line utility installed, adding the following to UDEV rule will automatically set the current time on OnlyKey every time you plug it: RUN+="/usr/local/bin/onlykey-cli settime"
Additional details are provided in the udev rule here - [49-onlykey.rules](https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules)

- Another example is provided for OnlyKey to blink blue whenever the udev rule is run. This is useful for visual verification of LUKS disk decryption, additional details available [here](/full-disk-encryption)


