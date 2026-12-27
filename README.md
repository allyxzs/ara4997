# Accessible Design Chronicler · ARA 4997

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4997/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4997/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Accessible Design Chronicler logo">

**accessible design chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

accessible design chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the workshop log while it is warm: what fit, what warped, and the note you will thank yourself for at the next build.
- Accessible design is good design measured: contrast you can read, targets you can hit, steps you can avoid, tested with the people who will use it.
- Progress is information, not pressure: a slower workshop week is data for the plan, and curing time and rest for hands and eyes come before speed to delivery.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, floor plans, home photos or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:49970> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (accessible details)** = `42.0`
- **Already recorded** = `10.5`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `10.0`

Outputs:

- **Still to record**: `31.5`
- **Needed per week**: `3.15`
- **Projected recorded**: `40.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4997 demo
Accessible Design Chronicler
{"agent": "ara4997", "name": "Accessible Design Chronicler", "inputs": [42.0, 10.5, 3.0, 10.0], "result": [31.5, 3.15, 40.5, 25.0]}
$ ./bin/ara4997 calculate 42.0 10.5 3.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4997","port":49970}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your floor plans and home photos never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and floor plans and home photos stay on this device only. Respect design copyright; use commercial plans under their licence. Structural, electrical and gas work belongs to licensed professionals. Accessible design is good design measured: contrast you can read, targets you can hit, steps you can avoid, tested with the people who will use it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (49xx · Design, Objects & Interiors).
