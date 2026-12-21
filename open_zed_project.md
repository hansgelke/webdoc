# Zephyr project in Zed with GitHub (test\_blinky)

Dec 20, 2026 

## Overview

The result is a standalone Zephyr application called `test_blinky` that blinks the LED on a Raspberry Pi Pico 2. It is edited in Zed with full code completion and is stored in [github.com/mygitusername/test\_blinky](https://github.com/mygitusername/test_blinky).

The app lives in its own folder, outside the Zephyr workspace. It uses the shared Zephyr tree in `~/zephyrproject`, so the repository holds only your own code.

Prerequisites:

- Zephyr installed as in *Installing Zephyr on macOS* (workspace `~/zephyrproject`, SDK installed)
- Zed installed
- An empty GitHub repository: `https://github.com/mygitusername/test_blinky`

Final folder layout:

```text
~/projects/test_blinky/
├── .clangd              # code-completion settings for clangd
├── .gitignore
├── .zed/
│   ├── settings.json    # Zed project settings
│   └── tasks.json       # build / flash tasks
├── CMakeLists.txt
├── prj.conf
├── README.md
├── src/
│   └── main.c
└── build/               # generated, not committed
```

## Step 1: Set up GitHub access and clone the repository

GitHub no longer accepts account passwords for `git push`. The simplest way to sign in is the GitHub CLI:

```bash
brew install gh
gh auth login        # choose GitHub.com, HTTPS, "Login with a web browser"
```

Set your name and email for commits once, if you have not done so:

```bash
git config --global user.name "mygitusername"
git config --global user.email "you@example.com"
```

Clone the empty repository into a projects folder:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/mygitusername/test_blinky.git
cd test_blinky
```

Git warns that you cloned an empty repository. That is expected.

## Step 2: Create the application files

All files go in `~/projects/test_blinky`. Create them in Zed or with any editor.

**CMakeLists.txt** sets the default board, so `west build` needs no `-b` option:

```cmake
cmake_minimum_required(VERSION 3.20.0)

# Default board: Raspberry Pi Pico 2 (can be overridden with -b)
set(BOARD rpi_pico2/rp2350a/m33 CACHE STRING "")

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(test_blinky)

target_sources(app PRIVATE src/main.c)
```

**prj.conf** enables the Kconfig options the app needs:

```text
CONFIG_GPIO=y
CONFIG_PRINTK=y
```

**src/main.c** toggles the board’s `led0` every 500 ms:

```c
#include <zephyr/kernel.h>
#include <zephyr/drivers/gpio.h>

#define BLINK_MS 500

/* led0 alias comes from the board's devicetree */
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios);

int main(void)
{
	if (!gpio_is_ready_dt(&led)) {
		printk("LED device not ready\n");
		return 0;
	}

	if (gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE) < 0) {
		printk("LED configure failed\n");
		return 0;
	}

	while (1) {
		gpio_pin_toggle_dt(&led);
		printk("blink\n");
		k_msleep(BLINK_MS);
	}

	return 0;
}
```

**.gitignore** keeps generated files out of the repository:

```text
build/
.cache/
.DS_Store
```

**README.md** (short description for GitHub):

```markdown
# test_blinky

Zephyr blinky for Raspberry Pi Pico 2 (RP2350).

Build:  west build
Flash:  copy build/zephyr/zephyr.uf2 to the RP2350 drive
```

## Step 3: Build and flash from the terminal

Build once in the terminal before opening Zed. The build also writes `build/compile_commands.json`, which Zed needs for code completion.

```bash
source ~/zephyrproject/.venv/bin/activate
export ZEPHYR_BASE=~/zephyrproject/zephyr
cd ~/projects/test_blinky
west build -p always
```

The `ZEPHYR_BASE` line tells `west` where Zephyr is, because the app sits outside the workspace. To make it permanent, add it to `~/.zprofile`:

```bash
echo 'export ZEPHYR_BASE=~/zephyrproject/zephyr' >> ~/.zprofile
```

Flash the result:

- **USB:** hold BOOTSEL, plug in the Pico 2, then `cp build/zephyr/zephyr.uf2 /Volumes/RP2350/`
- **Debug probe:** `west flash -r openocd`

The LED blinks at 1 Hz and the serial console on GPIO0/GPIO1 prints `blink`.

## Step 4: Open the project in Zed

Zed uses clangd for C. clangd reads `build/compile_commands.json` and asks the Zephyr cross-compiler for its system headers. Three small files set this up; they are committed with the project.

1. Install the `zed` command once: in Zed, open the command palette (Cmd+Shift+P) and run **cli: install**.
2. Create the files below, then open the project:

```bash
cd ~/projects/test_blinky
zed .
```

**.clangd** points clangd at the build folder and removes GCC-only flags that clangd does not understand:

```yaml
CompileFlags:
  CompilationDatabase: build
  Remove:
    - -fno-reorder-functions
    - -fno-defer-pop
    - -fno-printf-return-value
    - -mfp16-format=*
    - --param=*
    - -specs=*
