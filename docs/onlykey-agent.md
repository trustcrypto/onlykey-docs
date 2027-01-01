---
title: OnlyKey SSH/GPG agent
description: Use OnlyKey as a hardware SSH and GnuPG agent on Linux, macOS and Windows - SSH logins, Git signing, GPG signing and decryption, pass. onlykey-agent 1.1.19.
slug: onlykey-agent
last_updated: Dec, 12, 2026
keywords: OnlyKey, onlykey-agent, onlykey-gpg, SSH, GPG, GnuPG, Git signing, pass, derived keys
---

# onlykey-agent

onlykey-agent turns your OnlyKey into a hardware SSH agent and GnuPG agent. Your SSH and OpenPGP private keys stay on the OnlyKey: the computer sends each signing or decryption request to the OnlyKey, and you approve it on the device.

- **SSH:** log in to servers, push to GitHub and GitLab, run `scp`, `rsync`, `sshfs` and `mosh`, and sign files and Git commits with SSH signatures.
- **GPG:** sign Git commits, tags and releases, sign and decrypt email and files, and keep passwords in [pass](https://www.passwordstore.org/) and gopass.
- **No key setup:** by default every SSH and GPG identity gets its own key, derived on the OnlyKey from the identity's name. Or use [your own keys](#stored-keys), loaded onto the OnlyKey.

When onlykey-agent needs the OnlyKey, its light blinks: purple for a signature (such as an SSH login) and turquoise for a decryption. Tap a button to approve, or enter the [challenge code](#user-input-modes) if you use challenge-code mode.

:::tip "💡 Pro Tip"
Prefer a video? Watch the [onlykey-agent how-to](https://vimeo.com/374479136).

::: embed https://vimeo.com/374479136

:::

onlykey-agent is built on [lib-agent](https://github.com/trustcrypto/lib-agent), the OnlyKey fork of the [trezor-agent](https://github.com/romanz/trezor-agent) project, and is installed as three commands:

| Command | What it does |
| --- | --- |
| `onlykey-agent` | SSH: prints public keys, runs `ssh` and other commands with the OnlyKey as their agent, or runs as a background agent |
| `onlykey-gpg` | GPG: `onlykey-gpg init` creates a GnuPG identity backed by the OnlyKey |
| `onlykey-gpg-agent` | The GnuPG agent. GnuPG starts it for you; you do not run it yourself |

For file encryption with [age](https://age-encryption.org), use [age-plugin-onlykey](/age), which comes with python-onlykey. For SSH with FIDO2 `ed25519-sk` keys instead of an agent, see [OpenSSH](/openssh).

## What's new {#whats-new}

onlykey-agent **1.1.19** (with lib-agent 1.0.11 and python-onlykey 1.3.4) is the current release. It needs Python 3.10 or newer.

- **Challenge code with GnuPG (1.1.19):** when GnuPG starts the agent in the background, the "Confirm on OnlyKey" message with the code is shown in the terminal GnuPG is running in, or in a pinentry window when there is no terminal.
- **OnlyKey DUO challenge codes (1.1.18):** in challenge-code mode the agent shows a code made of the DUO's buttons 1-3. Earlier versions could show buttons the DUO does not have.
- **Derivation v2 (1.1.17, opt-in):** `--skey derived-v2` and `--dkey derived-v2` give a new set of keys from a stronger, HKDF-SHA256 derivation. Needs firmware 3.1.0. [Your existing keys do not change](#derived-v2).
- **Windows (1.1.17):** the SSH agent works with the OpenSSH that comes with Windows, and GPG works with Gpg4win. No WSL needed.
- **GnuPG 2.5 (1.1.17):** decryption works with GnuPG 2.5 as well as 2.4.
- **Challenge code on screen (1.1.17):** the code to enter is printed next to "Confirm on OnlyKey".
- **Newly documented, SSH signatures:** sign files and Git commits with `ssh-keygen -Y sign`. See [Sign Git commits with SSH](#ssh-git-signing).

To upgrade, run `pip3 install --upgrade onlykey-agent` (or `pipx upgrade onlykey-agent`, or `brew upgrade onlykey-agent`). If GPG decryption or SSH fails on a DUO with firmware 3.1.0, also upgrade python-onlykey to 1.3.2.

## Install {#installation}

You need Python 3.10 or newer, an OnlyKey or OnlyKey DUO, and on Linux the [OnlyKey udev rule](/linux). Firmware 3.1.0 or later is needed only for [derivation v2](#derived-v2).

::: tabs
== tab Windows
Install [Python](https://www.python.org/downloads/windows/) 3.10 or newer, then:

```
> pip install onlykey-agent
```

- **SSH:** the agent serves SSH on a Windows named pipe, which the OpenSSH client included with Windows uses. `onlykey-agent -c user@host` connects with Windows' own `ssh.exe`. An `ssh` from Git Bash or MSYS cannot reach the agent.
- **GPG:** install [Gpg4win](https://www.gpg4win.org) (`winget install -e --id GnuPG.Gpg4win`). `onlykey-gpg init` sets up the GnuPG home directory with a `run-agent.cmd` launcher, and the agent uses GnuPG's Windows socket.

You can also use onlykey-agent inside [Windows Subsystem for Linux](/wsl).
== tab macOS
With [Homebrew](https://brew.sh/):

```
$ brew install onlykey-agent
```

Or with pip (Python 3.10 or newer):

```
$ pip3 install onlykey-agent
```

For GPG, install GnuPG too (`brew install gnupg`).
== tab Linux / BSD
Install the [OnlyKey udev rule](/linux) first, so you can use the OnlyKey without root.

#### Ubuntu / Debian

Since Debian 12 and Ubuntu 23.04 the system Python is marked externally-managed ([PEP 668](https://peps.python.org/pep-0668/)), so `pip3 install` into the system Python is blocked. Use **pipx** (recommended) or a virtual environment.

**pipx (recommended)**
```
$ sudo apt update
$ sudo apt install pipx python3-tk libusb-1.0-0-dev libudev-dev
$ pipx install --system-site-packages onlykey-agent
$ pipx ensurepath
```

**Virtual environment**
```
$ sudo apt install python3-pip python3-venv python3-tk libusb-1.0-0-dev libudev-dev
$ python3 -m venv ~/onlykey-venv
$ ~/onlykey-venv/bin/pip3 install onlykey-agent
```
Then run `~/onlykey-venv/bin/onlykey-agent`, or `source ~/onlykey-venv/bin/activate` first and use `onlykey-agent`.

#### Fedora / RedHat
```
$ sudo dnf install python3-pip python3-devel python3-tkinter libusb1-devel systemd-devel gcc redhat-rpm-config
$ pip3 install --user onlykey-agent
```

#### OpenSUSE
```
$ sudo zypper install python3-pip python3-devel python3-tk libusb-1_0-devel libudev-devel
$ pip3 install --user onlykey-agent
```
:::

Check the install with:

```
$ onlykey-agent --version
```

## SSH {#ssh}

### SSH quickstart {#ssh-agent-quickstart-guide}

**1. Get the public key.** Plug in and unlock your OnlyKey, then run onlykey-agent with the user and host you log in to:

```
$ onlykey-agent user@myserver.com
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJcNZQFm742/hIf6KvbaApQM1VzoW6L2BHANZ4KgiU0o <ssh://user@myserver.com|ed25519>
```

**2. Add it to the server.** Append that whole line to `~/.ssh/authorized_keys` on the server, or save it to a file and copy it there:

```
$ onlykey-agent user@myserver.com > myserver.pub
```

**3. Log in.**

```
$ onlykey-agent user@myserver.com -c
```

Approve the login on the OnlyKey: tap any button, or enter the three-button code onlykey-agent prints if you use [challenge-code mode](#user-input-modes).

Each identity gets its own key, so `user@myserver.com` and `user@otherserver.com` have different public keys. Add each one to its server. The identity can include a port, as in `user@myserver.com:2222`; `-c` then connects to that port.

### Everyday SSH {#ssh-use}

**Connect to a server.** `-c` runs `ssh` with the OnlyKey key for that identity. Anything after the identity goes to `ssh`:

```
$ onlykey-agent user@myserver.com -c
$ onlykey-agent user@myserver.com -c -- -L 8080:localhost:80
```

**Connect with Mosh.** `--mosh` runs [mosh](https://mosh.org) instead of `ssh`:

```
$ onlykey-agent user@myserver.com --mosh
```

**Run one command with the agent.** Put the command after `--`. Anything that uses SSH works: `scp`, `rsync`, `git`, `svn`, `sftp`, `sshfs`:

```
$ onlykey-agent user@myserver.com -- scp backup.tar.gz user@myserver.com:/srv/
$ onlykey-agent user@myserver.com -- rsync -a ~/site/ user@myserver.com:/var/www/
$ onlykey-agent git@github.com -- git push
```

The agent runs while the command runs and stops when it ends.

**Open a shell with the agent.** `-s` starts your shell with `SSH_AUTH_SOCK` pointing to the agent, so plain `ssh`, `git`, `scp` and `ssh-add -L` use the OnlyKey until you leave the shell:

```
$ onlykey-agent user@myserver.com -s
$ ssh user@myserver.com
$ exit
```

### GitHub, GitLab and other Git hosts {#ssh-git}

**1.** Save the public key for the Git host and add it to your account ([GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account), [GitLab](https://docs.gitlab.com/user/ssh/#add-an-ssh-key-to-your-gitlab-account)):

```
$ onlykey-agent git@github.com > ~/.ssh/onlykey-github.pub
```

**2.** Tell SSH to offer that key to the host. Add to `~/.ssh/config`:

```
Host github.com
    IdentityFile ~/.ssh/onlykey-github.pub
    IdentitiesOnly yes
```

**3.** Use Git as usual under the agent, for one command or a whole shell:

```
$ onlykey-agent ~/.ssh/onlykey-github.pub -- git push
$ onlykey-agent ~/.ssh/onlykey-github.pub -s
$ git pull && git push
```

Giving the saved `.pub` file instead of an identity lets onlykey-agent start without reading the key from the OnlyKey first. The same works with Mercurial (`hg push`).

### Several identities at once {#ssh-multiple-identities}

On Linux and macOS, onlykey-agent can serve several keys at the same time. Save the public keys you need into one file, one per line, and give the file's full path instead of an identity:

```
$ onlykey-agent git@github.com > ~/.ssh/onlykey.pub
$ onlykey-agent user@myserver.com >> ~/.ssh/onlykey.pub
$ onlykey-agent user@backup.example.com:2222 >> ~/.ssh/onlykey.pub
$ onlykey-agent ~/.ssh/onlykey.pub -s
```

`ssh-add -L` in that shell lists all three keys, and `ssh` uses whichever one the server accepts. The path must start with `/` (`~` is expanded by your shell). The `-c` and `--mosh` options need a single identity.

### Run onlykey-agent in the background {#ssh-background}

To keep the agent running for all your terminals, give it a fixed socket path with `--sock-path` and run it with `--foreground`:

```
$ onlykey-agent --foreground --sock-path "$XDG_RUNTIME_DIR/onlykey-agent.sock" ~/.ssh/onlykey.pub &
$ export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/onlykey-agent.sock"
$ ssh user@myserver.com
```

On macOS, use a path such as `~/.ssh/onlykey-agent.sock` instead of `$XDG_RUNTIME_DIR`.

Or let onlykey-agent put itself in the background with `-d`. It prints the `SSH_AUTH_SOCK` setting for your shell to run:

```
$ eval "$(onlykey-agent -d ~/.ssh/onlykey.pub)"
$ ssh user@myserver.com
```

The OnlyKey does not have to stay plugged in: the agent connects to it only when a request arrives, so plug it in and unlock it when you need to log in.

#### As a systemd user service (Linux) {#ssh-systemd}

Create `~/.config/systemd/user/onlykey-ssh-agent.service`:

```
[Unit]
Description=onlykey-agent SSH agent

[Service]
Type=simple
Restart=on-failure
ExecStart=%h/.local/bin/onlykey-agent --foreground --sock-path %t/onlykey-agent.sock %h/.ssh/onlykey.pub

[Install]
WantedBy=default.target
```

Change the `ExecStart=` path if `onlykey-agent` is installed elsewhere (`which onlykey-agent`), and restart the service when you change `onlykey.pub`. Then start it, and point SSH at it in `~/.bashrc` or your shell's startup file:

```
$ systemctl --user daemon-reload
$ systemctl --user enable --now onlykey-ssh-agent.service
$ echo 'export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/onlykey-agent.sock"' >> ~/.bashrc
```

### Sign Git commits and files with SSH {#ssh-git-signing}

Git and `ssh-keygen` can sign with SSH keys, so you can sign commits with your OnlyKey without setting up GPG. This works with Ed25519 and NIST P-256 keys.

**1.** Save the public key you will sign with (it can be the same one you use for GitHub). On GitHub, also add it as a **Signing key**:

```
$ onlykey-agent git@github.com > ~/.ssh/onlykey-github.pub
```

**2.** Set up Git:

```
$ git config --global gpg.format ssh
$ git config --global user.signingkey ~/.ssh/onlykey-github.pub
$ git config --global commit.gpgsign true
```

**3.** Commit under the agent, and approve each signature on the OnlyKey:

```
$ onlykey-agent ~/.ssh/onlykey-github.pub -- git commit -m "Signed with OnlyKey"
```

To verify signatures locally, list the allowed keys in a file and point Git at it:

```
$ echo "you@example.com $(cut -d' ' -f1,2 ~/.ssh/onlykey-github.pub)" >> ~/.ssh/allowed_signers
$ git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
$ git log --show-signature -1
```

Sign and verify any file the same way:

```
$ onlykey-agent ~/.ssh/onlykey-github.pub -- ssh-keygen -Y sign -f ~/.ssh/onlykey-github.pub -n file release.tar.gz
$ ssh-keygen -Y verify -f ~/.ssh/allowed_signers -I you@example.com -n file -s release.tar.gz.sig < release.tar.gz
```

### Default options file {#ssh-config-file}

Options you use every time can go in `~/.ssh/agent.config`, one per line, using the long option names. For example, to use [derivation v2](#derived-v2) and NIST P-256 keys by default:

```
skey = derived-v2
ecdsa-curve-name = nist256p1
```

Options on the command line override the file.

## GPG {#gpg}

### GPG quickstart {#gpg-agent-quickstart-guide}

You need GnuPG 2.2 or later: `gnupg` on Linux and macOS, [Gpg4win](https://www.gpg4win.org) on Windows.

**1.** Plug in and unlock your OnlyKey, then create an identity with your name and email address:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>"
```

Approve the requests on the OnlyKey. onlykey-gpg creates a GnuPG home directory, `~/.gnupg/onlykey`, with an Ed25519 signing key and a Curve25519 encryption subkey, both derived on the OnlyKey from your user ID.

**2.** Use that home directory. Add this line to `~/.bashrc` or your shell's startup file, then open a new terminal or log in again:

```
export GNUPGHOME=~/.gnupg/onlykey
```

**3.** Use GnuPG as usual. GnuPG starts `onlykey-gpg-agent` by itself, and the OnlyKey blinks when a signature or decryption needs your approval:

```
$ gpg --list-keys
$ echo "hello" | gpg --clearsign
$ gpg --encrypt -r bob@example.com file.txt
$ gpg --decrypt file.txt.gpg
```

To export your public key for others: `gpg --armor --export bob@example.com > bob.asc`.

`~/.gnupg/onlykey` holds only OnlyKey-backed keys; you cannot keep ordinary GnuPG private keys in it. To go back to your regular keyring, `unset GNUPGHOME`.

:::note
**Rebuilding the same key later.** A derived GPG key depends on the OnlyKey, the user ID, and the key creation time. onlykey-gpg uses time 0 (1970-01-01) by default, so `onlykey-gpg init` with the same user ID gives the same key again, even on another computer or on an OnlyKey restored from backup. If you pass `-t` with another time, keep it: you need it to rebuild the key.
:::

If you change settings or the agent stops responding, stop it with `pkill -f onlykey-gpg-agent`; GnuPG starts it again the next time it needs it. (`gpgconf --kill gpg-agent` does not stop onlykey-gpg-agent.)

### Sign Git commits and tags with GPG {#gpg-git}

```
$ git config --global gpg.program gpg
$ git config --global user.signingkey bob@example.com
$ git config --global commit.gpgsign true
$ git commit -m "Signed with OnlyKey"
$ git tag -s v1.2.3 -m "Release 1.2.3"
$ git log --show-signature -1
```

Your Git email (`git config user.email`) should match the email in your GPG identity. If Git reports `gpg failed to sign the data`, check that `GNUPGHOME` is set where Git runs, and that the OnlyKey is plugged in and unlocked. Add your public key to [GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account) or GitLab to show commits as verified.

### Passwords with pass and gopass {#gpg-pass}

[pass](https://www.passwordstore.org/) and [gopass](https://www.gopass.pw/) encrypt each password with GPG, so the OnlyKey must approve every decryption:

```
$ pass init "Bob Smith <bob@example.com>"
$ pass generate Social/mastodon 32
$ pass --clip Social/mastodon
Copied Social/mastodon to clipboard. Will clear in 45 seconds.
```

[QtPass](https://qtpass.org/) gives pass a desktop window.

This example imports an existing OpenPGP public key (`-i`) and uses it with pass:

![](/assets/pass.gif)

### Email {#gpg-email}

Email clients that use GnuPG, such as Thunderbird with an external GnuPG key (`mail.openpgp.allow_external_gnupg`), Mutt, and Evolution, can sign and decrypt with your OnlyKey identity. Start the client with `GNUPGHOME` set to `~/.gnupg/onlykey`.

### Manage your GPG identity {#gpg-manage}

**Add a user ID (another email address):**

```
$ gpg --edit-key bob@example.com
gpg> adduid
gpg> save
```

**Set an expiration date:**

```
$ gpg --edit-key bob@example.com
gpg> expire
gpg> save
```

**Add an OnlyKey subkey to an existing GnuPG key.** To keep your existing key (made without onlykey-gpg) and add an OnlyKey-backed subkey to it, use `--subkey` with the key's user ID:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>" --subkey
```

**A second identity.** Each GnuPG home directory holds one OnlyKey identity. Use `--homedir` for another, and set `GNUPGHOME` to the one you want:

```
$ onlykey-gpg init "Bob Smith <bob@work.example>" --homedir ~/.gnupg/onlykey-work
```

**Start over.** Remove the directory and run init again. With the same user ID and time you get the same key:

```
$ rm -rf ~/.gnupg/onlykey
$ onlykey-gpg init "Bob Smith <bob@example.com>"
```

**Back up.** You cannot export a derived private key: it exists only inside the OnlyKey while it is used. Back up your OnlyKey instead; an OnlyKey restored from that backup derives the same keys. To have a key you can export, use a [stored key](#stored-keys) and back it up before loading it.

### Run the GPG agent with systemd (optional) {#gpg-systemd}

GnuPG starts `onlykey-gpg-agent` when it needs it, so most people do not need this. To manage the agent as a systemd user service instead, create `~/.config/systemd/user/onlykey-gpg-agent.service`:

```
[Unit]
Description=onlykey-gpg-agent

[Service]
Type=simple
Environment="GNUPGHOME=%h/.gnupg/onlykey"
Environment="PATH=/bin:/usr/bin:/usr/local/bin:%h/.local/bin"
ExecStart=%h/.local/bin/onlykey-gpg-agent -vv

[Install]
WantedBy=default.target
```

Then run `pkill -f onlykey-gpg-agent` and `systemctl --user enable --now onlykey-gpg-agent.service`. Change the `ExecStart=` path if `onlykey-gpg-agent` is installed elsewhere.

## Keys {#keys}

### Derived keys {#derived-keys}

By default onlykey-agent does not store a key per server or per GPG identity. The OnlyKey derives a key from a secret it keeps and the identity's name (`user@host` for SSH, the user ID for GPG). The same OnlyKey and the same name always give the same key, so there is nothing to back up beyond your OnlyKey backup, and you can have as many identities as you like.

### Derivation v2 {#derived-v2}

Firmware 3.1.0 adds a second derivation, **derived-v2**, based on HKDF-SHA256. It gives **different keys** from the original derivation, so use it for new identities, or when you are ready to replace your public keys on servers and Git hosts. The original derivation stays the default, and GnuPG home directories you made earlier keep using it.

SSH, print the v2 public key for an identity and connect with it:

```
$ onlykey-agent user@myserver.com --skey derived-v2
$ onlykey-agent user@myserver.com --skey derived-v2 -c
```

GPG, create an identity that signs and decrypts with v2 keys:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>" --skey derived-v2 --dkey derived-v2
```

`ECC32v2` is another name for `derived-v2`, and `ECC32` (the default) is the original derivation. To make v2 the default for SSH, put `skey = derived-v2` in the [options file](#ssh-config-file).

### Key types {#key-types}

| Key type | Option | Derived keys | Stored keys |
| --- | --- | --- | --- |
| Ed25519 (GPG encryption: Curve25519) | default, or `-e ed25519` | Yes | Yes |
| NIST P-256 | `-e nist256p1` | Yes | Yes |
| RSA 2048 and 4096 | `-e rsa` | No | Yes, in RSA1-RSA4 |

SSH with a NIST P-256 key:

```
$ onlykey-agent user@myserver.com -e nist256p1
$ onlykey-agent user@myserver.com -e nist256p1 -c
```

GPG with NIST P-256 keys:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>" -e nist256p1
```

Changing the key type gives a different key, so use the same `-e` every time for an identity.

### Stored keys {#stored-keys}

Instead of derived keys, onlykey-agent can use keys you load onto the OnlyKey: up to 16 elliptic curve keys (ECC1-ECC16) and 4 RSA keys (RSA1-RSA4). Use a stored key when you already have a key you want to keep, such as an existing OpenPGP key, or when you need RSA. Stored keys are included in your OnlyKey backup.

Load an OpenPGP key with the [OpenPGP key guide](/importpgp), or an OpenSSH key as [below](#load-existing-openssh-private-key-stored-keys). With **Slot** set to **Auto Load** in the OnlyKey App, keys go to these slots:

| Key | Slot | Marked for |
| --- | --- | --- |
| RSA OpenPGP decryption key | RSA1 | Decryption |
| RSA OpenPGP signing key, or RSA OpenSSH key | RSA2 | Signing |
| ECC OpenPGP decryption key (Curve25519 or NIST P-256) | ECC1 | Decryption |
| ECC OpenPGP signing key (Ed25519 or NIST P-256) | ECC2 | Signing |

onlykey-agent signs only with a key marked for signing, and decrypts only with a key marked for decryption. OnlyKey App 6.0.0 marks keys only when **Slot** is **Auto Load**, so keep Auto Load for keys you use with onlykey-agent. (OnlyKey App 5.x had **Signature key** and **Decryption key** checkboxes; keys you marked with them stay marked.)

Choose the stored key with `-sk` (`--skey`, signing) and `-dk` (`--dkey`, decryption):

**SSH with a stored key:**

```
$ onlykey-agent user@myserver.com -sk ECC2
$ onlykey-agent user@myserver.com -sk ECC2 -c
$ onlykey-agent user@myserver.com -e rsa -sk RSA2 -c
```

Add `-e nist256p1` for a NIST P-256 key. With a stored key the public key is the same for every identity, so the identity only names the host to connect to.

#### GPG with a stored OpenPGP key {#gpg-agent-quickstart-guide-stored-keys}

**1.** [Load your OpenPGP key](/importpgp#loading-keys) with **Auto Load** and export its public key to a file, such as `publickey.asc`.

**2.** Create the GnuPG identity from the public key, with the slots of the signing and decryption keys:

```
$ onlykey-gpg init "Bob Smith <bob@example.com>" -sk ECC2 -dk ECC1 -i publickey.asc
```

For an RSA key, use `-sk RSA2 -dk RSA1`. For NIST P-256, add `-e nist256p1`. The user ID must match the one in the public key.

**3.** Set `GNUPGHOME=~/.gnupg/onlykey` as in the [GPG quickstart](#gpg-agent-quickstart-guide), and use GnuPG as usual.

Keys loaded with an older app into other slots work the same way, for example `-sk ECC5 -dk ECC4`.

#### Load an existing OpenSSH private key {#load-existing-openssh-private-key-stored-keys}

**1.** Put the OnlyKey into config mode and open the **Keys** tab of the OnlyKey App.

**2.** Paste your OpenSSH private key (for example the contents of `~/.ssh/id_rsa`) into **Key**, enter its passphrase if it has one, leave **Slot** on **Auto Load**, and select **Save to OnlyKey**.

**3.** Print the public key and connect:

```
$ onlykey-agent user@myserver.com -e rsa -sk RSA2
$ onlykey-agent user@myserver.com -e rsa -sk RSA2 -c
```

:::note
**ECC OpenSSH keys and OnlyKey App 6.0.0.** App 6.0.0 loads an Ed25519 or ECDSA OpenSSH key into ECC1 marked for decryption, not signing, so onlykey-agent cannot log in with it. Until an app update fixes this, use an RSA OpenSSH key, an OpenPGP key (Auto Load puts its signing key in ECC2), or onlykey-agent's [derived keys](#ssh-agent-quickstart-guide).
:::

### Post-quantum keys {#pqc}

onlykey-agent's SSH and GPG commands use classic keys: derived keys, and stored keys in RSA1-RSA4 and ECC1-ECC16. They do not use the composite post-quantum OpenPGP keys in PQC1-PQC4; use those with the [web app or onlykey-cli](/pqc#use-composite). For post-quantum file encryption, use [age with OnlyKey](/age).

- **GPG:** GnuPG cannot read composite keys. They are OpenPGP v6 keys ([RFC 9980](https://www.rfc-editor.org/rfc/rfc9980)), and GnuPG 2.4 and 2.5 do not read v6 keys. GnuPG's own post-quantum encryption follows LibrePGP, a different format, and has no post-quantum signatures. If you point `--skey` or `--dkey` at a PQC slot, onlykey-gpg stops with an error, because the OnlyKey does not give out a composite key's public key.
- **SSH:** OpenSSH has no post-quantum key type for logging in. The connection itself is already protected: OpenSSH 10.0 and newer use post-quantum key exchange (`mlkem768x25519-sha256`) by default, whichever key you log in with, including the keys on your OnlyKey. Only the login signature is classic.

#### For developers: the composite PQC module {#pqc-module}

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

## Approving requests: user input modes {#user-input-modes}

Each signature and decryption waits for you on the OnlyKey. Two [user input modes](/user-input-modes) decide how you approve onlykey-agent's requests:

| Setting in the OnlyKey App | onlykey-cli | Used for |
| --- | --- | --- |
| **SSH/GPG derived keys** | `derivedkeymode` | [Derived keys](#derived-keys), original and v2 |
| **Stored keys** | `storedkeymode` | [Stored keys](#stored-keys) in RSA1-RSA4 and ECC1-ECC16 |

Each can be **Button press** (tap any button, the default) or **Challenge code** (press the three buttons onlykey-agent prints). Change them in config mode, in the OnlyKey App under **Preferences › User Input Modes**, or with onlykey-cli, for example `onlykey-cli derivedkeymode 1` for button press.

### Setting derived key user input mode {#setting-derived-key-user-input-mode}

The **SSH/GPG derived keys** setting applies to every derived SSH and GPG key. With challenge code, onlykey-agent prints the code with its "Confirm on OnlyKey" message. For SSH the message appears in your terminal. GnuPG starts the agent in the background. From lib-agent 1.0.11 the message is then shown in the terminal GnuPG is running in, or in a pinentry window when there is no terminal, until you confirm. With older versions it cannot be shown, so use **Button press** for keys you use with GPG.

### Setting stored key user input mode {#setting-stored-key-user-input-mode}

The **Stored keys** setting applies to keys in RSA1-RSA4 and ECC1-ECC16 (and PQC1-PQC4, which onlykey-agent does not use). The challenge code is shown the same way as for derived keys.

## Command reference {#reference}

**`onlykey-agent [options] IDENTITY [-- COMMAND ...]`**

`IDENTITY` is `[user@]host[:port]`, or the full path of a file of public keys saved from onlykey-agent. With no mode option, onlykey-agent prints the public key.

| Option | Meaning |
| --- | --- |
| `-c`, `--connect` | Connect to the identity's host with `ssh` |
| `--mosh` | Connect with `mosh` |
| `-s`, `--shell` | Start your shell with the agent |
| `-- COMMAND` | Run a command with the agent |
| `-f`, `--foreground` | Run as an agent until stopped (needs `--sock-path`) |
| `-d`, `--daemonize` | Run as an agent in the background and print the `SSH_AUTH_SOCK` line (Linux and macOS) |
| `--sock-path PATH` | Agent socket path (on Windows, a named pipe such as `\\.\pipe\onlykey-agent`) |
| `-e`, `--ecdsa-curve-name` | `ed25519` (default), `nist256p1` or `rsa` |
| `-sk`, `--skey` | Signing key: `ECC32` (derived, default), `derived-v2`, `ECC1`-`ECC16`, `RSA1`-`RSA4` |
| `--timeout SECONDS` | How long to wait for an SSH client to connect |
| `--log-file PATH` | Write the agent's log to a file |
| `-v`, `-vv` | More logging; `--debug` also logs SSH protocol messages |
| `--version` | Show the onlykey-agent, lib-agent and python-onlykey versions |

**`onlykey-gpg init [options] "Name <email>"`**

| Option | Meaning |
| --- | --- |
| `-sk`, `--skey` | Signing key: `ECC32` (derived, default), `derived-v2`, `ECC1`-`ECC16`, `RSA1`-`RSA4` |
| `-dk`, `--dkey` | Decryption key: same choices |
| `-e`, `--ecdsa-curve` | `ed25519` (default) or `nist256p1` |
| `-i`, `--import-pub FILE` | Use the public key of a [stored OpenPGP key](#gpg-agent-quickstart-guide-stored-keys) |
| `-t`, `--time` | Key creation time, in seconds since 1970 (default 0). A different time gives a different derived key |
| `-s`, `--subkey` | Add an OnlyKey subkey to an existing GnuPG key |
| `--homedir DIR` | GnuPG home directory to create (default `~/.gnupg/onlykey`) |
| `-v`, `-vv` | More logging |

## Troubleshooting {#troubleshooting}

**"Connection error" or the OnlyKey is not found.** Unplug and replug the OnlyKey and unlock it with your PIN. On Linux, install the [udev rule](/linux). Close the OnlyKey App and other apps that may be using the OnlyKey.

**The OnlyKey blinks but nothing happens, or the request times out.** You may be in challenge-code mode: enter the three buttons onlykey-agent printed, within 20 seconds. On an OnlyKey DUO, use onlykey-agent 1.1.18 or later. See [user input modes](#user-input-modes).

**SSH ignores the OnlyKey key.** If `~/.ssh/config` sets `IdentitiesOnly yes` for the host, SSH offers only the files listed there. Save the public key (`onlykey-agent user@host > ~/.ssh/host.pub`) and add `IdentityFile ~/.ssh/host.pub` for that host. Also check that a server allows your key type and that the key in `authorized_keys` is the one for the same identity, key type and derivation.

**"Too many authentication failures".** Your regular `ssh-agent` or other keys are offered first. Set `IdentitiesOnly yes` and `IdentityFile` as above.

**`gpg: signing failed` or `decryption failed: No secret key`.** Check that `GNUPGHOME` points to `~/.gnupg/onlykey`, and restart the agent with `pkill -f onlykey-gpg-agent`. With a stored key, check that it was loaded with **Auto Load** so it is marked for signing or decryption.

**Get a log.** Run onlykey-agent with `-vv`. For GPG, the agent writes `gpg-agent.log` in your GnuPG home directory; for more detail, add `-vv` to the agent command in `run-agent.sh` (or `run-agent.cmd`) there, and remove it when you are done, because at that level the log records the session key of every message you decrypt. If you need help, open an issue at [onlykey-agent](https://github.com/trustcrypto/onlykey-agent/issues) with the log, after removing anything private.
