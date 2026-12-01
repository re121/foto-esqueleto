# foto-esqueleto 💀📷

**One skeleton, many photo tools.** A tiny template for building single-file photo apps
that run offline in the browser and never upload your pictures.

Built for **Kiroween 2026 — Skeleton Crew**.

## Live demo

| | |
|---|---|
| **Landing page** | <https://effortless-brigadeiros-f6dfce.netlify.app> |
| **Enfoque** | <https://effortless-brigadeiros-f6dfce.netlify.app/enfoque.html> |
| **Kontaktbogen** | <https://effortless-brigadeiros-f6dfce.netlify.app/hoja-de-contactos.html> |
| **Valores** | <https://effortless-brigadeiros-f6dfce.netlify.app/valores.html> |



| App | What it does | Inputs |
|---|---|---|
| **Enfoque** (`dist/enfoque.html`) | Focus peaking for macro photography: the sharpest edges light up in colour. | Camera or photo |
| **Kontaktbogen** (`dist/hoja-de-contactos.html`) | Many photos → one printable contact sheet or postcard (A6, A4, square). | Many photos |
| **Valores** (`dist/valores.html`) | Tonal analysis for painters: value scale, Notan, squint blur, Ansel Adams zone map, colour temperature, grid overlay, and an eyedropper. | Photo |

All three are built from the same `skeleton/` — an app is just a config and a `render()` function.

## Make your own app

1. Copy `apps/_vorlage` to `apps/my-app`.
2. Change `id`, `title`, `controls` and `render()`.
3. Run `~/.local/node/bin/node build.mjs` → `dist/my-app.html`.

## Why

I photograph tropical orchids in the greenhouses of the Botanical Garden Basel (project
*ORCHIDACEAE*). I kept writing small single-purpose tools — focus checking, background removal,
contact sheets — and each time rewrote the same file handling, sliders and export.
This skeleton is that common part, extracted.

**Pre-existing code:** Enfoque is based on an earlier focus-peaking tool I wrote in 2025; it was rebuilt on the new skeleton during the hackathon. All other code was written after Oct 30, 2026.

## How Kiro was used

See `.kiro/` — steering (product, tech, structure), the spec (requirements, design, tasks) and hooks.

## License

MIT
