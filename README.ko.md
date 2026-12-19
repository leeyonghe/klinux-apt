# KLinux APT 저장소

[English](README.md) | **한국어**

KLinux 자체 도구(klinux-tools)의 업데이트를 받는 Debian 13(trixie) 저장소입니다. GitHub Pages 로 제공합니다.
이 저장소는 빌드 스크립트(build-apt-repo.ps1)가 자동으로 만듭니다. 직접 고치지 마세요.

## KLinux 에서
이미 설정되어 있습니다: `sudo apt update && sudo apt upgrade`

## 다른 Debian 13 에서
```bash
curl -fsSLo /tmp/klinux-archive-keyring.deb https://leeyonghe.github.io/klinux-apt/klinux-archive-keyring.deb
sudo apt install /tmp/klinux-archive-keyring.deb     # 서명 공개 키 + 저장소 주소
sudo apt update && sudo apt install klinux-tools
```

- 패키지: klinux-tools, klinux-archive-keyring (버전 1.1.0+202612191422)
- 서명 키 지문: `001251C3A176FBF63065012DD4FB417BFE03EE51`
- 라이선스: GPL-3.0-or-later (https://github.com/leeyonghe/klinux)
