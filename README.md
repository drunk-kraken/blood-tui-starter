# blood-tui-starter (unofficial)

**by The Drunk Kraken**

A small terminal UI starter for [Blood](https://github.com/anomalyco/blood), built on Blood's first-party `tui` package. It shows a task list you move through with the keyboard, with headless tests that need no terminal. People are building terminal apps in Blood, from mail clients to system monitors ([example on X](https://x.com/tedmartin/status/2137376676191547848)); this is a tested base to start from.

> **Unofficial. Not affiliated with Anomaly or the Blood team.** Tested with Blood v0.0.25 on Linux x86-64.

## Run

```sh
git clone https://github.com/drunk-kraken/blood-tui-starter
cd blood-tui-starter
blood test     # headless, no terminal needed
blood run      # needs a terminal on macOS or Linux
```

Keys: `j` / Down and `k` / Up move the selection, `Space` toggles done, `q` quits.

```
 Tasks
 > [x] Install Blood
   [ ] Build a TUI
   [ ] Ship it

 2 left   j/k move   Space toggle   q quit
```

## How it is put together

- `State` holds the tasks and the selected row. `draw` describes the whole screen from the state.
- `on_key` handles keys with `tui.matches_chord(tui.chord(...), ev)` and changes the state.
- `update` handles messages (`Msg`). It is where button presses or background tasks would arrive.
- `main` provides the host layers the terminal needs and calls `tui.run`.
- Tests use `tui.TestApp`, which draws into memory, so `blood test` checks the screen text without a terminal.

The dependency setup is in `package.blood`: `tui` and its `terminal` package need `.Env` and FFI, which is why the manifest has `ffi: Ffi {}` and the grant.

## Make it yours

1. Change `Task` and `start()` to your data.
2. Change `draw` to lay out your screen (`v.col`, `v.row`, `v.text`, `v.button`; see the [`tui` README](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/tui/README.md)).
3. Add keys in `on_key`.
4. Add a test that draws with `tui.TestApp` and checks `app.contains(...)`.

## Tested

- `blood test`: 3 tests passed. `blood lint`: 0 findings. `blood build`: ok.
- Ran the binary in a pseudo terminal: the list rendered, `j` moved the selection to "Build a TUI", `Space` marked it done, and `q` quit with exit code 0.

## More Blood loot

- [Awesome Blood (unofficial)](https://github.com/drunk-kraken/awesome-blood): curated Blood resources, free tested examples, AGENTS.md Lite and a docs MCP server.
- [Blood by Example](https://drunk-kraken.github.io/blood-by-example/): tested examples and tutorials.
- Ready-made projects, including a CLI app and an HTTP service: [Blood Starter Templates](https://whop.com/checkout/plan_LVd5EaOacVzd5) (unofficial, paid).

## License

MIT, copyright The Drunk Kraken. See [LICENSE](LICENSE).

**Unofficial. Not affiliated with Anomaly or the Blood team.**
