# Liquid Glass Studio

An optional, single-file WebGL workbench for tuning the glass materials used by the [iOS UI Skill](https://github.com/invisible51644/ios-ui-skill). Adjust refraction, dispersion, clarity, continuous curvature, and motion; compare presets; inspect diagnostics; and export values with source mappings.

**Live Studio:** https://invisible51644.github.io/liquid-glass-studio/

**Product page:** https://invisible51644.github.io/liquid-glass-studio/landing/ (source: [landing/index.html](landing/index.html); see [preview screenshots and verification](landing/README.md))

Studio is a separate, optional companion. It is not required to use the Skill and is not included in the Skill archive.

## Posters

Two sets, Chinese and English, each in a 1200×1600 portrait and a 1200×630 share card. Rendered from [posters/poster.html](posters/poster.html) with the real Studio screenshots in `assets/shots/`.

| Chinese | English |
| --- | --- |
| [![中文竖版](posters/out/poster-zh-portrait.png)](posters/out/poster-zh-portrait.png) | [![English portrait](posters/out/poster-en-portrait.png)](posters/out/poster-en-portrait.png) |
| [![中文分享卡](posters/out/poster-zh-card.png)](posters/out/poster-zh-card.png) | [![English share card](posters/out/poster-en-card.png)](posters/out/poster-en-card.png) |

## Run it

Open `index.html` in a WebGL-capable browser. No build step, server, package manager, account, or network access is required. The Studio embeds its CSS, JavaScript, icons, and rendering engine.

For the product page, keep `landing/`, `assets/`, `index.html`, and the licence/documentation files together. Open `landing/index.html` directly; its screenshots use relative paths into `assets/shots/`. It uses system fonts and embedded code, with no CDN or remote font requests. Skill and GitHub links require a connection when followed.

## Language and local settings

The Studio opens in Simplified Chinese or English based on the browser language. The globe control switches language; the choice and custom presets are stored in `localStorage`. Switching language preserves parameters, presets, scene, A/B, zoom, and interaction state. Internal IDs, JSON fields, variables, and asset paths stay unchanged.

If browser storage is blocked or full, a visible three-second status banner explains the failure. Current session changes remain usable, but may be lost on refresh; export JSON as a backup. Unreadable preset JSON also produces a visible message and falls back to the built-in presets.

## What you can tune

- **Material** — refraction, IOR, optical edge width, clarity, blur, tint, saturation, dispersion, highlights, and shadows.
- **Shape** — circles, capsules, bars, continuous-curvature cards, and nesting, with live geometry readouts.
- **Motion** — press response, switch springs, and collapsible navigation, with replay and A/B comparison.
- **Diagnostics** — WebGL frame cost, contrast checks, and sampling precision next to the preview. Readouts describe the current scene, not universal accessibility or performance certification.

## 调参 → 导出 → 应用到 Skill

以下用一组可复现的修改演示完整流程。Studio 中调参只改变预览；保存预设或导出 JSON 都不会自动改写 Skill 文件。

1. 打开 Studio，切到中文，加载「Skill v3.2 默认基准」。在「材质」中将「折射偏移幅度」从 `16.5` 改为 `20 px`，将「折射率 (IOR)」从 `1.54` 改为 `1.60`。
2. 在「形体」中将「圆角半径」从 `28` 改为 `32 px`。在「动效」中将「开关位移刚度」从 `330` 改为 `380`。可打开参数搜索；这些数值分别对应 `refractPx`、`ior`、`shapeRadius`、`switchXStiffness`。
3. 将默认预设「设为 A」，打开「A/B 对比」，对照默认与当前值；分别检查浅色、深色场景。保存当前参数为自定义预设，例如「Glass / 20px」。
4. 点「导出」。在「JSON 配置导入 / 导出」下载 JSON，作为备份或供 Studio 再导入。在「Codex 修改建议」下载 Markdown，查看每个变更对应的文件、变量、默认值、目标值及改动类型。
5. 将 Markdown 交给代码 Agent，并指定你实际使用的 Skill 目录。核对路径与代码分支后修改项目，再运行该 Skill 仓库已有的验证脚本和实际组件预览。

第 4 步的 JSON 导入也支持只含目标值的配置；下面四项会覆盖默认值，其余项回到基线。完整导出还包含时间、基线、变更数和代码映射：

```json
{
  "values": {
    "refractPx": 20,
    "ior": 1.6,
    "shapeRadius": 32,
    "switchXStiffness": 380
  }
}
```

应用时按导出的 `status` 判断工作量：

| 类型 | 如何应用 | 本例与其它典型参数 |
| --- | --- | --- |
| `supported` / 原生支持 | 优先使用已有选项或 CSS；没有相应调用入口的值仍需修改源码。并不意味着可把 Studio JSON 直接交给引擎。 | `shapeRadius` 可通过 `IOSShapes.bind(el, { radius: 32 })` 传入；`shapePower`、`nestedInset` 等有对应几何选项；尺寸与列表行数由宿主 CSS/DOM 决定。`refractPx` 本例需调整 `references/liquid-glass.js` 中 `u_refractPx` 的目标分支。阴影参数修改 `references/assets/ios-ui-kit.css`。 |
| `adapted` / 引擎适配 | **必须改 Skill 源码常量或新增公开选项**。 | `ior` 要同步修改折射 shader 与圆角查表中的 `1.54`；`switchXStiffness` 修改 `references/assets/ios-liquid-switch.js` 的弹簧创建与重设位置。`bezelRatio`、`profilePower`、`blurStep`、按压阻尼与滚动弹簧等也属于这一类。 |
| `experimental` / 实验参数 | **必须实现或移植新的引擎支持，不能只换数字**。 | `magnification` 需要采样缩放 uniform；`cornerSmoothing` 需要新的形体分支；`springMass` 需要质量项。逐项以导出的说明为准。 |

可直接交给 Agent 的指令示例：

```text
将随附的 liquid-glass-codex-patch.md 应用到我项目中的 iOS UI Skill。
先把导出路径中的 ios-ui-v3.2.0-candidate/ 映射到实际 Skill 根目录。
将普通 rounded/continuous 的 refractPx 设为 20、IOR 设为 1.60，
通过几何选项设置 radius=32，将开关位移弹簧刚度设为 380。
按变量与分支定位代码，不依赖旧行号；保留 circle、switch-crystal、
menu sceneRoot 的独立默认值，以及 reduced-motion/transparency 降级。
完成后运行该 Skill 现有的数学与浏览器检查，并复查真实组件。
```

导出的源码行号属于 v3.2 基线，仅用于定位。以实际文件的变量名、选项及分支为准；不同组件有独立默认值，避免全局替换同一个数字。

## Versions: v3.3 target, v3.2 export paths

Studio **v2.1.0** targets **Skill v3.3.0-candidate**. Its embedded runtime baseline is byte-identical to the corresponding **v3.2.0-candidate** assets *before Studio's parameterization*. This is why the built-in baseline names, `skillBaseline` JSON field, Markdown paths such as `ios-ui-v3.2.0-candidate/references/liquid-glass.js`, and source line references retain v3.2.

The v3.2 prefix identifies the code baseline used to produce the mappings; it does not mean that you need a separate v3.2 installation. For a v3.3 checkout, map that prefix to your actual Skill root, then locate each variable and verify its surrounding branch. The Studio preview contains adaptations and experimental options; those additions are not automatically present in either upstream version.

## Source and requirements

CSS and JavaScript are embedded in `index.html` and `landing/index.html`. Existing Studio screenshots live in `assets/shots/`; landing-page verification captures and their provenance are documented in [landing/README.md](landing/README.md). There is no source-module build pipeline in this repository.

Studio requires WebGL 1. Desktop Chrome, Safari, Firefox, and Edge are intended targets. The landing page has responsive layouts and a static visual fallback when WebGL is unavailable. Its motion follows `prefers-reduced-motion`. Mobile Studio layout is available, but physical-device acceptance remains separate from viewport emulation.

## 发布验收清单

实际执行的检查与截图见 [landing/README.md](landing/README.md)。

- [x] Chromium 本地离线打开、WebGL 渲染与四档响应式检查；截图已实际查看。
- [x] 预设名称 / 描述注入回归；存储读取、损坏数据及写入超额错误均有可见提示，3 秒后消失。
- [x] 预设保存与刷新恢复、中英切换保持参数、A/B 与三实验室切换、JSON 示例往返及两种文件实际下载。
- [x] `prefers-reduced-motion` 与无 WebGL 静态降级；全部内嵌脚本语法解析。
- [ ] **待验收：Safari 真机、Firefox、WebGL 上下文丢失与恢复。**
- [ ] 待验收：在实际 Skill 项目应用源码修改后运行其回归测试。

## Licence

MIT — see [LICENSE](LICENSE). Embedded third-party components are credited in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Apple, iOS, and iPadOS are trademarks of Apple Inc. This project is not affiliated with or endorsed by Apple.
