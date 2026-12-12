---
title: Works With OnlyKey
description: Services, apps and operating systems that work with OnlyKey - security keys (FIDO2, U2F, passkeys), TOTP, Yubico OTP, challenge-response, OpenPGP, SSH, age and post-quantum encryption
slug: workswithonlykey
last_updated: Dec, 11, 2026
keywords: OnlyKey, works with OnlyKey, Integrations, FIDO2, U2F, passkey, TOTP, OpenPGP, SSH, age, post-quantum
---

# Works With OnlyKey

OnlyKey works with practically any service or application, because it speaks the standards that sites and apps already use:

| Standard | What it works with | Learn more |
| --- | --- | --- |
| **Security key** (FIDO2, WebAuthn, FIDO U2F, passkeys on a security key) | Any site that lets you add a "security key", in Chrome, Edge, Firefox, Safari and Brave on Windows, macOS, Linux, ChromeOS, Android and iOS | [Security keys](/usersguide#universal-2nd-factor-u2f), [Mobile](/mobile) |
| **Authenticator codes** (OATH TOTP) | Any site that offers "authenticator app" or Google Authenticator codes | [TOTP](/usersguide#google-authenticator-totp) |
| **Yubico OTP** | Sites and apps that accept YubiKey one-time passwords | [Yubico OTP](/usersguide#Yubico-one-time-password) |
| **Challenge-response** (HMAC-SHA1) | KeePassXC and other apps that support YubiKey challenge-response | [Challenge-response](/usersguide#challenge-response) |
| **Passwords** | Anything with a password box, including disk encryption and computer logins, because OnlyKey types like a USB keyboard | [Password manager](/features#hardware-password-manager) |
| **OpenPGP** | Encrypt, decrypt and sign messages and files, Git commit signing | [Web app](/webcrypt), [onlykey-agent](/onlykey-agent) |
| **SSH** | Any OpenSSH server, GitHub and GitLab | [OpenSSH](/openssh), [onlykey-agent](/onlykey-agent) |
| **Post-quantum** (firmware 3.1.0) | age file encryption, composite post-quantum OpenPGP keys, the Post-Quantum Vault | [Post-quantum keys](/pqc) |

The lists below link to each service's own setup page. To check a site that isn't listed, look it up on [2FA Directory](https://2fa.directory/) or [Passkeys Directory](https://passkeys.directory/): if it supports hardware security keys or authenticator codes, OnlyKey works with it. If a site has no two-factor login at all, OnlyKey still protects it by storing a long, random password.

::: grids

::: grid
::: card Online Password Managers
- [Bitwarden](https://bitwarden.com/help/setup-two-step-login-fido/) (security key)
- [1Password](https://support.1password.com/security-key/) (security key)
- [Proton Pass](https://proton.me/support/2fa-security-key) (security key on your Proton account)
- [Keeper](https://docs.keeper.io/en/enterprise-guide/two-factor-authentication) (security key, TOTP)
- [Dashlane](https://support.dashlane.com/hc/articles/26705672883602/) (passwordless sign-in with a security key)
- LastPass (Yubico OTP, [OnlyKey guide](https://onlykey.io/pages/secure-lastpass-with-onlykey))
:::
:::

::: grid
::: card Offline Password Managers
- [KeePassXC](https://keepassxc.org/docs/KeePassXC_UserGuide) (challenge-response; see [KeePassXC with OnlyKey](/usersguide#keepassxc) and the [OnlyKey guide](https://onlykey.io/pages/securing-keepassxc-with-onlykey))
- [KeePass](https://keepass.info/) (master password stored on OnlyKey)
- [Password Safe](https://pwsafe.org/) (master password stored on OnlyKey)
- [pass](https://www.passwordstore.org/) (OpenPGP with [onlykey-agent](/onlykey-agent))
:::
:::

::: grid
::: card Cloud Providers
- [Amazon AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_fido.html) (security key; [root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-fido-mfa-for-root.html))
- [Microsoft Azure / Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2) (security key)
- [Google Cloud](https://support.google.com/accounts/answer/6103523) (security key)
- [Cloudflare](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/) (security key, TOTP)
:::
:::

::: grid
::: card Cloud Storage
- [Dropbox](https://help.dropbox.com/account-access/enable-2-factor-authentication) (security key)
- [Box](https://support.box.com/hc/en-us/articles/360043697154-Multi-Factor-Authentication-Set-Up-for-Your-Account) (TOTP)
- [OneDrive](https://support.microsoft.com/en-us/accounts-billing/security/create-save-passkey) (passkey on a security key, Microsoft account)
- [Google Drive](https://support.google.com/accounts/answer/6103523) (security key on your Google account)
- [Proton Drive](https://proton.me/support/2fa-security-key) (security key on your Proton account)
:::
:::

::: grid
::: card Enterprise Authentication
- [Google Workspace](https://support.google.com/accounts/answer/6103523) (security key)
- [Microsoft 365 / Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2) (security key; [OnlyKey guide](https://onlykey.io/pages/securing-azure-ad-and-office-365-with-onlykey))
- [Okta](https://help.okta.com/en-us/content/topics/security/mfa-webauthn.htm) (FIDO2 WebAuthn)
- [Duo](https://guide.duo.com/security-keys) (security key)
- [Active Directory](/activedirectory)
- [SAASPASS](https://saaspass.com/)
:::
:::

::: grid
::: card Software Development
- [GitHub](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) (security key, TOTP; [OnlyKey guide](https://onlykey.io/pages/secure-github-and-gitlab-accounts-with-onlykey-2))
- [GitLab](https://docs.gitlab.com/user/profile/account/two_factor_authentication/) (security key, TOTP)
- [Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/enable-two-step-verification/) (security key, TOTP)
- [npm](https://docs.npmjs.com/configuring-two-factor-authentication) (security key)
- Git commit signing with [onlykey-agent](/onlykey-agent)
:::
:::

::: grid
::: card SSH
- [OpenSSH](/openssh) (FIDO2 `ed25519-sk` and `ecdsa-sk` keys, including resident keys)
- [onlykey-agent](/onlykey-agent) (SSH keys derived on or stored in OnlyKey)
- [GitHub SSH with a security key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [GitLab SSH](https://docs.gitlab.com/user/ssh/)
:::
:::

::: grid
::: card OpenPGP
- [OnlyKey web app](/webcrypt) at [apps.onlykey.io](https://apps.onlykey.io/)
- [GnuPG](https://gnupg.org/) with [onlykey-agent](/onlykey-agent) (onlykey-gpg)
- [Proton Mail](https://proton.me/mail) ([import your key](/importpgp))
- [Keybase](https://keybase.io/) ([import your key](/importpgp), [video](https://www.youtube.com/watch?v=TluqGOwyxyk))
- [Mailvelope](https://mailvelope.com/)
:::
:::

::: grid
::: card Post-Quantum Encryption
Needs firmware 3.1.0 ([Upgrade Guide](/upgradeguide)).
- [age](https://age-encryption.org/), [rage](https://github.com/str4d/rage) and [typage](https://github.com/FiloSottile/typage) ([age with OnlyKey](/age), X-Wing keys)
- [Composite post-quantum OpenPGP keys](/pqc#composite-pgp) ([RFC 9980](https://www.rfc-editor.org/rfc/rfc9980); made with [rsop](https://codeberg.org/heiko/rsop) or OpenPGP.js)
- [Post-Quantum Vault](/vault)
- [Web app age and PQC-PGP pages](/webcrypt#pqc-pgp)
:::
:::

::: grid
::: card Full Disk Encryption
- [BitLocker](/full-disk-encryption)
- [LUKS](/full-disk-encryption)
- [VeraCrypt](https://veracrypt.io/) ([OnlyKey setup](/full-disk-encryption))
:::
:::

::: grid
::: card Operating Systems
- Windows, macOS and ChromeOS (no drivers needed)
- [Linux](/linux) (udev rule) and [Windows Subsystem for Linux](/wsl)
- [Android and iOS](/mobile)
- [Virtual machines](/virtualmachines)
- [Qubes OS](/qubes)
- [Tails](https://tails.net/)
- Linux login and sudo with [pam-u2f](https://developers.yubico.com/pam-u2f/) (security key)
:::
:::

::: grid
::: card Social Media
- [Facebook and Instagram](https://www.meta.com/safety/topics/safety-basics/tools/security/) (two-factor authentication)
- [X (Twitter)](https://help.x.com/en/managing-your-account/two-factor-authentication) (security key, TOTP)
- [Discord](https://support.discord.com/hc/en-us/articles/219576828) (security key, TOTP)
- [Reddit](https://support.reddithelp.com/hc/en-us/articles/360043470031) (TOTP)
:::
:::

::: grid
::: card Cryptocurrency Exchanges
- [Coinbase](https://help.coinbase.com/en/coinbase/getting-started/verify-my-account/security-keys-faq) (security key)
- [Kraken](https://support.kraken.com/articles/how-to-enable-multiple-2fa) (passkey on a security key, TOTP)
:::
:::

:::

This list includes many common solutions, but OnlyKey will work with practically any service or application. If a site supports 2FA then chances are OnlyKey is supported; if a site does not support 2FA then OnlyKey is still supported for secure passwords. For which firmware and software versions each feature needs, see [Version Compatibility](/compatibility).
