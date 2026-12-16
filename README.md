# molnar-repo — Personal Arch Linux Repository

Arch Linux `pacman` repository hosting packages for **Conky NextGen** and its companion tools.

## Setup (`/etc/pacman.conf`)

Add the following section to `/etc/pacman.conf`:

```ini
[molnar-repo]
SigLevel = Optional TrustAll
Server = https://molnari811023.github.io/arch-repo/$arch
```

Then refresh and install:

```bash
sudo pacman -Sy
sudo pacman -S conky-nextgen-git conky-mng icloud-rs python-pyicloud litunes googlefindmytools-git
```

## Included Packages

- `conky-mng-1.27.2.r1.gb0da527-1-x86_64.pkg.tar.zst`
- `conky-nextgen-git-1.1.0.r212.g59e4af6-1-any.pkg.tar.zst`
- `gnome-shell-extension-conky-layer-git-1.0.0.r6.g4c4fa7f-1-any.pkg.tar.zst`
- `googlefindmytools-git-r164.660be53-1-any.pkg.tar.zst`
- `icloud-rs-0.1.2-1-x86_64.pkg.tar.zst`
- `litunes-0.1.0-11-x86_64.pkg.tar.zst`
- `python-pyicloud-2026.12.3-1-any.pkg.tar.zst`
- `rustunes-bin-0.3.0-1-x86_64.pkg.tar.zst`
- `rustunes_patched-0.3.0-2-x86_64.pkg.tar.zst`


### Notes
- **`rustunes_patched`**: `rustunes` patched with Apple Books (EPUB, PDF) and Audiobooks (`.m4b` / `.m4a` / `.mp3`) USB/Wi-Fi sync (`rustunes books list|add|remove|clear|list-audiobooks|add-audiobook|remove-audiobook`), until upstream [fbiba/rustunes#6](https://github.com/fbiba/rustunes/pull/6) is merged.
