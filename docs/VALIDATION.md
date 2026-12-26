# Testing notes

## Math checks

```bash
make test
```

This pulls the tilt and clamping code out of the Lingua Franca files and runs 17 checks on it with a normal C compiler. All 17 passed on my Mac and on Linux on November 19, 2026.

It doesn't cover timing, interrupts, sensor noise, or motor behavior.

## Compiling

GitHub Actions compiles the programs on every push.

On November 19, 2026, I also built the 17 programs that were in the repo at the time on my Mac:

| Tool | Version |
| --- | --- |
| Lingua Franca | `lfc 0.13.0` |
| ARM compiler | Arm GNU Toolchain 14.2.Rel1 |
| CMake | 3.31.6 |
| Nix packages | `nixos-25.05` |

`flake.lock` pins the Nix packages used for that build.

## On the robot

I ran the hill-climbing and track-following programs on the robot, and tuned track following on four track layouts. I haven't added a video or measured turn accuracy yet.

## Emulator

`make test-emulator` runs compiled `.hex` files in the Pico emulator that came with the template. It shows serial output, but it doesn't simulate the robot's sensors or motors.
