---
title: OnlyKey Docs
description: This is the official OnlyKey documentation site. Select from the topics shown below or from the left sidebar.
slug: index
keywords: homepage
---

## Get Started With OnlyKey

:::note
**OnlyKey firmware 3.1.1 is available**, a fix release for 3.1.0, which brought post-quantum keys, [age](/age) file encryption, a [Post-Quantum Vault](/vault) and a new web app at [apps.onlykey.io](https://apps.onlykey.io). Back up your OnlyKey first, then follow the [Upgrade Guide](/upgradeguide).
:::

::: grids

::: grid
::: card Start Here
The first step in getting started with OnlyKey is to follow the [steps here](https://onlykey.io/start). This will ensure you stay up to date on important OnlyKey updates.

::: button "Start Here" https://onlykey.io/start primary
:::
:::

::: grid
::: card User's Guide
The user's guides for OnlyKey and OnlyKey DUO provide step-by-step instructions for configuring and using the device.

::: button "User's Guide" /usersguide primary
::: button "DUO User's Guide" /duousersguide primary
:::
:::

::: grid
::: card Knowledge Base
The Knowledge Base contains guides and information for using OnlyKey in specific applications.

::: button "Knowledge Base" /#knowledge-base primary
:::
:::

::: grid
::: card Support
If you are having issues that are not addressed in the [OnlyKey User's Guide](/usersguide), [OnlyKey DUO User's Guide](/duousersguide), or [FAQs](/faq), check out the [OnlyKey Support forum](https://forum.onlykey.io).

::: button "Support" https://forum.onlykey.io primary
:::
:::

:::

### OnlyKey Apps and Software {#apps}

**[OnlyKey Desktop App](/app)** is used for setup and configuration of OnlyKey. Supported on Windows, macOS, and Linux.

**[OnlyKey WebCrypt](/webcrypt)** is the OnlyKey web app at [apps.onlykey.io](https://apps.onlykey.io) (apps.crp.to for firmware 3.0.4 and older). It is a way to securely use OnlyKey in the browser. The Webcrypt app loads everything necessary to encrypt messages and files directly in the local browser without the need to send messages or files over the Internet. Data between [OnlyKey](https://onlykey.io) and the local browser is end-to-end encrypted. WebCrypt integrates with services like [Keybase](https://keybase.io/) and [Proton Mail](https://proton.me/mail) to provide OpenPGP encryption and key management everywhere on-the-go. Supports browsers Chrome, Chromium/Brave, and Firefox. Supports Windows, Mac, Linux, Android and iOS.

**[OnlyKey Agent](/onlykey-agent)** is a hardware-based SSH and GPG agent that allows offline cold storage of your SSH and OpenPGP keys. SSH is a popular remote access tool that is often used by administrators and with OnlyKey remote access can be passwordless by physically pressing OnlyKey button to log in. GPG (or GnuPG) is a versatile OpenPGP tool that provides encryption and signing. Instead of keeping keys on a computer, OnlyKey generates and securely stores your keys off of the computer and you can still easily use SSH and GPG.

**[OnlyKey Firmware](/firmware)** - This is the software that runs on the OnlyKey itself. The OnlyKey firmware is open source and can be loaded onto the OnlyKey by following the instructions in the User's Guide.

The firmware releases can be found [here.](https://github.com/trustcrypto/OnlyKey-Firmware/releases)

**[Post-Quantum Keys](/pqc)** - ML-KEM-768 and X-Wing keys, and composite post-quantum OpenPGP keys, on OnlyKey firmware 3.1.0.

**[age with OnlyKey](/age)** - Encrypt and decrypt files with age, rage and typage using a post-quantum key on your OnlyKey.

**[Post-Quantum Vault](/vault)** - Keep secrets in your browser, each encrypted to its own post-quantum key on your OnlyKey.

**[OnlyKey CLI](/command-line)** - The OnlyKey Command-Line Utility is a command line tool targeted towards more advanced users. This can be used for configuration, scripting, and testing.

### OnlyKey Knowledge Base {#knowledge-base}

The Knowledge Base contains guides and information for using OnlyKey in specific applications.

**[Linux Guide](/linux)** - Guide for using OnlyKey on Linux and creating a UDEV rule for OnlyKey.

**[Windows Active Directory Guide](/activedirectory)** - Follow this guide to use OnlyKey for Windows Active Directory and Microsoft Entra ID (Azure AD) for 2-factor Authentication and Protection from Ransomware.

**[OpenSSH Guide](/openssh)** -  OnlyKey can be used with OpenSSH to provide multi-factor authentication on SSH keys

**[Virtual Machine Guide](/virtualmachines)** - How to use OnlyKey with VMware and Virtualbox.

**[Qubes OS Guide](/qubes)** - How to use OnlyKey with Qubes OS.

**[Upgrade Guide](/upgradeguide)** - Follow this guide to upgrade OnlyKey desktop app and firmware.

**[User Input Modes and Webcrypt Access](/user-input-modes)** - Choose how OnlyKey asks you to confirm each kind of key operation, and what the web app may use.

**[Version Compatibility](/compatibility)** - Which firmware works with which app, web app and command-line tools.

**[Import OpenPGP keys from Protonmail, Keybase, and Mailvelope](/importpgp)** - Export OpenPGP keys from popular services and load onto OnlyKey

**[Full-Disk Encryption Guide](/full-disk-encryption)** - Use OnlyKey to unlock encrypted hard drives and use with Head-less server.

**[Works with OnlyKey](/workswithonlykey)** - A list of applications and things that work with OnlyKey

**[International Travel Edition Guide](/ite)** - For OnlyKeys with the International Travel Edition firmware, which was removed in firmware 3.1.0.

**[Plausible Deniability Setup Guide](/pdguide)** - For OnlyKeys already set up with plausible deniability. It can no longer be set up on firmware 3.1.0.

