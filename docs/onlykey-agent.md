---
title: OnlyKey SSH/GPG agent
description: Using OnlyKey as hardware SSH and GnuPG agent on Linux, macOS and Windows. onlykey-agent 1.1.18.
slug: onlykey-agent
last_updated: Dec, 11, 2026
keywords: OnlyKey, Agent
---

# onlykey-agent

OnlyKey Agent is a hardware-based SSH and GPG agent that allows offline cold storage of your SSH and OpenPGP keys. Instead of keeping keys on a computer, OnlyKey generates and securely stores your keys off of the computer and you can still easily use SSH and GPG.

## How to use OnlyKey Agent

SSH is a popular remote access tool that is often used by administrators and with OnlyKey Agent remote access can be passwordless. GPG (or GnuPG) is a versatile OpenPGP tool that is used for encryption and signing. The way OnlyKey Agent works is that the indicator light on OnlyKey will blink purple for a sign request (such as SSH authentication), and will blink turquoise for a decrypt request. To authorize a user must press a button (or enter the [challenge code](/user-input-modes#challenge-code)) on OnlyKey.

:::tip "💡 Pro Tip"
Prefer a how-to video? Watch one [here](https://vimeo.com/374479136)

::: embed https://vimeo.com/374479136

:::

You can do things like sign your emails, git commits, and software packages, manage your passwords (with pass and gopass, among others), authenticate web tunnels and file transfers, and more. Since many 3rd party applications already integrate with SSH and GPG you can use those as well.

Example shows import (-i) of an existing OpenPGP public key (eccpub.asc) to GnuPG for hardware protected Pass with OnlyKey:

![](/assets/pass.gif)

## What's new in onlykey-agent 1.1.17 and 1.1.18 {#whats-new}

onlykey-agent 1.1.18 (with lib-agent 1.0.10) is the current release. It needs Python 3.10 or newer.

**1.1.18:** on an OnlyKey DUO in challenge-code mode, the agent now shows a code made of the DUO's buttons 1-3. Earlier versions could show digits for the six-button OnlyKey. If GPG decryption or SSH fails on a DUO with firmware 3.1.0, also upgrade python-onlykey to 1.3.2 (`pip3 install --upgrade onlykey`).

**1.1.17** (with lib-agent 1.0.9) was the release for OnlyKey firmware 3.1.0:

- **Your existing keys do not change.** Derived SSH and GPG keys still use the original derivation by default.
- **Derivation v2 (opt-in):** `--skey derived-v2` / `--dkey derived-v2` gives a new set of keys from a stronger (HKDF) derivation. Needs firmware 3.1.0. See [Derivation v2](#derived-v2).
- **Windows:** the SSH agent works with the OpenSSH that comes with Windows, and GPG works with Gpg4win. See [Installation](#installation).
- **GnuPG 2.5:** decryption works with GnuPG 2.5 as well as 2.4.
- **The challenge code is shown** next to the "Confirm on OnlyKey" message, so you know what to enter in challenge-code mode.

To upgrade: `pip3 install --upgrade onlykey-agent`.

## Derivation v2 {#derived-v2}

onlykey-agent derives a key for each SSH or GPG identity from a key on the OnlyKey, so no setup is needed. Firmware 3.1.0 adds a second, HKDF-SHA256 based derivation, **derived-v2**. It gives **different keys** from the original derivation, so use it for new identities, or when you are ready to replace the public keys on your servers.

The original derivation stays the default, and GnuPG home directories you made earlier keep using it.

SSH, print the v2 public key for an identity and connect with it:

```
$ onlykey-agent user@host --skey derived-v2
$ onlykey-agent -c user@host --skey derived-v2
```

GPG, create an identity that signs and decrypts with v2 keys:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>" --skey derived-v2 --dkey derived-v2
```

`ECC32v2` is another name for `derived-v2`; `ECC32` (the default) is the original derivation.

## SSH Agent Quickstart Guide {#ssh-agent-quickstart-guide}

1) After installing [prerequisites](#installation), install OnlyKey agent on your client machine:

```
$ pip3 install onlykey-agent
```

2) Generate your First SSH Key on the OnlyKey

Plug in and unlock your OnlyKey and then run:

```
$ onlykey-agent identity@myhost
```

Where identity is your usual SSH user and myhost the host you want to connect to.

3) You now have the SSH public key for the user and the host you previously selected.

i.e.

`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJcNZQFm742/hIf6KvbaApQM1VzoW6L2BHANZ4KgiU0o <ssh://identity@myhost|ed25519>`

Cut and paste the whole string into your server ~/.ssh/authorized_keys file, you're now ready to use SSH with your newly generated key.

4) From now on you can log in to your server using OnlyKey using the following command:

```
$ onlykey-agent identity@myhost -c
```

Confirm on your OnlyKey to complete the login: tap any button (the default), or, if you set the SSH/GPG derived keys mode to Challenge code, enter the three-digit code onlykey-agent prints. To change the mode, see [User Input Modes](/user-input-modes) (the device must be in config mode).

### Common SSH Use Cases

#### Start a single SSH session

```
$ onlykey-agent identity@myhost
$ onlykey-agent identity@myhost > ~/.ssh/authorized_keys
$ onlykey-agent identity@myhost -c
```

#### Start multiple SSH sessions from a sub-shell
This feature allows using regular SSH-related commands within a subprocess running user's shell. SSH_AUTH_SOCK environment variable is defined for the subprocess (pointing to the SSH agent, running as a parent process). This way the user can use SSH-related commands (e.g. ssh, ssh-add, sshfs, git, hg), while authenticating via the hardware device.

```
$ onlykey-agent identity@myhost
$ onlykey-agent identity@myhost -s
$ ssh server@host
$ logout
```

#### Run a command with the agent's environment (subversion, rsync, git)
This method can also be used for git push, scp, or other mechanisms that are using SSH as their communication protocol, the -- separator is used to separate onlykey-agent's arguments from the SSH command arguments.

```
$ onlykey-agent identity@myhost -- COMMAND --WITH --ARGUMENTS
```

**Use the key for subversion commits**

```
$ onlykey-agent identity@myhost -- svn commit -m "commit message"
```

**Use the key for git clone/pull/fetch/push**
```
$ onlykey-agent identity@myhost -- rsync -a /path   someuser@somehost:/remote/path
```

**Use the key for rsyncing**
```
$ onlykey-agent identity@myhost -- rsync -a /path   someuser@somehost:/remote/path
```

**Copy a file to an SSH server running in Termux running on an android device**
```
$ onlykey-agent identity@myhost -- scp -P 8022 /path/somefile.txt 192.168.56.195:/sdcard/
```

#### Access remote Git/Mercurial repositories
Export your public key and register it in your repository web interface
(e.g. [GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)):
```
$ onlykey-agent git@github.com > ~/.ssh/github.pub
```
Add the following configuration to your `~/.ssh/config` file:

	Host github.com
		IdentityFile ~/.ssh/github.pub

Use the following Bash alias for convenient Git operations:

	$ alias ssh-shell='onlykey-agent ~/.ssh/github.pub -v --shell'

Now, you can use regular Git commands under the "SSH-enabled" sub-shell:

	$ ssh-shell
	$ git push origin master

The same works for Mercurial (e.g. on [BitBucket](https://confluence.atlassian.com/bitbucket/set-up-ssh-for-mercurial-728138122.html)):

	$ ssh-shell
	$ hg push

## GPG Agent Quickstart Guide {#gpg-agent-quickstart-guide}

1) After installing [prerequisites](#installation) and setting [Derived Key User Input Mode](/onlykey-agent#setting-derived-key-user-input-mode) install OnlyKey agent on your client machine:

```
$ pip3 install onlykey-agent
```

2) Plug in and unlock your OnlyKey and then run:

```
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>"
```

Where "Bob Smith <bob@protonmail.com>" is your email address that you want to use with your GPG identity.

3) Add export GNUPGHOME=~/.gnupg/onlykey to your .bashrc or other environment file.

This GNUPGHOME contains your hardware keyring and agent settings. This agent software assumes all keys are backed by hardware devices so you can't use standard GPG keys in GNUPGHOME (if you do mix keys you'll receive an error when you attempt to use them).

If you wish to switch back to your software keys unset GNUPGHOME.

4) Log out and back into your session to ensure your environment is updated everywhere.

### Inspect GPG keys
You can use GNU Privacy Assistant (GPA) in order to inspect the created keys and perform signature and decryption operations as usual:

```
$ sudo apt install gpa
$ gpa
```

[![GPA](https://cloud.githubusercontent.com/assets/9900/20224804/053d7474-a849-11e6-87f3-ab07dc536158.png)](https://www.gnupg.org/related_software/swlist.html#gpa)

### Sign Git commits and tags

Git can use GPG to sign and verify commits and tags (see [here](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)):

```
$ git config --local commit.gpgsign 1
$ git config --local gpg.program $(which gpg2)
$ git commit --gpg-sign                      # create GPG-signed commit
$ git log --show-signature -1                # verify commit signature
$ git tag v1.2.3 --sign                      # create GPG-signed tag
$ git tag v1.2.3 --verify                    # verify tag signature
```
#### Tips

Note that your git email has to correlate to your gpg key email. If you use a different email for git, you'll need to either generate a new gpg key for that email or set your git email using the command:

````
$ git config  user.email foo@example.com
````

If your git email is configured incorrectly, you will receive the error:

````
error: gpg failed to sign the data
fatal: failed to write commit object
````

when committing to git.

Also you might need to specify the KeyId used for signature:

- First retrieve the keyID with
````
gpg --list-keys "Bob Smith <bob@protonmail.com>"
````

- Then configure git
````
$ git config  user.signingkey <KeyID>
````

Finally when creating the commit, don't forget to touch the key to complete challenge/response.

### Manage passwords

Password managers such as [pass](https://www.passwordstore.org/) and [gopass](https://www.justwatch.com/gopass/) rely on GPG for encryption so you can use your device with them too.

##### With `pass`:

First install `pass` from [passwordstore.org] and initialize it to use your OnlyKey-based GPG identity:
```
$ pass init "Bob Smith <bob@protonmail.com>"
Password store initialized for Bob Smith <bob@protonmail.com>
```
Then, you can generate truly random passwords and save them encrypted using your public key (as separate `.gpg` files under `~/.password-store/`):
```
$ pass generate Dev/github 32
$ pass generate Social/hackernews 32
$ pass generate Social/twitter 32
$ pass generate VPS/linode 32
$ pass
Password Store
├── Dev
│   └── github
├── Social
│   ├── hackernews
│   └── twitter
└── VPS
    └── linode
```
In order to paste them into the browser, you'd need to decrypt the password using your hardware device:
```
$ pass --clip VPS/linode
Copied VPS/linode to clipboard. Will clear in 45 seconds.
```

You can also use the following [Qt-based UI](https://qtpass.org/) for `pass`:
```
$ sudo apt install qtpass
```

### Re-generate a GPG identity

You can re-run the init command to regenerate your GPG key.

```
$ rm -rf ~/.gnupg/onlykey
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>"
```

### Add OnlyKey-based subkey to an existing GnuPG Identity (not created with onlykey-gpg)
Rather than using onlykey-gpg init to create a new GPG key, a subkey may be added to an **existing** GPG key (not created with onlykey-gpg).

```
$ gpg2 -k foobar
pub   rsa2048/90C4064B 2017-10-10 [SC]
uid         [ultimate] foobar
sub   rsa2048/4DD05FF0 2017-10-10 [E]

$ onlykey-gpg init "foobar" --subkey
```

### Add new user IDs (UIDs) to your OnlyKey GnuPG Identity
After your main identity is created, you can add new user IDs using the regular GnuPG commands:

```
$ onlykey-gpg init "Foobar" -vv
$ export GNUPGHOME=${HOME}/.gnupg/onlykey
$ gpg2 -K
------------------------------------------
sec   nistp256/6275E7DA 2017-12-05 [SC]
uid         [ultimate] Foobar
ssb   nistp256/35F58F26 2017-12-05 [E]

$ gpg2 --edit Foobar
gpg> adduid
Real name: Xyzzy
Email address:
Comment:
You selected this USER-ID:
    "Xyzzy"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o

gpg> save

$ gpg2 -K
------------------------------------------
sec   nistp256/6275E7DA 2017-12-05 [SC]
uid         [ultimate] Xyzzy
uid         [ultimate] Foobar
ssb   nistp256/35F58F26 2017-12-05 [E]
```

## Stored Keys {#stored-keys}

By default OnlyKey will generate a random key that is used to derive an unlimited number of keys for SSH and GPG use. Since each derived key is different based on the identity@myhost provided, it is required to copy the unique public key for each host.

i.e.
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJcNZQFm742/hIf6KvbaApQM1VzoW6L2BHANZ4KgiU0o <ssh://identity@myhost|ed25519>
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIXzPsm6lkM6xSADnwh/S1IGLlU+dHE8M/xEp2qeol2w <ssh://identity@myhost2|ed25519>
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILb27+QTNo+9+xm1AzvlQHmjWt1XMwokM00xfZPJiUHP <ssh://identity@myhost3|ed25519>
```

OnlyKey also stores up to 16 elliptic curve private keys (ECC1 - ECC16) and 4 RSA private keys (RSA1 - RSA4) that may be used instead of the default derived keys. To use stored keys, first a key must be loaded onto OnlyKey. The easiest way to load a key is to use an existing OpenPGP key such as an X25519 Protonmail key, or an OpenSSH key.

Follow the guide [here](/importpgp) to load an existing OpenPGP key or the guide [here](/onlykey-agent#load-existing-openssh-private-key-stored-keys) to load an existing OpenSSH key.

By default, when set to "Slot: Auto Load" in the OnlyKey app, OpenPGP or OpenSSH keys are stored as follows:
- RSA Decryption key (GPG) in slot RSA1
- RSA Signing key (SSH/GPG) in slot RSA2
- ECC (NIST256P1 and X25519) Decryption key (GPG) in slot ECC1
- ECC (NIST256P1 and X25519) Signing key (GPG) slot ECC2 (for an ECC OpenSSH key, see the note under [Load Existing OpenSSH Private Key](#load-existing-openssh-private-key-stored-keys))

onlykey-agent can only sign with a key that is marked as a signature key, and decrypt with a key marked as a decryption key. OnlyKey App 6.0.0 marks keys only when **Slot** is **Auto Load**, using the slots above. If you choose another slot, the app loads the key without marking it, so use Auto Load for keys you want to use with onlykey-agent. (OnlyKey App 5.x had **Signature key** and **Decryption key** checkboxes for this; keys you marked with it stay marked.)

Keys loaded in other slots, for example ECC4 and ECC5 with an older app, are used with the -sk (signing key) and -dk (decryption key) flags like this:

```
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>" -sk ECC5 -dk ECC4 -i publickey.bob@protonmail.com.asc
```

### SSH Agent Quickstart Guide (Stored Keys)

1) After installing [prerequisites](#installation) and loading key install OnlyKey agent on your client machine:

```
$ pip3 install onlykey-agent
```

2) Generate your First SSH Key on the OnlyKey

Plug in and unlock your OnlyKey and then run:

```
$ onlykey-agent identity@myhost -sk ECC2
```

Where identity is your usual SSH user, myhost is the host you want to connect to, and -sk ECC2 is the signing key to use.

3) You now have the SSH public key for the user and the host you previously selected.

i.e.

`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJcNZQFm742/hIf6KvbaApQM1VzoW6L2BHANZ4KgiU0o <ssh://identity@myhost|ed25519>`

Cut and paste the whole string into your server ~/.ssh/authorized_keys file, you're now ready to use SSH with your newly generated key.

4) From now on you can log in to your server using OnlyKey using the following command:

```
$ onlykey-agent identity@myhost -c -sk ECC2
```

### GPG Agent Quickstart Guide (Stored Keys) {#gpg-agent-quickstart-guide-stored-keys}

1) After installing [prerequisites](#installation), [loading OpenPGP key](/importpgp#loading-keys), and setting [Stored Key User Input Mode](/onlykey-agent#setting-stored-key-user-input-mode), install OnlyKey agent on your client machine:

```
$ pip3 install onlykey-agent
```

2) Plug in and unlock your OnlyKey and then run:

```
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>" -sk ECC2 -dk ECC1 -i publickey.bob@protonmail.com.asc
```

Where "Bob Smith <bob@protonmail.com>" is your email address from your OpenPGP key, "publickey.bob@protonmail.com.asc" is your OpenPGP public key, -sk ECC2 is the signing key to use, and -dk ECC1 is the decryption key to use.

3) Add export GNUPGHOME=~/.gnupg/onlykey to your .bashrc or other environment file. i.e.

```
$ export GNUPGHOME=${HOME}/.gnupg/onlykey
```

This GNUPGHOME contains your hardware keyring and agent settings. This agent software assumes all keys are backed by hardware devices so you can't use standard GPG keys in GNUPGHOME (if you do mix keys you'll receive an error when you attempt to use them).

If you wish to switch back to your software keys unset GNUPGHOME.

4) Log out and back into your session to ensure your environment is updated everywhere.

## Post-quantum keys {#pqc}

onlykey-agent's SSH and GPG commands use classic keys: derived keys, and stored keys in RSA1-RSA4 and ECC1-ECC16. They do not use the composite post-quantum OpenPGP keys in PQC1-PQC4. To use those, use the [web app or onlykey-cli](/pqc#use-composite).

- **GPG:** GnuPG cannot read composite keys. They are OpenPGP v6 keys ([RFC 9980](https://www.rfc-editor.org/rfc/rfc9980)), and GnuPG 2.4 and 2.5 do not read v6 keys. GnuPG's own post-quantum encryption follows LibrePGP, a different format, and it has no post-quantum signatures. So onlykey-gpg cannot make a GnuPG identity from a composite key. If you point `--skey` or `--dkey` at a slot that holds one, onlykey-gpg stops with an error, because the OnlyKey does not give out a composite key's public key.
- **SSH:** OpenSSH has no post-quantum key type for logging in. The connection itself is already protected: OpenSSH 10.0 and newer use post-quantum key exchange (`mlkem768x25519-sha256`) by default, whichever key you log in with, including the keys on your OnlyKey. Only the login signature is classic.

### For developers: the composite PQC module {#pqc-module}

lib-agent 1.0.9 and later include `libagent.device.onlykey_pqc`, a Python module that performs complete RFC 9980 operations with a composite key on the OnlyKey. The OnlyKey does each half: the Ed25519 and ML-DSA-65 signatures, and the X25519 and ML-KEM-768 decapsulations. The module does the OpenPGP part on the computer. It joins the two signatures, and combines the two shared secrets with the RFC 9980 key combiner and an AES key unwrap to recover a message's session key. onlykey-agent itself does not call it.

| Function | Returns |
| --- | --- |
| `composite_sign(ok, slot, digest)` | The 3373-byte composite signature of `digest`, the hash of the OpenPGP signature you are building: Ed25519 (64 bytes), then ML-DSA-65 (3309 bytes) |
| `composite_decrypt(ok, slot, ecc_ct, mlkem_ct, ecc_pub, mlkem_pub, wrapped_key)` | The session key from an ML-KEM-768+X25519 PKESK packet. `ecc_ct`, `mlkem_ct` and `wrapped_key` are the packet's fields; `ecc_pub` and `mlkem_pub` are the X25519 and ML-KEM-768 public keys of your encryption subkey |

`ok` is an open `onlykey.client.OnlyKey`, and `slot` is 1-4 for PQC1-PQC4. Each call asks you to confirm on the OnlyKey twice, once for each half, as set by the **stored keys** [user input mode](/user-input-modes).

```python
from onlykey.client import OnlyKey
from libagent.device import onlykey_pqc

ok = OnlyKey()
signature = onlykey_pqc.composite_sign(ok, 1, digest)  # the key in PQC1
ok.close()
```

The module's source says it is untested against hardware. We tested it on the OnlyKey firmware 3.1.0 emulator with keys made by [make-pqc-key.js](/pqc#create-composite) and by rsop. rPGP (rsop 0.12) verified the signatures from `composite_sign`. `composite_decrypt` recovered the session keys of messages that rsop encrypted, with both v3 and v6 PKESK packets.

## Installation {#installation}

::: tabs
== tab Windows
Install [Python](https://www.python.org/downloads/windows/) 3.10 or newer, then:

```
> pip install onlykey-agent
```

- **SSH:** the agent serves SSH on a Windows named pipe, which the OpenSSH client included with Windows uses. `onlykey-agent -c user@host` connects with Windows' own `ssh.exe` (an ssh from Git Bash or MSYS cannot reach the agent).
- **GPG:** use [Gpg4win](https://www.gpg4win.org). `onlykey-gpg init` sets up the GnuPG home directory with a `run-agent.cmd` launcher, and the agent uses GnuPG's Windows socket.

You can also use OnlyKey Agent inside Windows Subsystem for Linux (WSL 2) by following the instructions [here](/wsl), or use [OpenSSH](/openssh) with OnlyKey as a FIDO security key.
== tab macOS
Install with pip (Python 3.10 or newer):

```
$ pip3 install onlykey-agent
```

Or with [Homebrew](https://brew.sh/):

```
$ brew install onlykey-agent
```

Check the version with `onlykey-agent --version`; firmware 3.1.0 features need 1.1.17 or later.
== tab Linux / BSD
Non-root users in Linux need a udev rule — see [Linux UDEV Rule](/linux).

#### Ubuntu / Debian

:::note
Since Debian 12 "bookworm" and Ubuntu 23.04, the system Python is marked externally-managed ([PEP 668](https://peps.python.org/pep-0668/)), so installing into the system Python with `pip3 install onlykey-agent` is blocked. Install with **pipx** (recommended) or inside a **virtual environment** instead. Other distributions that enforce PEP 668 should follow the same approach.
:::

**Option A — pipx (recommended)**
```
$ sudo apt update && sudo apt upgrade
$ sudo apt install pipx python3-tk libusb-1.0-0-dev libudev-dev
$ pipx install --system-site-packages onlykey-agent
$ pipx ensurepath
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && udevadm trigger
```

**Option B — virtual environment (venv)**
```
$ sudo apt update && sudo apt upgrade
$ sudo apt install python3-pip python3-venv python3-tk libusb-1.0-0-dev libudev-dev
$ python3 -m venv ~/onlykey-venv
$ ~/onlykey-venv/bin/pip3 install onlykey-agent
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && udevadm trigger
```
With venv, run the agent as `~/onlykey-venv/bin/onlykey-agent` (or `source ~/onlykey-venv/bin/activate` first, then use `onlykey-agent` directly).

#### RedHat
```
$ yum update
$ yum install python3-pip python3-devel python3-tk libusb-devel libudev-devel \
              gcc redhat-rpm-config
$ pip3 install onlykey-agent
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && udevadm trigger
```

#### Fedora
```
$ dnf install python3-pip python3-devel python3-tkinter libusb-devel libudev-devel \
              gcc redhat-rpm-config
$ pip3 install onlykey-agent
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && udevadm trigger
```

#### OpenSUSE
```
$ zypper install python3-pip python3-devel python3-tk libusb-1_0-devel libudev-devel
$ pip3 install onlykey-agent
$ wget https://raw.githubusercontent.com/trustcrypto/trustcrypto.github.io/pages/49-onlykey.rules
$ sudo cp 49-onlykey.rules /etc/udev/rules.d/
$ sudo udevadm control --reload-rules && udevadm trigger
```
:::

## GPG Agent FAQ

### How do I generate a keys for a second identity?

You can only have one identity located in default location  ~/.gnupg/onlykey. However, you can specify additional locations when creating identities i.e.
```
$ onlykey-gpg init "test test <test@test2.com>" -v --homedir /Users/t/.gnupg/onlykey/test2
```

### How do I add new user ID to existing identity?
After your main identity is created, you can add new user IDs using the regular GnuPG commands:
```
$ onlykey-gpg init "Foobar" -vv
$ export GNUPGHOME=${HOME}/.gnupg/onlykey
$ gpg2 -K
------------------------------------------
sec   nistp256/6275E7DA 2017-12-05 [SC]
uid         [ultimate] Foobar
ssb   nistp256/35F58F26 2017-12-05 [E]

$ gpg2 --edit Foobar
gpg> adduid
Real name: Xyzzy
Email address:
Comment:
You selected this USER-ID:
    "Xyzzy"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o

gpg> save

$ gpg2 -K
------------------------------------------
sec   nistp256/6275E7DA 2017-12-05 [SC]
uid         [ultimate] Xyzzy
uid         [ultimate] Foobar
ssb   nistp256/35F58F26 2017-12-05 [E]
```

### How do I set key expiration?
Using the regular GnuPG commands, set an expiration date:

```
$ gpg --list-keys
pub   ed25519 2016-10-29 [SC] [expires: 2023-01-26]
      91EBE9BC618785293A2DE567417B8043D29B1315
uid           [ultimate] test test <test@test.com>
sub   cv25519 2016-10-29 [E]
$ gpg --edit-key 91EBE9BC618785293A2DE567417B8043D29B1315
gpg> key 0
gpg> expire
Changing expiration time for the primary key.
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 2y
Key expires at Thu Jan 26 13:52:51 2023 EST
Is this correct? (y/N) y
gpg> quit
Save changes? (y/N) y
```

### How do I export my derived private key?
Since your private key only exists temporarily on the OnlyKey while it's being used, you can't export it. You can however back up your OnlyKey and restore to another OnlyKey which would then be able to derive the same private key, given the same init command is used i.e.
```
onlykey-gpg init "Bob Smith <bob@protonmail.com>"
```
If you need to use keys that you can export you can use the [stored keys](/onlykey-agent#gpg-agent-quickstart-guide-stored-keys) and back up your PGP/GPG key prior to loading it onto OnlyKey.

### How do I create a different derived private key using same identity?
By default your identity is created with time (-t) set to 0 (1970-01-01) which makes it easy to recreate this key without the need for anything except OnlyKey and remember the identity.
```
$ onlykey-gpg init "test test <test@test.com>"
...
sec   ed25519 1970-01-01 [SC]
      B258DFB2449E70E186DAF436C5E39756DB40B5AE
uid           [ultimate] test test <test@test.com>
ssb   cv25519 1970-01-01 [E]
```

There is also the option to specify a time, which will use the same identity create a different key i.e.
```
$ onlykey-gpg init "test test <test@test.com>" -t 1477727920
...
sec   ed25519 2016-10-29 [SC]
      91EBE9BC618785293A2DE567417B8043D29B1315
uid           [ultimate] test test <test@test.com>
ssb   cv25519 2016-10-29 [E]
```
Here to recreate the identity the time (-t 1477727920) must be remembered.

### How do I sign and decrypt email?
Follow instructions [here](https://github.com/romanz/trezor-agent/blob/master/doc/enigmail.md)

### How do I start the agent as a systemd unit?

#### 1. Create these files in `~/.config/systemd/user`

##### `onlykey-gpg-agent.service`

````
[Unit]
Description=onlykey-gpg-agent
Requires=onlykey-gpg-agent.socket

[Service]
Type=simple
Environment="GNUPGHOME=%h/.gnupg/onlykey"
Environment="PATH=/bin:/usr/bin:/usr/local/bin:%h/.local/bin"
ExecStart=/usr/bin/onlykey-gpg-agent -vv
````

If you've installed `onlykey-agent` locally you may have to change the path in `ExecStart=`.

##### `onlykey-gpg-agent.socket`

````
[Unit]
Description=onlykey-gpg-agent socket

[Socket]
ListenStream=%t/gnupg/S.gpg-agent
FileDescriptorName=std
SocketMode=0600
DirectoryMode=0700

[Install]
WantedBy=sockets.target
````

#### 2. Stop onlykey-gpg-agent if it's already running

```
killall onlykey-gpg-agent
```

#### 3. Run

```
systemctl --user start onlykey-gpg-agent.service onlykey-gpg-agent.socket
systemctl --user enable onlykey-gpg-agent.socket
```

## Advanced Options

### Supported Key Types

#### X25519

By default OnlyKey agent uses X25519 keys but also supports NIST256P1 and RSA keys.

#### NIST256P1

1) Generate NIST256P1 SSH public key using onlykey-agent

Derived key:
```
$ onlykey-agent user@host -e nist256p1
```
Stored key:
```
$ onlykey-agent user@host -e nist256p1 -sk ECC2
```

2) SSH login in using nist256p1

Derived key:
```
$ onlykey-agent -c user@host -e nist256p1
```
Stored key:
```
$ onlykey-agent -c user@host -sk ECC2 -e nist256p1
```

4) GPG init using nist256p1

Derived key:
```
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>" -e nist256p1
```
Stored key:
```
$ onlykey-gpg init "Bob Smith <bob@protonmail.com>" -sk ECC2 -dk ECC1 -i publickey.bob@protonmail.com.asc -e nist256p1
```

#### RSA

1) Generate RSA SSH public key using onlykey-agent

Stored key:
```
$ onlykey-agent user@host -e rsa -sk RSA2
```

2) SSH login in using RSA

Stored key:
```
$ onlykey-agent -c user@host -e rsa -sk RSA2
```

### Load Existing OpenSSH Private Key (Stored Keys) {#load-existing-openssh-private-key-stored-keys}

For the SSH Agent you can [load existing OpenPGP](/importpgp) keys or existing OpenSSH keys in the keys tab of the OnlyKey app. To load OpenSSH key:

- Copy the PEM format OpenSSH private key contents (i.e. from ~/.ssh/id_rsa or ~/.ssh/id_ecdsa or ~/.ssh/id_ed25519)
- Paste contents into 'Key:' field
- Enter Passphrase if one is required
- Put OnlyKey into config mode and select 'Save to OnlyKey'

With **Slot** set to **Auto Load**, this loads your RSA OpenSSH key into RSA2, marked as a signature key. Keep **Auto Load**: OnlyKey App 6.0.0 does not mark a key loaded into another slot as a signature key, and onlykey-agent cannot sign with an unmarked key.

:::note
OnlyKey App 6.0.0 loads an ECC OpenSSH key (Ed25519 or ECDSA) into ECC1 without marking it as a signature key, so onlykey-agent cannot use it from there. Until an app update fixes this, use an RSA OpenSSH key, an OpenPGP key (Auto Load puts its signing key in ECC2), or onlykey-agent's [derived keys](#ssh-agent-quickstart-guide).
:::

Then to export your public key from OnlyKey:

```
onlykey-agent user@host -sk ECC2
```

or

```
onlykey-agent user@host -e rsa -sk RSA2
```

### Setting Derived Key User Input Mode {#setting-derived-key-user-input-mode}

Derived SSH and GPG keys follow the **SSH/GPG derived keys** [user input mode](/user-input-modes): Button Press or Challenge Code. Set it in the OnlyKey App under **Preferences › User Input Modes**, or with `onlykey-cli derivedkeymode` (config mode required).

onlykey-agent prints the challenge code with its "Confirm on OnlyKey" message. For SSH the message appears in your terminal. GnuPG starts the agent in the background, so with GPG the message goes to the agent's log; Button Press is the easier choice for keys you use with GPG.

### Setting Stored Key User Input Mode {#setting-stored-key-user-input-mode}

Stored keys (RSA1-RSA4 and ECC1-ECC16) follow the **Stored keys** [user input mode](/user-input-modes). Set it in the OnlyKey App under **Preferences › User Input Modes**, or with `onlykey-cli storedkeymode` (config mode required). The challenge code is shown the same way as for derived keys.
