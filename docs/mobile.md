---
title: Using OnlyKey with Mobile Devices (iPhone and Android)
description: How do I use OnlyKey with mobile devices like iPhone and Android?
slug: mobile
last_updated: Dec, 11, 2026
keywords: OnlyKey, Android, mobile, iPhone, iOS
---

### OnlyKey For iPhone and Android

Modern mobile devices like [iPhone](https://webkit.org/blog/11312/meet-face-id-and-touch-id-for-the-web/) and [Android](https://fidoalliance.org/news-your-google-android-7-phone-is-now-a-fido2-security-key/) already contain a security key (FIDO2 authenticator) and support strong authentication features like TouchID and FaceID.

What works well for most mobile users is to use OnlyKey for the first login to a new app. After the first login the app has the option to enable Touch/FaceID to log in from then on. This allows enforcing strong passwords (typed by OnlyKey) and two-factor authentication while also not requiring to plug OnlyKey in each time.

Using OnlyKey for the first login to a new app is easy and no adapter is required for [OnlyKey DUO](https://onlykey.io/duo) (USB-C) devices. For OnlyKey (USB-A) and iPhone a USB adapter is available [here](https://onlykey.io/collections/accessories-1).

### Mobile Security Considerations

Before using a security key with a mobile device here are some considerations.

|  | Built-in Security Key | USB Security Key | NFC Security Key |
|-------|--------|---------|---------|
| Physical Security* | Medium | High | Low |
| Convenience | High | Low | Medium |

*NFC devices are vulnerable to attacks from a close proximity (someone bumps into you) while USB and built-in security keys require physical access (someone steals your phone/key and your fingerprint/pin). A mobile device's built-in security key is generally both higher security and more convenient than an NFC device.

#### How to Use Built-in Security Key on Android

Android Example:
- Open the Chrome browser and browse to [https://www.passwordless.dev/mfa#heroFoot](https://www.passwordless.dev/mfa#heroFoot).
- Create a test account, and when prompted select "Use this device with Fingerprint or PIN" to register, do the same to sign in.
![](/assets/android-built-in.png)

#### How to Use Built-in Security Key on iOS

iOS Example:
- Open the Safari (14 or later) browser and browse to [https://www.passwordless.dev/mfa#heroFoot](https://www.passwordless.dev/mfa#heroFoot).
- Create a test account, and when prompted select the built-in security key to register, do the same to sign in.

:::tip "💡 Pro Tip"
Built-in Mobile Biometric 2FA Works Together with OnlyKey <br>OnlyKey can be used together with mobile apps that permit login via fingerprint (Touch ID / Face ID). Just use OnlyKey to enter password and/or 2FA for the mobile app first time login, then once logged in enable the built-in mobile biometric 2FA for future logins.
:::

### OnlyKey Mobile Prerequisites

- Ensure the latest firmware is loaded on OnlyKey. Instructions are available [here](/usersguide#loading-onlykey-firmware) for loading firmware.
- Connect to mobile device using adapter. On-the-go USB-C, Lightning and multi adapters may also be purchased [here](https://onlykey.io/collections/accessories-1).
- To encrypt/decrypt a key must be loaded on OnlyKey. Instructions are available [here](/importpgp#generating-keys).

### Android/iOS Static Password, TOTP, and Yubikey OTP Support

Since the OnlyKey is essentially detected by mobile device as a keyboard, the username / password / Yubikey® OTP login features will work.

The TOTP feature requires the correct time in order to generate correct codes. In order to set the time on OnlyKey browse to https://apps.onlykey.io (firmware 3.1.0; https://apps.crp.to for firmware 3.0.4 or older) from Chrome or Firefox in Android (Safari in iOS) and select **Set Time for OTP 2FA** before trying to login.

### Using OnlyKey as a Security Key on Android

Registering and logging in with OnlyKey as a security key on Android is almost the same as using on a desktop computer. This is currently supported using Firefox and Chrome browsers for Android. To use OnlyKey as a security key:

- Plug OnlyKey into mobile device using adapter
- Enter PIN to unlock OnlyKey
- Browse to the site you wish to use OnlyKey with
- Register OnlyKey as a security key (Android has several pop up messages that you must accept to proceed)
- Once registered you can use OnlyKey as a security key to login

:::note
If you have already registered OnlyKey as a security key for a website on desktop computer you may still have to re-register security key on Android.
:::

### Using OnlyKey to encrypt and decrypt files on Android {#encrypt-files-android}

The [OnlyKey web app](/webcrypt) works in Chrome and Firefox for Android. It runs entirely in the browser and talks to the OnlyKey the same way a security key does.

To encrypt a file:

- Plug OnlyKey into the mobile device using an adapter, and enter your PIN to unlock it
- Browse to [Encrypt › File](https://apps.onlykey.io/app/encrypt-file) (firmware 3.1.0 or later) or https://apps.crp.to/encrypt-file (firmware 3.0.4 or older)
- Enter the recipient's Keybase username or Protonmail address, or paste their public key. To sign, also enter your own
- Choose the file and select **Encrypt and Sign**
- Accept the security key prompts the browser shows, and confirm on the OnlyKey when asked

To decrypt a file:

- Browse to [Decrypt › File](https://apps.onlykey.io/app/decrypt-file) (firmware 3.1.0 or later) or https://apps.crp.to/decrypt-file (firmware 3.0.4 or older)
- Choose the encrypted file (usually ending in `.gpg`) and select **Decrypt and Verify**, or **Decrypt Only**
- Accept the browser prompts and confirm on the OnlyKey. The decrypted file downloads to the device

The [age](https://apps.onlykey.io/app/age-encrypt) pages and the [Post-Quantum Vault](/vault) work the same way on firmware 3.1.0 or later. For every step, see [OnlyKey WebCrypt](/webcrypt).

:::tip "💡 Pro Tip"
Whether the OnlyKey asks for a button press or a 3-digit challenge code is set under **Preferences › User Input Modes** in the OnlyKey App. See [User Input Modes](/user-input-modes).
:::

### Using OnlyKey as a Security Key on iOS

Registering and logging in with OnlyKey as a security key on iOS is almost the same as using on a desktop computer. This is currently supported using the iOS Safari browser. To use OnlyKey as a security key:

- Plug OnlyKey into mobile device using adapter
- Enter PIN to unlock OnlyKey
- Browse to the site you wish to use OnlyKey with
- Register OnlyKey as a security key (iOS may have several pop up messages that you must accept to proceed)
- Once registered you can use OnlyKey as a security key to login

:::note
If you have already registered OnlyKey as a security key for a website on desktop computer you may still have to re-register security key on iOS.
:::


