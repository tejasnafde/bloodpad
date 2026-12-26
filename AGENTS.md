# bloodpad: notes for coding agents

Game controller input for Blood 0.0.23. Read `README.md` for the API. Blood is probably not in your training data: run `blood guide overview`, `blood guide ffi` and `blood guide traps`, and trust the compiler.

## Commands

```sh
blood check && blood lint && blood test
blood build padprint.main -o out/padprint
out/padprint --demo --frames 70    # scripted pad
out/padprint --frames 30           # real pads, works with none
```

Pass a pipe's status on (`setopt pipefail`) before `&& git commit`, or a failing test gets committed. CI is `.github/workflows/ci.yml` on `windows-2025`.

## Layout

| Folder | What it holds |
|---|---|
| `lib/pad` | State, tuning, families, `Hub`, the `Source` service, the scripted source. No FFI: keep it that way |
| `lib/pad-native` | `mac_sys.blood` declares Apple's calls; `mac.blood` reads pads; `mac_haptics.blood` is rumble; `win.blood` is XInput; `live.blood` joins them |
| `examples/padprint` | The live printer |
| `examples/minimal` | The README example. Change both together |

To add a backend, write a layer for `pad.Source`. `poll` must clear `out` first, keep an `id` stable while a pad stays connected, and not allocate in a steady frame.

## Rules

- No em dashes and no emoji. Plain words. Doc comments on every public item.
- Commit messages are plain sentences. Merge, never rebase.
- Say in the README what was tried with a real controller and what was not.

## Traps in GameController, CoreHaptics and XInput

- macOS sends controller events through the main run loop. Without an event loop or `pump()`, no pad appears.
- macOS sends nothing to a program that is not in front unless `shouldMonitorBackgroundEvents` is on. A console program is never in front.
- `[GCController controllers]` makes a new array, so it is asked every 15 polls. The input elements are looked up once per pad.
- `[GCController controllerWithExtendedGamepad]` makes a controller in memory whose elements can be set. The tests use it in place of hardware. It never appears in `controllers`.
- `XInputGetState` on an empty slot is slow. Do not ask every frame.
- XInput motors run until they are told to stop.

## Traps in Blood 0.0.23

- A layer that needs `std.Unsafe` cannot be provided in `main` or a test. The error talks about a "non-entry function". That is why `constant` reads Apple's constants through `memcpy` and not `Ptr.read`.
- A `priv fn T.method` can be called only in its own file. Use a `priv fn` without a type to share within the package.
- A layer's `let` needs a written type, and its value must be one simple call. Build state in a helper.
- `@target(os: ...)` goes on foreign services and tests, not on plain functions. Branch on `std.os.target() is .MacOs` directly, so the other system's calls are cut.
- Closures that capture cannot be stored in a `let`.
- A trailing closure in an `if` condition needs parentheses.
- There are no byte literals such as `b'q'`.
- List every selector, class and symbol in `ffi.symbols`.
