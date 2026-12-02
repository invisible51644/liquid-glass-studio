# Landing 预览与验收

直接打开 [index.html](index.html)。页面按「实时折射 Hero → 材质 / 形体 / 动效 → 深浅对照 → 工作台与四步导出流程 → CTA 与许可页脚」展开。代码和样式嵌在一个 HTML 中，截图相对引用 `../assets/shots/`。页脚的 GitHub 链接位已填入本仓库实际地址，Skill 按钮指向 iOS UI Skill。

## 预览 / Screenshots

以下文件均为 **2026-12-02 在 macOS 的 Ego Lite（Chromium 158.0.8127.89）实际打开本地 `file://` 页面后截取的 PNG**，不是设计稿或合成图。尺寸是 CSS 视口；设备比例设为 1。整页图的高度取决于内容，不能当作首屏高度。网页动画会影响截图的即时状态。

| 截图 | 视口 / 图片尺寸 | 内容 |
| --- | --- | --- |
| [1440 首屏](screenshots/hero-1440.png) | 1440 × 1000 | 实时 WebGL 玻璃、标题与双 CTA |
| [1024 首屏](screenshots/hero-1024.png) | 1024 × 900 | 中等桌面宽度 |
| [768 首屏](screenshots/hero-768.png) | 768 × 1024 | 平板宽度 |
| [390 首屏](screenshots/hero-390.png) | 390 × 844 | 手机宽度，标题、按钮、主视觉完整 |
| [1440 整页](screenshots/page-1440.png) | 1440 × 4992 | 全部段落与实际深浅截图 |
| [390 整页](screenshots/page-390.png) | 390 × 5657 | 手机单列布局 |
| [读取异常](screenshots/storage-read-error.png) | 488 × 677 | 损坏的预设 JSON 触发可见提示 |
| [写入异常](screenshots/storage-write-error.png) | 488 × 677 | 模拟 QuotaExceededError，提示导出备份 |

产品截图来源：

- `studio-full.png`、`studio-light.png`、`studio-dark.png` 是任务开始时已有的资源，保留原图；其中一些文件名中的 light/dark 并不代表当前画面主题。
- 原来的 `studio-wide-light.png` 与 `studio-wide-dark.png` 内容完全相同。本次已在当前 Studio 中切换实际的工作台外观和预览场景，重新拍摄为两张不同的 **1440 × 900** 截图。落地页对照区直接引用这两张文件。
- 深浅截图展示主题区别；Studio 内的 A/B 功能比较参考参数与当前参数，二者含义在页面上分别说明。

## 实际执行的检查

测试范围是本机 Chromium 和模拟视口，不代表所有浏览器或物理设备通过。

- [x] 本地 `file://` 打开 Studio 与 landing；landing 在浏览器网络离线模式下重载并逐图滚动，四个图片引用全部成功加载，资源记录中没有 HTTP(S) 请求。
- [x] 1440、1024、768、390 宽度均测得 `document.documentElement.scrollWidth === innerWidth`。390 × 844 的 Hero 底部约为 676 px；另查 390 × 780，仍完整落在首屏内。
- [x] Landing 的 WebGL shader 成功编译、链接并渲染；鼠标输入会改变画布像素。没有持续空转的动画循环，重绘由尺寸与指针变化触发。
- [x] 模拟 `prefers-reduced-motion: reduce`，入场内容可见、开关 transition 为 `0s`，鼠标移动不改变玻璃画布像素。点击与 Space 均可切换演示开关，滚动示例存在实际可滚动内容。
- [x] 模拟创建 WebGL 返回 `null`，静态示意与主按钮保持可见。这不等于验证上下文丢失与恢复。
- [x] Studio 加载存储中的 `<img onerror>` 名称与描述，以及保存包含 `<svg onload>` 的新名称；两个列表保持字面文本，无新增 `img` / `b` 元素，无事件执行。
- [x] 自定义预设真实写入 localStorage，刷新后可恢复；测试完成后恢复测试前的预设和语言存储值。
- [x] 用损坏 JSON、启动时拒绝访问 localStorage、写入时抛出 QuotaExceededError 分别检查提示；预设及语言写入失败后仍可使用当前会话，提示自动消失。通知有 `role="status"` 与 `aria-live="polite"`，屏幕阅读器朗读效果尚未实测。
- [x] README 四参数示例导入后产生 4 项变更，JSON 数值与 Markdown 文件映射一致；中文 / English 切换保持调参值。
- [x] 实际下载并读取 JSON、Markdown 文件；A/B 打开后显示 A 面板及其画布；材质、形体、动效三个实验室切换后均有预览。
- [x] 两个 HTML 的全部内嵌 JavaScript 通过 Node 语法解析；检查剩余动态 HTML 来源，用户可写入的预设名称 / 描述已改用 `textContent`；JSON 参数在进入预览前通过类型、范围或枚举校验。
- [x] 实际查看四个首屏和桌面 / 手机整页截图，检查文字、图片、CTA、深浅对照与导出流程的布局。
- [ ] **待验收：Safari 真机**，包括 iPhone / iPad 的触控与玻璃渲染。
- [ ] **待验收：Firefox** 的着色器、布局与存储行为。
- [ ] **待验收：WebGL 上下文丢失与恢复**，Studio 与 landing 均未进行此项测试。
- [ ] 待验收：上游 iOS UI Skill 源码应用与其回归测试。本仓库只验证预览、导入与导出，没有修改或运行上游 Skill。

复查时可在浏览器开发工具设置上述视口，检查横向滚动；在 Rendering 中启用减少动态效果；在离线模式重载本地页面。存储异常检查是在测试页面中临时替换存储方法 / getter 完成，未清空浏览器资料或其它站点存储。
