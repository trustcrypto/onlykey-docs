---
title: Upgrade Guide
description: Follow this guide to upgrade OnlyKey to firmware 3.1.2 and the OnlyKey App 6.0.0
slug: upgradeguide
last_updated: Dec, 30, 2026
keywords: OnlyKey, Firmware, Upgrade, 3.1.2, 3.1.1, 3.1.0
---

OnlyKey firmware 3.1.2 is now available. It is a fix release for 3.1.1. If you are coming from 3.0.4 or older, it also brings everything that is new in 3.1.0, which works together with OnlyKey App 6.0.0, python-onlykey 1.3.3, onlykey-agent 1.1.18 and the web app at [apps.onlykey.io](https://apps.onlykey.io). This guide walks through the upgrade step by step.

:::warning "⚠️ Back up first"
**Create a backup of your OnlyKey before you upgrade, and keep your backup key or passphrase where you can find it.** If anything goes wrong during the upgrade, the backup is how you get your slots and keys back.

- How to back up: [Secure Encrypted Backup](/usersguide#secure-encrypted-backup-anywhere) and [Restore From Backup](/usersguide#restore-from-backup) in the User's Guide
- The upgrade steps: [Steps to Upgrade](#steps-to-upgrade) below
- About the firmware: [OnlyKey Firmware](/firmware)
:::

## Why Upgrade?

### Fixed in 3.1.2

- **Slots no longer come up empty after the inactivity lock** while the OnlyKey App is open.
- **Backups type out completely again.** On 3.1.1 the OnlyKey could reset right after `-----BEGIN ONLYKEY BACKUP-----`.
- **FIDO2 logins no longer time out** in browsers that expect regular keepalive messages while waiting for the button press (Firefox 159+).

### Changed in 3.1.2

- **FIDO2 hmac-secret needs a button press by default.** If a disk-unlock tool such as `systemd-cryptenroll` is set up to unlock without a touch (`--fido2-with-user-presence=no`), turn on [FIDO2 hmac-secret without a button press](/user-input-modes#hmac-secret) after upgrading: `onlykey-cli hmacsecretmode 1` (python-onlykey 1.3.3) in config mode, or the OnlyKey App option (6.0.2).

### Fixed in 3.1.1

- **HMAC challenge-response keys can be set again.** On 3.1.0, setting HMAC1 or HMAC2 from the OnlyKey App or onlykey-cli was refused with "Error cannot set key in reserved slot". In the OnlyKey App, set them under Advanced → Add Private Key (type HMACSHA1, slot HMAC 1 or HMAC 2) in config mode.
- **PIN entry and button presses are no longer slow or missed** when no OnlyKey app is running, including after the inactivity lock.

### New in 3.1.0 (if you are on 3.0.4 or older)

**This release includes security fixes. We recommend that all OnlyKey users update.**

It also adds new features:

- **Post-quantum keys.** ML-KEM-768 and X-Wing keys, which OnlyKey can generate itself, and composite post-quantum PGP keys.
- **Derived X-Wing keys for age** file encryption.
- **A new web app at [apps.onlykey.io](https://apps.onlykey.io)** with an authenticated, encrypted connection between the browser and OnlyKey.
- **Webcrypt policy.** Choose whether the browser may use stored keys, derived keys only, or nothing.
- **Separate confirmation settings** for stored keys and derived keys: challenge code or button press.
- **Opt-in v2 derivation for SSH/GPG keys** with onlykey-agent. Your existing derived keys do not change.
- Fixes for confirmation timeouts, large responses, Windows browser logins and keyboard layouts.

## Before You Upgrade

:::note
Please read these before upgrading:

- **Already on 3.1.0 or 3.1.1?** Upgrading to 3.1.2 keeps your slots, keys and settings. Back up first anyway.
- **KeePassXC:** challenge-response databases keep working after the upgrade. You do not need to remove challenge-response from your database first; the HMAC keys and their responses are the same on 3.0.4, 3.1.1 and 3.1.2.
- **Web app:** firmware 3.1.0 and later uses [apps.onlykey.io](https://apps.onlykey.io). OnlyKeys on firmware 3.0.4 or older keep using apps.crp.to.
- **One firmware edition:** the International Travel Edition has been removed in 3.1.0.
- **Second profile:** plausible deniability can no longer be set up; a second profile is encrypted with its own PIN. An OnlyKey that already uses plausible deniability keeps working after the upgrade.
- **OnlyKey and OnlyKey DUO** use the same firmware file.
- **SSH/GPG derived keys** created with onlykey-agent stay the same after the upgrade.
- **python-onlykey 1.3.2** (onlykey-cli) needs Python 3.10 or newer. Version 1.3.2 also fixes `onlykey-cli setkey HMAC1 h`, which failed in 1.3.1, and onlykey-agent on an OnlyKey DUO. On Windows and Linux there is also a [stand-alone onlykey-cli](/command-line#installation) that needs no Python.
- **onlykey-agent 1.1.18** shows the right challenge code on an OnlyKey DUO. Upgrade with `pip3 install --upgrade onlykey onlykey-agent`.
:::

:::warning "⚠️ Warning"
If your OnlyKey has firmware v0.2-beta.8 or earlier you must back up OnlyKey before upgrading, and restore the backup file once the firmware is upgraded.
:::

## Steps to Upgrade {#steps-to-upgrade}

:::callout
**Step 1.** **Back up your OnlyKey** - Open the OnlyKey App, go to the Backup tab and create a backup. Make sure you have your backup key or passphrase. Full instructions are in the [User's Guide](/usersguide#backup-with-onlykey-app).

![OnlyKey App 6.0.0 Backup tab](/assets/app6-backup.png)
:::

:::callout
**Step 2.** **Install OnlyKey App 6.0.0** - Download it from the [OnlyKey App releases](https://github.com/trustcrypto/OnlyKey-App/releases/tag/v6.0.0) or follow the instructions [here](/usersguide#app-desktop).

**macOS, if your previous OnlyKey App was set to open at login:** after installing 6.0.0, open System Settings → General → Login Items & Extensions. Under **Open at Login**, select the old "OnlyKey App" entry and click **–** to remove it. Otherwise the old entry can open the app full screen when you log in. To start the new app at login, turn the option on again in the OnlyKey App.
:::

:::callout
**Step 3.** **Upgrade the OnlyKey firmware** - Follow the instructions [below](#loading-onlykey-firmware).
:::

:::callout
**Step 4.** **Check your OnlyKey** - Unlock it with your PIN and confirm that your slots and keys are there. If anything is missing, restore your backup ([Restore From Backup](/usersguide#restore-from-backup)).
:::

:::callout
**Step 5.** **Update the command-line tools (if you use them)** - see below.
:::

:::note
**onlykey-cli and onlykey-agent users:** install the latest versions with `$ pip3 install --upgrade onlykey onlykey-agent`. Python 3.10 or newer is required.
:::

### Steps to Upgrade OnlyKey firmware {#loading-onlykey-firmware}

### Download Firmware {#download-firmware}

The OnlyKey App has a Firmware tab in the left-hand menu. Use it to load the latest firmware onto OnlyKey directly through the OnlyKey App.

![OnlyKey App 6.0.0 Firmware tab](/assets/app6-firmware.png)

- Download <a href="https://github.com/trustcrypto/OnlyKey-Firmware/releases/download/v3.1.2-prod/Signed_OnlyKey_3_1_2_STD.txt" target="_blank" download="Signed_OnlyKey_3_1_2_STD.txt">OnlyKey firmware 3.1.2</a>
- Go to the Firmware tab in the app
- Follow the instructions in the app to load the firmware

:::note
You can ensure the integrity of your downloaded file by verifying the checksum. <br>Signed_OnlyKey_3_1_2_STD.txt SHA 256 checksum:<br>
c2528fcce2a86b7536f45de8256341d481be606d82d80a32bdf1451b3f872589
:::

For more information on this release see the [OnlyKey firmware 3.1.2 release notes](https://github.com/trustcrypto/OnlyKey-Firmware/releases/tag/v3.1.2-prod), the [3.1.1 release notes](https://github.com/trustcrypto/OnlyKey-Firmware/releases/tag/v3.1.1-prod) and, for the features that came with 3.1.0, the [3.1.0 release notes](https://github.com/trustcrypto/OnlyKey-Firmware/releases/tag/v3.1.0-prod).

<!---
Previous release (3.1.1):
- Download [OnlyKey firmware 3.1.1](https://github.com/trustcrypto/OnlyKey-Firmware/releases/download/v3.1.1-prod/Signed_OnlyKey_3_1_1_STD.txt)
- Signed_OnlyKey_3_1_1_STD.txt SHA 256 checksum: b29ba3c08731944d05a0521f3069b65ae154793fa7be5fea489aa9d046948947

Previous release (3.1.0):
- Download [OnlyKey firmware 3.1.0](https://github.com/trustcrypto/OnlyKey-Firmware/releases/download/v3.1.0-prod/Signed_OnlyKey_3_1_0_STD.txt)
- Signed_OnlyKey_3_1_0_STD.txt SHA 256 checksum: b391eab93a4e3faed9d2969cc279694a90d4a1063126fb4b2f3d12908a69ed4a

Previous release (3.0.4):
- Download [OnlyKey Standard Edition firmware](https://github.com/trustcrypto/OnlyKey-Firmware/releases/download/v3.0.4-prod/Signed_OnlyKey_3_0_4_STD.txt)
- Signed_OnlyKey_3_0_4_STD.txt SHA 256 checksum: f895100a2f828b66ec5335fd676ef659daf87d51bfeecca5fb8bf9b7c8e259bd
-->
