# Original Characters Planner · ARA 5030

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5030/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5030/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Original Characters Planner logo">

**Local original characters planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local original characters planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A deadline becomes a weekly number: pages or scenes left divided by studio weeks. Adjust the pace, never the rest day for hands, eyes and back.
- An original character is silhouette plus want: one readable shape, one desire that causes trouble, and a turn-around sheet before any merchandise dreams.
- Progress is information, not pressure: a slower drawing week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your pages, scenes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:50300> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned original characters** = `32.0`
- **Already done** = `8.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `7.0`

Outputs:

- **Still to do**: `24.0`
- **Needed per week**: `3.43`
- **Projected by the deadline**: `15.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5030 demo
Original Characters Planner
{"agent": "ara5030", "name": "Original Characters Planner", "inputs": [32.0, 8.0, 1.0, 7.0], "result": [24.0, 3.43, 15.0, 25.0]}
$ ./bin/ara5030 calculate 32.0 8.0 1.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5030","port":50300}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and protected works only in short credited excerpts, without redistribution only. Respect copyright: protected works only in short credited excerpts, without redistribution; draw and publish your own work or work you are licensed for. An original character is silhouette plus want: one readable shape, one desire that causes trouble, and a turn-around sheet before any merchandise dreams.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (50xx · Animation, Comics & Illustration).
