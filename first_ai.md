The Zephyr project is set up in `/aitest_blinky` and builds cleanly for the Pico 2. I haven't flashed it, so the blinking isn't confirmed on hardware yet.

`src/main.c` turns the user LED on for 1000 ms and off for 1000 ms, in a loop. It uses the board's `led0` alias, which the build resolved to GP25, the Pico 2's user LED. I also added `CMakeLists.txt`, `prj.conf`, a `.gitignore` for `build/`, and a `README.md` with the build and flash steps.

**Build**, using your existing Zephyr install in `~/zephyrproject`:
```sh
west build -b rpi_pico2/rp2350a/m33
```

**Flash**, either way:
- **USB:** hold BOOTSEL while plugging in the board, then run `west flash -r uf2`. You can also copy `build/zephyr/zephyr.uf2` to the `RP2350` drive.
- **Debug probe:** run `west flash`, which uses OpenOCD with a CMSIS-DAP probe by default.

This is for the plain Pico 2. On a **Pico 2 W** the LED is wired to the wireless chip instead of GP25, so this code wouldn't blink it.

Nothing is committed to git yet.
