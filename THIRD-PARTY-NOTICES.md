# Third-Party Notices — Liquid Glass Studio

The Studio in `index.html` embeds portions of the iOS UI Skill. The offline product page in `landing/index.html` contains the project's own rendering and interaction code and references local Studio screenshots. The project's own code is MIT-licensed; see [LICENSE](LICENSE).

If you redistribute `index.html`, keep the copyright and licence notices inside the embedded source and this document.

## 1. iOS UI Skill assets (MIT)

The page embeds modified copies of:

- `ios-shapes.js` — continuous-shape and concentric-nesting engine
- `ios-ui-kit.css` / `ios-ui-kit.js` — component styles and helpers
- liquid-glass rendering code derived from the iOS UI Skill's WebGL engine

Copyright (c) 2026 ios-ui contributors. MIT licence; the full text is in [LICENSE](LICENSE).

## 2. Lucide (ISC) and Feather (MIT) icon paths

The embedded component assets include an inline vector icon registry.

- Lucide — ISC License. Copyright (c) for portions of Lucide are held by Cole Bemis 2013-2022 as part of Feather (MIT). All other copyright (c) for Lucide are held by Lucide Contributors 2022. Upstream: https://github.com/lucide-icons/lucide
- Feather — MIT License. Upstream: https://github.com/feathericons/feather

The Lucide copyright and licence paragraph is retained in the embedded source. The upstream Lucide repository's root LICENSE was checked directly; GitHub's API reports `NOASSERTION` and was not used as evidence.

## 3. Liquid-glass references (MIT)

The glass rendering approach was informed by these MIT-licensed projects:

- https://github.com/gentpan/liquidglass — repository LICENSE verified as MIT.
- https://github.com/lucaperullo/simple-liquid-glass — repository LICENSE verified as MIT.
- https://github.com/ybouane/liquidglass — no standalone LICENSE file in the repository; MIT is declared in `package.json`, in the README License section, and in the npm registry metadata for every published version (1.0.0–1.0.3, maintainer `ybouane`). Checked 2026-12-02. This is the weakest evidence in the list, but three independent declarations agree.

The implementation is a rewrite, not a vendored copy; upstream repositories are credited as references in the embedded source headers.

## 4. Apple proprietary assets

This repository contains no Apple fonts, SF Symbols exports, or Apple design resources. "iOS", "iPadOS", "SF Symbols", and related names are used descriptively only. No affiliation or endorsement by Apple is implied.

## Change log

| Date | Note |
| --- | --- |
| 2026-12-02 | First version for the standalone Studio repository. Upstream licence evidence re-checked against repository files. |
