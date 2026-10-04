# Starlight

## Getting Started

To get started with Starlight's source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

To initialize your local repository, run:

```bash
repo init -u https://github.com/15168142/manifest-pos.git -b seventeen --depth=1 -g default,-mips,-darwin,-notdefault --git-lfs
```

Then, sync the repository:

```bash
repo sync -c --fail-fast --no-clone-bundle --no-tags --optimized-fetch -j$(nproc)
```

## Building the System

Initialize the ROM build environment by sourcing the envsetup.sh script:

```bash
source build/envsetup.sh
```

After cloning the device-specific sources, use breakfast to configure the build for your device:

```bash
breakfast devicecodename
```

Start the compilation:

```bash
m leonids
```
