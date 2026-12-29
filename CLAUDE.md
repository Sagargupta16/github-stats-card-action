# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Composite GitHub Action that renders a self-hosted, animated GitHub stats card (one SVG) into the caller's repo, so a profile README never depends on a hosted widget. Published as `Sagargupta16/github-stats-card-action@v1`, Marketplace name "Self-hosted GitHub Stats Card" (the `github-stats-card` slug was taken).

`main` is at 1.4.0, but `v1` and the latest release are 1.3.0 (checked 2026-12-29), so `@v1` does not have `style` or `layout: phone` yet.

## Run and check

```
uvx ruff@0.17.1 check .
uv run --no-project --with pytest==9.1.1 pytest -v
python scripts/render_examples.py --check    # exit 1 if a committed example is stale
```

Render a real card with `GITHUB_TOKEN=$(gh auth token) INPUT_USERNAME=Sagargupta16 INPUT_OUTPUT=<path>.svg python github_stats_card.py`, the token set inline and never echoed. Without `INPUT_OUTPUT` it writes `assets/github-stats.svg`.

`python scripts/render_examples.py` rewrites the README preview and gallery from `examples/stats-snapshot.json`; `--refresh Sagargupta16` (needs `GITHUB_TOKEN`) fetches a new snapshot first. After a refresh, update the fetch date under the preview in `README.md`, rerun `python scripts/measure.py` (`--live Sagargupta16` for the request count) and copy the table into the README "Measured" section. `uv run scripts/screenshot_phone.py` regenerates `docs/phone-wide-vs-compact.webp` with the installed Chrome.

To check a render: `python ../svg-forge/skills/animated-svg/scripts/validate_svg.py <file> --strict-contrast --theme dark` (`--theme light` for the light presets) must report 0 errors.

## Not visible in the code

- A release is: tag `vX.Y.Z` on the merge commit, move `v1` to the same commit, publish the GitHub release, then copy `github_stats_card.py` into `Sagargupta16/Sagargupta16/scripts/vendor/` and record the revision in its README. The profile imports that copy (no `uses:`), so a release reaches it only when copied.
- The ruff and pytest versions are pinned inline in `ci.yml` because Renovate does not read `run:` text; bump them by hand. There is no `ruff.toml` on purpose.
- CI's `action` job is the only one that loads `action.yml`; lint and test stay green with a broken input or output mapping.
- The README's inputs and outputs tables must match `action.yml`.

## Gotchas

- Adding an input touches three places: `inputs` in `action.yml`, the `env` block of the `card` step (`INPUT_<NAME>`, hyphens become underscores) and `read_input("<NAME>")`. The token is the exception: it arrives as `GITHUB_TOKEN`.
- A composite output needs `value: ${{ steps.card.outputs.<name> }}` plus `id: card` on the step; a description alone resolves to an empty string.
- Every `style: classic` theme and layout stays byte-identical to 1.3.0, so a change to a shared helper (`card_head`, `tile`, `calendar_cells`, `language_block`) must keep that. The flat style has its own helpers and shares only the color functions.
- `LAYOUTS` stays the classic pair (`wide`, `compact`) because the classic tests parametrize over it; `phone` exists only in the flat style.
- The default accent is a special case on purpose: `deep_shade("#60a5fa")` returns the hand-picked `#2563eb`.
- Keep calendar levels solid: translucent fills fail contrast.
- Theme borders and empty-day fills are rgba tints on purpose: svg-forge's validator holds a solid stroke to 3:1, and these are decorative.
- Flat entrances are poster-safe: they hold the start value from 0 s and the element's own attributes are the finished frame. Never use `opacity="0"` with a `begin` delay there.
- Text floors: 10.5 px on the wide card, 9 px on compact (10.5 px title), 11.5 px on the phone card. At 10.5 px a label takes about 7.5 px per character, so a wide tile fits 17 and the streak panel 18.
- `privacy:PUBLIC` on the repository query keeps stars and languages the same whichever token runs it. Do not drop it.
- A mistyped username keeps the old card with a warning instead of failing the run.
- The SVG is written with `newline="\n"` so a run on Windows does not produce CRLF.
- No shebang on purpose: a shebang without mode 100755 in git fails ruff's `EXE001`.

## Rules here

- Keep the script stdlib-only: `action.yml` has no install step, so a third-party import breaks every consumer.
- The SVG stays self-contained (no scripts, external fonts or images; CSS and SMIL only), keeps `role="img"` and `aria-label`, and passes every user- or API-supplied string through `html.escape`.
- Text meets `TEXT_MIN` (4.5:1) and cells and swatches meet `GRAPHIC_MIN` (3:1) on every theme's own background; route any new user- or API-supplied color through `ensure_contrast`.
- `fetch` checks `ALLOWED_HOSTS` before `urlopen`; keep the check and the `# nosec B310` on that line.
