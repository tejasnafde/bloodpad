# Contributing

Bug reports, small fixes and reports from real controllers are welcome. For a bigger change, open an issue first.

You need exactly Blood 0.0.23, which `workspace.blood` pins, and Clang 16 or later.

```sh
blood check
blood lint
blood test
blood build padprint.main -o out/padprint
out/padprint --demo --frames 70    # a scripted pad
out/padprint --frames 30           # real pads, and it works with none
```

## What CI proves

On `windows-2025`, for every pull request: `blood check` and `blood test` pass, both examples build, and `padprint` runs without a controller and with the scripted one. It does not run on macOS, does not run `blood lint`, and has no controller. So run the commands above yourself, and say in the pull request which system and which controller you tried.

## Rules

- `lib/pad` stays free of FFI and system access. Backends live in `lib/pad-native`, behind `pad.Source`.
- `examples/minimal` and the example in the README are the same. Change both.
- Write in the README what was tried with a real controller and what was not.
- Plain words, no em dashes, no emoji. A doc comment on every public item.
- Merge, never rebase.

[AGENTS.md](AGENTS.md) has the layout and the traps in the system libraries and in Blood. It is worth reading for people too. Report security problems as [SECURITY.md](SECURITY.md) says.
