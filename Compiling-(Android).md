# Android:

## Set up Termux

Download the F-Droid `.apk` from [here](https://f-droid.org/) and install it.

If you get this warning:
```
For your security, your phone is not allowed to install unknown apps from this source.
```
just press settings and enable `Allow from this source`.

After installing F-Droid, open it and search for `Termux Terminal` then install it.

Open Termux and type `pkg upgrade -y` then press enter. When you see the text "The default action is to keep your current version" type `I` and press enter.

After it finishes, type `termux-setup-storage` and hit enter then press `Allow`.

Then type:
```
pkg remove libglvnd
pkg install git wget make python getconf zip \
apksigner clang binutils libglvnd-dev aapt libandroid-execinfo which x11-repo sdl2
```

## Compilation

It's time to compile the game. First clone the repo by running the following command:
```sh
git clone https://github.com/ManIsCat2/sm64coopdx.git
cd sm64coopdx
```

Then, compile the project by running these command:
```sh
make -j$(nproc)
cp build/us_pc/sm64coopdx.apk /storage/emulated/0
```

You can append [build flags](https://github.com/ManIsCat2/sm64coopdx/wiki/Build-Flags) to your make invocation for any needed changes.

After that you should find your `.apk` in your Internal Storage root, just install it and enjoy.