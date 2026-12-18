# KLinux APT repository

**English** | [한국어](README.ko.md)

Debian 13 (trixie) repository for updates to the KLinux tools (klinux-tools), served with GitHub Pages.
It is generated automatically by the build script (build-apt-repo.ps1). Do not edit it by hand.

## On KLinux
Already configured: `sudo apt update && sudo apt upgrade`

## On another Debian 13 system
```bash
curl -fsSLo /tmp/klinux-archive-keyring.deb https://leeyonghe.github.io/klinux-apt/klinux-archive-keyring.deb
sudo apt install /tmp/klinux-archive-keyring.deb     # signing public key + repository address
sudo apt update && sudo apt install klinux-tools
```

- Packages: klinux-tools, klinux-archive-keyring (version 1.1.0+202612180729)
- Signing key fingerprint: `001251C3A176FBF63065012DD4FB417BFE03EE51`
- License: GPL-3.0-or-later (https://github.com/leeyonghe/klinux)
