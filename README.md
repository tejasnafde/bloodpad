# bloodpad

[![CI](https://github.com/tejasnafde/bloodpad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/tejasnafde/bloodpad/actions/workflows/ci.yml)

Game controller input for the [Blood](https://github.com/anomalyco/blood) language: sticks, triggers, buttons, hot plug and rumble on macOS and Windows, and a scripted pad for tests.

It is written only in Blood. There is no C or Objective-C to compile.

## Status

Early work, for Blood 0.0.23. **Nobody has pressed a button or moved a stick on a real controller with it yet**, on either system. Reports are welcome.

One real pad was seen at rest, on a Windows 11 laptop on 2026-12-30. It was a generic USB pad (0079:0006), which XInput does not see by itself, so [bloodmap](https://github.com/tejasnafde/bloodmap) presented it as a virtual Xbox pad. The `padprint` that CI built ran for 300 frames. It reported `XInput pad 1 (Xbox, can rumble)`, sticks and triggers at 0.00, and no buttons.

| | macOS | Windows |
|---|---|---|
| System library | GameController, CoreHaptics | XInput 1.4 |
| Pads it should find | Xbox, PlayStation, Switch Pro and MFi, wired or Bluetooth, as far as macOS supports them | Xbox pads and pads that act like one |
| Runs and stays quiet with no pad | Checked on macOS 27 | Checked on a Windows Server 2025 runner |
| Sticks, triggers and buttons | Checked with Apple's in-memory controller, through the same calls | Conversion checked with made-up readings |
| Finds a connected pad | Not checked | Checked with one pad at rest, through bloodmap |
| Hot plug | Not checked | Not checked |
| Rumble | The pattern is accepted by CoreHaptics; no motor has run | Not checked |
| PlayStation and Switch pads | Not checked | Not supported by XInput |

The core (deadzones, curves, button edges, labels, choosing the active pad) has no system access and is covered by unit tests. On Linux it should work with your own `pad.Source`, but there is no Linux backend.

## Install

There is no package registry for Blood. Add both packages from Git, at the tag of a [release](https://github.com/tejasnafde/bloodpad/releases):

```sh
blood pkg add github:tejasnafde/bloodpad@v0.1.0 --path lib/pad --name pad
blood pkg add github:tejasnafde/bloodpad@v0.1.0 --path lib/pad-native --name pad.native --allow-ffi
```

`package.lock` then records the exact commit. A full 40 character commit SHA works in place of the tag.

`pad` alone is enough for code that only reads a `pad.Hub`, and for tests.

## Use

This is [`examples/minimal/main.blood`](examples/minimal/main.blood), which CI compiles:

```blood
namespace minimal

pub fn main() needs { std.sys.Stdio, std.sys.Clock } {
    provide { pad.native.System, pad.native.Live } {
        pad.native.read_in_background(true) // Console programs only.
        let hub = pad.Hub.new(pad.Tuning { left_curve: .Expo { amount: 0.4 } })
        for _ in 0..600 {
            pad.native.pump() // Console programs only.
            let now_ms = std.sys.Clock.now() / 1000000
            hub.update(now_ms)
            if hub.active() is .Some(p) {
                let steer = p.state.left
                if p.pressed(.South) {
                    std.sys.Stdio.eprintln("${p.label(.South)} fired, steering ${steer.x}")
                    let _ = hub.rumble(p.id, 0.8, 0.3, 200, now_ms)
                }
            }
            std.sys.Clock.sleep(std.time.millis(16))
        }
    }
}
```

A program with its own window and event loop leaves out `read_in_background` and `pump`. Use `pad.native.Live` on the main thread.

`padprint` prints live values:

```sh
blood build padprint.main -o padprint
./padprint          # r rumbles the pad in use, q quits
./padprint --demo   # a scripted pad, no controller needed
```

## Test your input code without a controller

`pad.Scripted` replays one list of pads for each `update`, then repeats the last. A pad missing from a list is disconnected.

```blood
test "South fires once" {
    let up = pad.RawPad { id: 1, family: .Xbox }
    let down = pad.RawPad { state: pad.PadState { buttons: pad.Buttons.of([.South]) }, ..up }
    provide { pad.Scripted([[up], [down], [down]]) } {
        let hub = pad.Hub.new(pad.Tuning {})
        let shots: u64 = 0
        for i in 0..3 {
            hub.update(i * 16)
            if hub.active() is .Some(p) && p.pressed(.South) { shots += 1 }
        }
        assert shots == 1
    }
}
```

`pad.Script.rumbles()` returns the rumble requests, and `pad.Script.polls()` how often pads were read.

## API

Package `pad`:

| Item | What it does |
|---|---|
| `Hub.new(tuning)` | Holds every pad. `hub.tuning` can change at any time |
| `hub.update(now_ms)` | Reads all pads. Call it once a frame. Needs `pad.Source` |
| `hub.pads()`, `hub.find(id)` | Connected pads, in the order they connected |
| `hub.active()` | The pad used last. Drift inside the deadzone does not count as use |
| `hub.events()` | `.Connected { id }` and `.Disconnected { id }` from the latest update |
| `hub.rumble(id, strong, weak, ms, now_ms)` | Runs the motors at 0 to 1, and stops them on time while `update` is called |
| `Pad` | `id`, `family`, `can_rumble`, `state` (tuned), `raw` (as read) |
| `p.is_down(b)`, `p.pressed(b)`, `p.released(b)` | Held; went down this frame; came up this frame |
| `p.just_pressed()`, `p.just_released()` | The same as sets |
| `p.label(b)` | What is printed on the button: "A", "Cross" |
| `PadState` | `left`, `right`, `left_trigger`, `right_trigger`, `buttons` |
| `Stick`, `Button`, `Buttons`, `ALL_BUTTONS` | Plain values. `y` grows upward |
| `Tuning` | Deadzones, curves, and the trigger press and release points |
| `Curve` | `.Linear`, `.Squared`, `.Cubed`, `.Expo { amount }` |
| `shape_stick(stick, inner, outer, curve)` | Radial deadzone and curve on their own |
| `Family` | `.Xbox`, `.PlayStation`, `.SwitchPro`, `.Other`; `Family.from_name(text)`, `family.label(b)` |
| `Source`, `RawPad` | The service a backend implements |
| `Scripted(frames)`, `Script`, `RumbleCall` | The scripted backend and what it recorded |

Package `pad.native`:

| Item | What it does |
|---|---|
| `Live` | The `pad.Source` for real pads |
| `System` | The system services `Live` needs. Provide both |
| `pump()` | macOS: delivers controller events in a program without an event loop |
| `read_in_background(on)` | macOS: keeps reading while another program is in front |

Buttons are named by position. `.South` is A on Xbox, Cross on PlayStation and B on Switch Pro; `label` gives the right name.

## Limits

- Pads are polled, so a press and release between two updates is missed.
- macOS: a pad appears or disappears within 15 updates, about a quarter of a second at 60 a second. Asking every frame would allocate every frame.
- Windows: an empty slot is looked at every 60 updates, because asking for a missing pad is slow.
- Windows: XInput has at most four pads, no product names and no logo button. It reports every pad as an Xbox pad.
- `update` makes no Blood heap allocation once the pads are known, which a test checks. Allocation inside Apple's or Microsoft's code is not measured.
- Starting a rumble on macOS does allocate, and the first one may take a few milliseconds while the engine starts.
- No motion sensors, touchpad, light bar, adaptive triggers or battery level.

### PlayStation and Switch pads on Windows

XInput does not see them unless a tool such as Steam Input presents them as Xbox pads. Two Microsoft libraries could be added behind the same `pad.Source`:

- **Windows.Gaming.Input** is part of Windows 10 and later. Its `RawGameController` lists any game controller, with vendor and product numbers, but unknown pads arrive as numbered buttons and axes that need a mapping for each model.
- **GameInput** is Microsoft's newer COM library for all input devices. It may need a redistributable installed.

Both are COM or WinRT, which Blood can call with `@indirect` functions and no C.

## Work on it

```sh
blood check
blood test
blood lint
```

[CONTRIBUTING.md](CONTRIBUTING.md) says what CI checks and what to run yourself. [AGENTS.md](AGENTS.md) has the layout and the traps.

## Licence and credits

[MIT](LICENSE), the same licence as Blood. Built with the [Blood](https://github.com/anomalyco/blood) toolchain and standard library by Anomaly; see [THIRD-PARTY.md](THIRD-PARTY.md).
