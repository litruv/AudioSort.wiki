AudioSort runs as a desktop app built with Electron. Follow the steps below to get it up and running on your machine.

## System Requirements

* Windows 10 or newer (64-bit)
* 4 GB of RAM or more
* Around 500 MB free for the app itself, plus space for your audio library
* WAV files (16/24-bit PCM recommended)

## Windows Setup

1. Download the latest `AudioSort Setup` installer from the releases page.
2. Run it and follow the prompts — you can pick a custom install location if you want.
3. Once it’s done, launch AudioSort from the Start Menu or the desktop shortcut.

![Installer completion](assets/installer-finish.png)

## Updating

* You can install new versions right over the top of the old one — your settings and library data will stay safe.
* After updating, open the app and hit **Rescan Library** to keep everything in sync with your files.

## Development Builds

If you’re contributing or just want to run from source:

```powershell
# clone the repo
git clone https://github.com/litruv/AudioSort.git
cd AudioSort

# install dependencies
yarn install # or npm install

# start the dev build
npm run dev
```

The dev script spins up Vite for the renderer, watches TypeScript, and runs Electron with live reload.