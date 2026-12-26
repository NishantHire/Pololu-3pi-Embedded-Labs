# Pololu 3pi+ Embedded Labs

Embedded programs for the **Pololu 3pi+ 2040 robot** (RP2040), written in **Lingua Franca and C** for my Real-Time Embedded Systems course at Arizona State University.

They start with timers and GPIO and build up to interrupts, sensor feedback, hill climbing, and track following. The last lab runs on a computer instead of the robot: it uses Python for pedestrian detection and C for braking.

<img src="docs/images/track3.jpg" alt="Pololu 3pi+ robot on an oval test track labeled Track 3" width="360">

*The robot on one of the four track layouts I used to tune the track-following controller.*

## What's here

| Topic | What it does |
| --- | --- |
| **Track following** | Steers from five reflectance sensors, handles sharp turns, and tries to recover when it loses the track |
| **Hill climbing** | Climbs a ramp, stays away from the edges, turns around at the top, and comes back down |
| **GPIO interrupts** | Four ways to handle a button press: callback, action, debounced, and modal |
| **Robot motion** | Drives set distances, turns in a square, and backs away after a bump |
| **Sensors** | Works out pitch and roll from the accelerometer |
| **Timers and GPIO** | LED blinking, serial output, and direct register access |
| **ADAS simulation** | Python pedestrian detection sends brake requests to a C program using Protocol Buffers |

The [lab guide](docs/LABS.md) links to every program and lists the settings I used.

## Track following

The code is in [TrackFollowSolution.lf](src/TrackFollowSolution.lf).

The robot reads five reflectance sensors every 50 ms and combines them into one error value, which shows how far the track is to the left or right.

- **Small error:** it adjusts the two motors in proportion to the error.
- **Large error:** it pivots to get around a sharp corner.
- **Track lost:** it keeps turning in the last known direction for about 1.2 seconds, then stops if it can't find the track.

## Hill climbing

The code is in [HillClimbSolution.lf](src/HillClimbSolution.lf).

This one combines the line sensors, wheel encoders, accelerometer, and gyroscope. If the robot reaches an edge on the way up or down, it backs up, turns away, and carries on.

```mermaid
flowchart TD
    C[Calibrate] --> U[Climb]
    U --> P[Pause at the top]
    P --> T[Turn around]
    T --> D[Descend]
    D --> S[Stop]
    U -->|Edge| BU[Back up and turn]
    BU --> U
    D -->|Edge| BD[Back up and turn]
    BD --> D
```

## Build and run

You need the Lingua Franca compiler (`lfc`) and Nix. The Nix shell provides the ARM compiler, CMake, and `picotool`.

```bash
git clone https://github.com/NishantHire/Pololu-3pi-Embedded-Labs.git
cd Pololu-3pi-Embedded-Labs
git submodule update --init
nix develop
make build APP=TrackFollowSolution
```

To load a program, hold **B**, press and release **RESET**, then release **B**:

```bash
picotool load -x bin/TrackFollowSolution.elf
```

The robot calibrates for 10 seconds and then starts moving on its own, so put it on the track first. The [build guide](docs/BUILD.md) has the full setup, and the ADAS lab has [its own steps](docs/LABS.md#lab-8-federated-adas).

## Tests

```bash
make test
```

This runs 17 checks on the tilt and clamping math on your computer. GitHub Actions also compiles the programs on every push. How the robot actually moves still has to be checked on the robot. More in [testing notes](docs/VALIDATION.md).

## Credits

This repo is built on the [Lingua Franca 3pi template](https://github.com/lf-lang/lf-3pi-template) and follows the [Lingua Franca Embedded Systems Labs](https://www.lf-lang.org/embedded-lab/GettingStarted.html). I wrote the lab solutions, named `*Solution.lf`. The ADAS lab started from the course's starter code, and the other examples came with the template.

It also uses [pololu-3pi-c](https://github.com/lf-lang/pololu-3pi-c), the [Pico SDK](https://github.com/raspberrypi/pico-sdk), and [rp2040js](https://github.com/wokwi/rp2040js). See [LICENSE.txt](LICENSE.txt) for the template's license.
