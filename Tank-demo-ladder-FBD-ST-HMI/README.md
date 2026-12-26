# demo

A [nautilus](https://github.com/joyautomation/nautilus) controller — IEC
61131-3 logic, run and shipped by the `naut` CLI. No Go in this
project: the logic is in the IEC files, the wiring is `nautilus.yaml`, and
nothing here needs a toolchain.

```sh
naut run        # scan loop + dashboard + tag API on http://localhost:8080
naut test       # acceptance tests, in virtual time
naut check      # compile (CI gate)
naut build      # emit ./demo — a self-contained controller binary
```

## What's here

| File | What it is |
| --- | --- |
| `nautilus.yaml` | the wiring: three tasks, tags by role, server, driver |
| `program.fbd` | control at 10 Hz — pump seal-in latch, heater PI, `TON` alarm delay |
| `sim.st` | the plant, simulated in Structured Text (delete it for real I/O) |
| `interlocks.ld` | the annunciator in ladder, on its own 200 ms task |
| `blocks.st` | a user `FUNCTION_BLOCK`, callable from any language |
| `demo_test.yaml` | acceptance tests, including the 10 s alarm delay |

Three tasks, three IEC languages, one tag store — the resource/task model
from the standard. Right-click `program.fbd` → *Open With → FBD Diagram*,
or `interlocks.ld` → *Ladder Diagram*: live values paint power flow while
the controller runs, and every gesture is a structural edit to the text.

## Going to real I/O

Delete the `sim` task from `nautilus.yaml` and change `LevelPct`/`TempC`
to `role: input`. The control program doesn't change — it reads the same
tags either way. Then point `driver:` at the field:

```yaml
driver:
  type: eip
  host: 192.168.1.10
  manifest: eip_manifest.yaml   # from `naut eip import`
```

## Tests

`naut test` runs every `*_test.yaml` here. The fixture comes from
`nautilus.yaml` itself, so a retuned gain or a renamed tag can't drift
away from what the tests verify. Assertions are tag matchers
(`{near: 72.0, tol: 0.5}`) or ST expressions
(`ABS(TempC - TempSP) < 0.5`) compiled by the same compiler as your logic
— put reusable ones in a library file as a `FUNCTION` returning `BOOL`.

Open the folder in VS Code with the **nautilus IEC 61131-3** extension for
diagnostics, the graphical FBD/ladder editors, live tag values, and
online edits against the running controller.

## Working with an AI assistant

`AGENTS.md` tells coding agents (Codex, Claude Code and the others that
read it) how this project is laid out, which IEC language fits which logic,
how to write ladder, FBD and SFC that draw as clean diagrams, and to run
`naut check` and `naut test` after every change. `CLAUDE.md` only points
Claude Code at it. Add your own plant's conventions to `AGENTS.md`.


When you need a custom field bus or richer simulation physics, that's the
Go SDK: `naut new --template sdk` (or `sdk-demo`) scaffolds it, and
the IEC logic here carries over unchanged.