```

**.zed/settings.json** lets clangd query the Zephyr ARM compiler for its headers:

```json
{
  "lsp": {
    "clangd": {
      "binary": {
        "arguments": [
          "--background-index",
          "--query-driver=/Users/*/zephyr-sdk-*/arm-zephyr-eabi/bin/arm-zephyr-eabi-*"
        ]
      }
    }
  },
  "tab_size": 8,
  "hard_tabs": true
}
```

The tab settings match the Zephyr coding style. If the SDK is installed elsewhere, adjust the `--query-driver` path.

**.zed/tasks.json** adds build and flash commands to Zed:

```json
[
  {
    "label": "Zephyr: build",
    "command": "source ~/zephyrproject/.venv/bin/activate && export ZEPHYR_BASE=~/zephyrproject/zephyr && west build",
    "cwd": "$ZED_WORKTREE_ROOT",
    "reveal": "always"
  },
  {
    "label": "Zephyr: pristine build",
    "command": "source ~/zephyrproject/.venv/bin/activate && export ZEPHYR_BASE=~/zephyrproject/zephyr && west build -p always",
    "cwd": "$ZED_WORKTREE_ROOT",
    "reveal": "always"
  },
  {
    "label": "Zephyr: flash (USB / UF2)",
    "command": "cp build/zephyr/zephyr.uf2 /Volumes/RP2350/",
    "cwd": "$ZED_WORKTREE_ROOT",
    "reveal": "always"
  },
  {
    "label": "Zephyr: flash (debug probe)",
    "command": "source ~/zephyrproject/.venv/bin/activate && export ZEPHYR_BASE=~/zephyrproject/zephyr && west flash -r openocd",
    "cwd": "$ZED_WORKTREE_ROOT",
    "reveal": "always"
  }
]
```

Run a task with the command palette: **task: spawn**, then pick the task. **task: rerun** repeats the last one.

After the first build, restart clangd (command palette: **editor: restart language server**). Code completion and go-to-definition then work for Zephyr APIs such as `gpio_pin_toggle_dt`.

## Step 5: Commit and push to GitHub

Check that `build/` does not show up, then make the first commit and push it as the `main` branch:

```bash
cd ~/projects/test_blinky
git status                 # build/ must not be listed
git add .
git commit -m "Initial Zephyr blinky for Pico 2 with Zed setup"
git branch -M main
git push -u origin main
```

The files now appear at [github.com/mygitusername/test\_blinky](https://github.com/mygitusername/test_blinky). After this first push, a plain `git push` is enough.

Zed can do the same from its Git panel (command palette: **git panel: toggle focus**): stage files, write a message, commit and push.

## Daily workflow and troubleshooting

1. `cd ~/projects/test_blinky && zed .`
2. Edit code; run **task: spawn → Zephyr: build**.
3. Flash with **Zephyr: flash (USB / UF2)** or **Zephyr: flash (debug probe)**.
4. Commit and push: `git add . && git commit -m "..." && git push`, or use the Git panel.

On another Mac, `git clone https://github.com/mygitusername/test_blinky.git` plus the Zephyr installation is all that is needed.

| Problem | Fix |
| --- | --- |
| `find_package(Zephyr)` fails | `ZEPHYR_BASE` is not set; export it or add it to `~/.zprofile`. |
| `west: command not found` in a task | The venv path in `tasks.json` is wrong; check `~/zephyrproject/.venv`. |
| Red squiggles on `#include <zephyr/...>` | Build once, then restart the language server. |
| clangd cannot find `stdint.h` or `stdio.h` | Fix the `--query-driver` path to match your SDK folder. |
| `git push` asks for a password | Run `gh auth login`; GitHub rejects account passwords. |
| `build/` shows in `git status` | Check that `.gitignore` is in the repository root. |
