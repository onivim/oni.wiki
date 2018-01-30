# Installing Oni

- [Windows](#windows)
- [Mac](#mac)
- [Linux](#linux)

> NOTE: Windows & OSX releases come with a bundled neovim release, so you do not need a neovim install on those platforms.

## Windows

- Download the [Oni installer](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-ia32-win.exe) for Windows
- Once it is downloaded, run the installer. This will only take a minute.
- By default, Oni is installed under `C:\Program Files (x86)\Oni` for a 64-bit machine.

A [zip archive](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-ia32-win.zip) is also available if you prefer.

> You may want to add Oni to your `%PATH%`, so that from the console, you can open Oni via `oni`

## Mac

- Download [Oni](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-osx.dmg) for Mac
- Double-click on the archive to expand
- Drag `Oni.app` to the `Applications` folder

To enable key repeat when pressing & holding a key in Oni, write the following in your terminal:

```sh
defaults write com.extropy.oni ApplePressAndHoldEnabled -bool false
```

> You can invoke `oni` from your terminal after adding it to your PATH, though CMD-Shift-P > Add to Path

## Linux

### Debian and Ubuntu based distributions

> If you do not have Neovim, follow the instructions to [Install Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim) and ensure the 'nvim' binary is available. Version `0.2.1` is required..

- Download the [.deb package (64-bit)](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-amd64-linux.deb)
- Install the package with `sudo dpkg -i <file>.deb`

A [tar.gz](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-x64-linux.tar.gz) is also available.

### Red Hat based distributions (Fedora, CentOS)

> If you do not have Neovim, follow the instructions to [Install Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim) and ensure the 'nvim' binary is available. Version `0.2.1` is required..

- Download the [.rpm package](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-x86_64-linux.rpm)
- Install the package with `sudo dnf install <file>.rpm`

A [tar.gz](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-x64-linux.tar.gz) is also available.

### Arch based distributions

- Available via the [AUR](https://aur.archlinux.org/packages/oni/)
- Install the package with `yaourt -S oni`

A [tar.gz](https://github.com/onivim/oni/releases/download/v0.2.21/Oni-0.2.21-x64-linux.tar.gz) is also available.
