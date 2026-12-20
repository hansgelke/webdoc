# Installing Zephyr on macOS

Dec 20, 2026 · @Hans

## Overview

A working Zephyr setup on macOS takes four parts: Homebrew host tools, a Python virtual environment with `west`, the Zephyr source tree, and the Zephyr SDK toolchains. Plan 30–60 minutes and about 15 GB of disk space.

Requirements:

- macOS on Apple Silicon or Intel, with the Xcode Command Line Tools (`xcode-select --install`)
- Python 3.12 (strongly recommended by the Zephyr docs)
- CMake 3.28.0 or newer and dtc 1.4.6 or newer (both come from Homebrew)
- Workspace location used in this guide: `~/zephyrproject`

The steps follow the official [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html). Current releases listed there: 4.5.0, plus 3.7.0 as LTS.

## Step 1: Install Homebrew and host tools

1. Install Homebrew from [brew.sh](https://brew.sh) and run the two `eval` lines it prints at the end, so `brew` is on your PATH.
2. Install the build dependencies:

```bash
brew install cmake ninja gperf python3 python-tk ccache qemu dtc libmagic wget openocd
```

3. Put Homebrew’s unversioned Python links on your PATH, so `python` and `pip` point to Homebrew’s Python:

```bash
(echo; echo 'export PATH="'$(brew --prefix)'/opt/python/libexec/bin:$PATH"') >> ~/.zprofile
source ~/.zprofile
```

4. Check the versions:

```bash
cmake --version   # 3.28.0 or newer
python3 --version # 3.12 recommended
dtc --version     # 1.4.6 or newer
```

## Step 2: Create a Python virtual environment and install west

A virtual environment keeps Zephyr’s Python packages separate from the system Python.

```bash
python3 -m venv ~/zephyrproject/.venv
source ~/zephyrproject/.venv/bin/activate
pip install west
```

The prompt now starts with `(.venv)`. Activate the environment again in every new terminal before using `west`.

## Step 3: Get the Zephyr source

`west init` creates the workspace and `west update` pulls Zephyr plus all its modules (HALs, including the Raspberry Pi one). The download is several GB.

```bash
west init -m https://github.com/zephyrproject-rtos/zephyr ~/zephyrproject
cd ~/zephyrproject
west update
west zephyr-export
west packages pip --install
```

- `west zephyr-export` registers Zephyr with CMake, so applications outside the workspace can find it.
- `west packages pip --install` installs Zephyr’s Python requirements into the virtual environment.
- To pin a release instead of the main branch, add `--mr v4.5.0` (or `--mr v3.7.0` for LTS) to `west init`.

## Step 4: Install the Zephyr SDK

The SDK contains the cross-compilers (including `arm-zephyr-eabi` for the RP2350) and host tools. `west` downloads the version that matches your Zephyr tree.

```bash
cd ~/zephyrproject/zephyr
west sdk install
```

- To save disk space, install only the ARM toolchain: `west sdk install -t arm-zephyr-eabi`.
- `west sdk install --help` lists options for the install location and toolchain selection.
- Manual downloads are on the [sdk-ng releases page](https://github.com/zephyrproject-rtos/sdk-ng/releases). On macOS, pick the `macos-aarch64` build for Apple Silicon or `macos-x86_64` for Intel.

## Step 5: Test with Blinky on a Raspberry Pi Pico 2

Building the Blinky sample proves the toolchain works. The Pico 2 board target in Zephyr is `rpi_pico2/rp2350a/m33`.

```bash
cd ~/zephyrproject/zephyr
west build -p always -b rpi_pico2/rp2350a/m33 samples/basic/blinky
```

The build writes `build/zephyr/zephyr.uf2`. Flash it one of two ways:

1. **USB drag-and-drop:** hold BOOTSEL while plugging in the Pico 2. It mounts as the `RP2350` drive. Copy the file across:

```bash
cp build/zephyr/zephyr.uf2 /Volumes/RP2350/
```

2. **Debug probe (SWD):** with a Raspberry Pi Debug Probe connected, run `west flash -r openocd`. RP2350 support may need Raspberry Pi’s OpenOCD fork if the Homebrew version is too old.

The on-board LED blinks once per second when everything works. For serial output, use a USB-UART adapter on GPIO0/GPIO1 and open it with `screen /dev/tty.usbserial-* 115200` (or `tio`).

## Daily use and troubleshooting

In each new terminal session:

```bash
source ~/zephyrproject/.venv/bin/activate
cd ~/zephyrproject
```

To update Zephyr and its modules:

```bash
cd ~/zephyrproject/zephyr && git pull
west update
west packages pip --install
```

Rerun `west sdk install` after a Zephyr upgrade if the build reports an SDK version mismatch.

| Problem | Fix |
| --- | --- |
| `west: command not found` | The virtual environment is not active; run the `source` command above. |
| CMake can’t find Zephyr | Run `west zephyr-export` again, or `source zephyr/zephyr-env.sh`. |
| `dtc` or `cmake` too old | `brew upgrade cmake dtc` |
| SDK not found | Rerun `west sdk install`, or set `ZEPHYR_SDK_INSTALL_DIR` to the SDK folder. |
| macOS blocks an SDK binary as unverified | `xattr -dr com.apple.quarantine <sdk folder>` |
| Pico drive not mounting | Use a data-capable USB cable and hold BOOTSEL before plugging in. |

## Sources

- [Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- [Zephyr SDK releases](https://github.com/zephyrproject-rtos/sdk-ng/releases)
