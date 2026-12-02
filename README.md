# Liquid Glass Studio

An optional, single-file browser tool for tuning the liquid-glass materials used by the [iOS UI Skill](https://github.com/invisible51644/ios-ui-skill).

Adjust refraction, dispersion, blur, edge treatment, tint, shape, and motion; compare presets side by side; read live optical diagnostics; and export the resulting values. It runs entirely in the browser.

**Live demo:** https://invisible51644.github.io/liquid-glass-studio/

> This tool is not required to use the Skill and is not part of the skill archive. It is a separate, optional companion.

## Run it

Open the live demo above, or download `index.html` and open it in a WebGL-capable browser. There is no build step, server, package manager, or network request.

## Language

The interface opens in Simplified Chinese or English based on the browser language. The globe control in the title bar switches language at any time; the choice is stored in `localStorage` and restored on the next visit.

Switching language only re-labels the interface. It does not reset parameters, presets, the current scene, the A/B split, zoom, or any interaction state. Internal parameter IDs, JSON fields, code variables, DOM IDs, CSS classes, event names, and asset paths are never translated.

## What you can tune

- **Material** — refraction offset, IOR, edge width, edge softness, centre magnification, blur, tint, saturation, and highlight strength.
- **Shape** — circles, capsules, bars, and continuous-curvature cards, with live geometry readouts.
- **Motion** — press response and switch timing, with an A/B comparison against the Skill's defaults.
- **Diagnostics** — WebGL frame cost, contrast checks, and sampling precision shown next to the preview.

The interface is in Simplified Chinese. This README is in English.

## Source availability

The page is intentionally self-contained: its CSS and JavaScript are embedded in `index.html` and can be read with the browser's page-source viewer. The development workspace used to build it — source modules, build scripts, and verification screenshots — is not part of this repository.

## Requirements

- A browser with WebGL 1. Desktop Chrome, Safari, Firefox, and Edge are the intended targets; mobile layouts are not the focus.
- No account, installation, or network access.

## Related

- [iOS UI Skill](https://github.com/invisible51644/ios-ui-skill) — the Agent Skill this tool previews.
- Studio version: v2.1.0. It targets Skill v3.3.0-candidate; the runtime assets are byte-identical to v3.2.0-candidate.

## Licence

MIT — see [LICENSE](LICENSE). Third-party components embedded in the page are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Apple, iOS, and iPadOS are trademarks of Apple Inc. This project is not affiliated with or endorsed by Apple.
