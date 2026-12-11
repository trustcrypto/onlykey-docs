---
title: OpenSSH
description: The OnlyKey can be used with OpenSSH to provide multifactor authentication for SSH keys
slug: openssh
last_updated: Dec, 11, 2026
keywords: OnlyKey, SSH, OpenSSH
---

# OpenSSH use with OnlyKey

This document describes how to use the OnlyKey as a second factor authentication device with traditional SSH Keys.

This uses the FIDO2 security key support built into OpenSSH (`ecdsa-sk` and `ed25519-sk` keys). The private key file on your computer is useless without the OnlyKey. To keep the whole SSH key on the OnlyKey instead, or to use RSA and OpenPGP keys, see [onlykey-agent](/onlykey-agent).

## Quickstart Guide

1. You must have OpenSSH 8.2 or higher and the necessary [prerequisites](#prerequisites) installed. The remote server must also run OpenSSH 8.2 or higher.

2. You may now generate your SSH keys using `ssh-keygen`.  Provide any desired optional arguments and you will be prompted to press your OnlyKey and provide an optional passphrase. To also require the OnlyKey PIN each time the key is used, add `-O verify-required`.

```
$ ssh-keygen -t ecdsa-sk
You may need to touch your authenticator to authorize key generation.
Enter file in which to save the key (/home/user/.ssh/id_ecdsa_sk):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user/.ssh/id_ecdsa_sk
Your public key has been saved in /home/user/.ssh/id_ecdsa_sk.pub
The key fingerprint is:
SHA256:ECFmaoLZENpq0rLem8HC1F6vTwH1pjsnR6X8l/r54rQ user@host
The key's randomart image is:
+-[ECDSA-SK 256]--+
|o.  + oo         |
|o= + ....        |
|= =. ... o .     |
| =.   ..+ o      |
|+o.. . oS+       |
|=oo . . + .   .  |
|.o +   * o . +   |
|. o o o o = +.o  |
| . +....   .oEo. |
+----[SHA256]-----+
```

3. Then copy the new public key to your remote hosts.

```
$ ssh-copy-id -i ~/.ssh/id_ecdsa_sk user@remotehost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "id_ecdsa_sk.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'user@remotehost'"
and check to make sure that only the key(s) you wanted were added.
```

4. And then log in your remote host.  You will be prompted to enter your passphrase (if entered during key generation) and asked to press your OnlyKey.

```
$ ssh -i ~/.ssh/id_ecdsa_sk user@remotehost
Enter passphrase for key 'id_ecdsa_sk':
Confirm user presence for key ECDSA-SK SHA256:ECFmaoLZENpq0rLem8HC1F6vTwH1pjsnR6X8l/r54rQ
```

5. Success!

## FIDO2 Resident Keys

1. OnlyKey firmware v2.1.1 or higher is required to use this feature. A resident (discoverable) key is stored on the OnlyKey, so you can use it on another computer without copying the key file.

Use the following command to generate a key and store it on the device:

```
$ ssh-keygen -t ed25519-sk -O resident -f ~/.ssh/id_mykey_sk
```

2. Then copy the new public key to your remote hosts.

3. To view resident keys stored on device use [onlykey-cli](/command-line#list-and-remove-fido2-resident-key)

```
$ onlykey-cli credential ls
PIN: 
Relying Party       Username            Credential ID
-----------------------------------------------------
ssh:                openssh             F6pS8iFTMI9ezUZRMD39pMgC3CMpEwVCq9Y6O8YEc3lNGuMGEOihYhFZYP4ewiPmUpyfS26AIA3LXlwyHIrx4rG/fR67AA==
```

4. To use a resident key on another computer, load it from the OnlyKey into `ssh-agent`, or save a key handle file with `ssh-keygen -K`:

```
$ ssh-add -K
$ ssh-keygen -K
```

## Prerequisites {#prerequisites}

### Windows
Follow the install guide [here](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse) and install "OpenSSH Client"

### Mac
The OpenSSH that comes with macOS does not support security keys, so install it with [Homebrew](https://brew.sh/):
```
$ brew install openssh
```

### Ubuntu (20.10 or later) & Debian (11 bullseye or later)
```
$ apt install openssh-client
```

### Arch Linux
```
$ pacman -S openssh libfido2
```

### Void Linux
```
$ xbps-install -S openssh openssh-sk-helper
```







