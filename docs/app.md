---
title: OnlyKey App
description: The OnlyKey App is used for the initial setup and configuration of OnlyKey. Supported on Windows, macOS, and Linux.
slug: app
last_updated: Dec, 7, 2023
keywords: OnlyKey, App
---

# OnlyKey App

This is the official app for **OnlyKey**

OnlyKey can be purchased here: [OnlyKey order](https://onlykey.io/products)

## About

**OnlyKey App** is an app to be used along with an OnlyKey device. The app is used for things like:

- Initial setup of OnlyKey (PINs)
- Configuration of accounts (Slots)
- Loading keys for OpenPGP and secure backup (Keys)
- Backup and restore of OnlyKey (Backup/Restore)
- Setting OnlyKey preferences (Preferences)
- Setting advanced options (Advanced)

*The app is required on all systems where Google Authenticator (TOTP) is used*

For information on using the app with OnlyKey see the [OnlyKey User's Guide](/usersguide)

### Install OnlyKey App {#app-desktop}

:::callout
**Step 1.** Download installer
:::

::: tabs
== tab macOS
[**Download for macOS**](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0.dmg)

OnlyKey App 6.0.0, a universal app for Apple silicon and Intel Macs, signed and notarized.
== tab Windows
[**Download for Windows**](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0.exe)

OnlyKey App 6.0.0, signed by CryptoTrust LLC.
== tab Linux
[**Download for Linux**](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0_amd64.deb)

OnlyKey App 6.0.0 for Debian and Ubuntu (amd64). The .deb also installs the OnlyKey UDEV rule.

If a UDEV rule has not been created previously, follow the instructions [here](/linux). The OnlyKey app may also be installed via snapcraft - [Linux Guide](/linux).
:::

:::callout
**Step 2.** Install and launch the app.
:::

:::tip "💡 Pro Tip"
You can ensure the integrity of your downloaded file by verifying the checksum. <br>macOS (OnlyKey_6.0.0.dmg) SHA 256 CHECKSUM: 4a3d6ed88039cc97b7a1b328d1ee3da9ada06832b4b29a69159be29ef7a003f4<br>Windows (OnlyKey_6.0.0.exe) SHA 256 CHECKSUM: b746adca98d0fd90e79f40a42159eb504f77bef274c7ff5f5d905a763e7eca6b<br>Linux (OnlyKey_6.0.0_amd64.deb) SHA 256 CHECKSUM: e3b0b6ae44c6a05d666e036fb9ee21e0633333865273c8c148f8808ee0a0926f<br>The Linux .deb is also signed with GPG: download [OnlyKey_6.0.0_amd64.deb.sig](https://github.com/trustcrypto/OnlyKey-App/releases/download/v6.0.0/OnlyKey_6.0.0_amd64.deb.sig) and run `gpg --verify OnlyKey_6.0.0_amd64.deb.sig OnlyKey_6.0.0_amd64.deb`.<br> [ **Linux App GPG Public Key**](https://github.com/trustcrypto/OnlyKey-App/releases/download/v5.3.0/CryptoTrust_LLC_pub.asc) A1D6 4A3B 496C B0F3 6E12 B46F 9A9F 520D 44EA 53D1<br>Release notes and all files: [OnlyKey App 6.0.0](https://github.com/trustcrypto/OnlyKey-App/releases/tag/v6.0.0)
:::

If you have an OnlyKey to set up, once you have installed the app proceed to [OnlyKey Setup](/usersguide#onlykey-setup)

### OnlyKey Chrome App {#onlykey-chrome-app}

:::warning "⚠️ No Longer Supported"
The OnlyKey Chrome App is **deprecated**. Google has ended support for Chrome Apps — ChromeOS 138 (July 2025) was the last ChromeOS release that supported user-installed Chrome apps, and Chrome Apps were removed from desktop Chrome, Chromium, Brave, and Edge in earlier releases. Use the desktop OnlyKey App for macOS, Windows, or Linux instead. The instructions below are retained for reference only.
:::

The Chrome app has limited features and was only intended for use where the desktop app is unavailable, such as on ChromeOS or unsupported ARM based operating systems. 

### ChromeOS

:::callout
**Step 1.** Open the Chrome (Chromium, Brave, Edge) Web Browser. If you do not have the chrome web browser installed you can install this by following the instructions here: [https://www.google.com/chrome/browser/desktop/](https://www.google.com/chrome/browser/desktop/)
:::

:::callout
**Step 2.** Click [here](https://chrome.google.com/webstore/detail/onlykey-configuration/adafilbceehejjehoccladhbkgbjmica) to browse to the OnlyKey Configuration Web app on the Chrome Web Store and select 'Add to Chrome'
:::

![](/assets/image41.png)

:::callout
**Step 3.** When prompted select ''Add App''
:::

![](/assets/image12.png)

:::callout
**Step 4.** To launch the OnlyKey Configuration App select the top right menu icon -> Bookmarks -> Show Bookmarks Bar to enable the bookmarks bar to become visible. Then select the Apps icon (Or alternatively browse to ''chrome://apps/'') and then select the ''OK'' icon to launch the OnlyKey App.
:::

![](/assets/image33.png)
<br>
<br>
![](/assets/image17.png)
<br>
<br>

### ARM Operating Systems

:::callout
**Step 1.** Download the OnlyKey Chrome App Zip file [here](https://github.com/trustcrypto/OnlyKey-App/releases/download/v5.3.6/OnlyKey_Chrome_App.zip).
:::

:::callout
**Step 2.** Go to the Extensions settings in your Chrome, Edge, or Brave browser (chrome://extensions, edge://extensions, or brave://extensions) and select 'Developer Mode' to enable loading extensions
:::

:::callout
**Step 3.** Unzip the OnlyKey Chrome App Zip file and select 'Load Unpacked' on the Extensions screen. Select the OnlyKey_Chrome_App folder, this will load the unpacked OnlyKey Chrome App.
:::

## Support

Check out the [OnlyKey Support Forum](https://forum.onlykey.io)

Check out the [OnlyKey Documentation](https://docs.onlykey.io)

## Source

[OnlyKey App on Github](https://github.com/trustcrypto/OnlyKey-App)


