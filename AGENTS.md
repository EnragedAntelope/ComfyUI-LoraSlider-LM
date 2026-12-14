# AGENTS.md - ComfyUI-LoraSlider-LM

ComfyUI custom node "LoRA Slider (LoraManager)": one bipolar strength slider per LoRA,
output as a `LORA_STACK` for LoRA Manager's Lora Loader. Talks to LoRA Manager only
through its HTTP routes (see README). User-facing docs live in `README.md`.

## Current state

_Last verified: 2026-12-13_

- **Status:** working; no version number, no tags, no Registry publish (no `pyproject.toml`), no CI. `git log` is the version record.
- **Works:** picker (search, folder dropdown, select all) / text / Lora Pool import; per-row display name, drag or up/down reordering, lock, randomize, enable/disable all; node resizes to fit its rows; auto-fill of range and labels from LM's `usage_tips`, slider presets, or the LoRA description; "Save as preset" and "Re-apply presets"; `tools/slider_presets.py` to build presets with an LLM.
- **In progress:** nothing.
- **Known gaps:** the frontend widget has no automated test (only `web/strength_parser.js` does), so it is checked by hand: on 2026-12-08 text add with preset auto-fill, picker folder + search filtering, enable/disable all and node sizing were exercised in a live ComfyUI frontend (Playwright, unsaved graph); preset save was last exercised 2026-11-14 in a standalone harness only. The 2026-12-13 widget edits (clip strength reset, preset key replacement, exact-folder card match) were not exercised in a live frontend.
- **Deep docs:** `README.md`; `.claude/skills/slider-presets/SKILL.md` (LLM preset procedure).

## Test

```
python -m pytest -q
node --test tests/strength_parser.test.mjs
```

## Constraints

- LoRA Manager is someone else's project. Only call its read routes; never write to
  its data, its folders or its `*.metadata.json` files, and never import its code.
- `local/` is gitignored and holds generated presets for a personal library. Do not
  commit preset lists.
