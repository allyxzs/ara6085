# Urban History & Heritage Curator · ARA 6085

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6085/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6085/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban History & Heritage Curator logo">

**Collection of postcards and old maps.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Collection of postcards and old maps. The demo is offline and deterministic: same input, same output, every time.

- Catalog front and back: postmarks, handwriting and stamps often date a card better than the image.
- Store flat, dry and away from direct light; handle old paper by its edges.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60850> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Postcards & maps to catalog** = `120.0`
- **Already cataloged** = `45.0`
- **Cataloged per week** = `5.0`
- **Weeks of curation** = `10.0`

Outputs:

- **Still to catalog**: `75.0`
- **Needed per week**: `7.5`
- **Projected cataloged**: `95.0`
- **Progress so far (%)**: `37.5`

```console
$ ./bin/ara6085 demo
Urban History & Heritage Curator
{"agent": "ara6085", "name": "Urban History & Heritage Curator", "inputs": [120.0, 45.0, 5.0, 10.0], "result": [75.0, 7.5, 95.0, 37.5]}
$ ./bin/ara6085 calculate 120.0 45.0 5.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6085","port":60850}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Respect heritage sites, local rules and permits; in a crowd or any emergency, follow local authorities and call the emergency services. Store flat, dry and away from direct light; handle old paper by its edges.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
