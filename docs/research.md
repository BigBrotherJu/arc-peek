# Chromium Peek 扩展：技术调研与地基选型

- 版本：v0.1
- 调研日期：2026-12-21
- 状态：基于 GitHub 源码静态审查，尚未进行 macOS 实机测试
- 目标：为后续多个模型共同补充、交叉验证和最终选型提供一份可编辑的 Markdown 文档。

## 1. 用户需求与约束

用户希望使用 Chrome/Chromium 自带的垂直标签栏，并通过扩展补足类似 Peek 的临时网页预览能力，而不是长期维护 Chromium fork。

当前设备为 16 英寸 Intel Mac（AMD Radeon Pro 5500M）。对动画、视觉连续性和交互细节要求较高。实机观察：CRA 和 Crest 的 Peek 在放大时会短暂暴露底下的网页，再显示放大后的预览页；具体源码原因尚未确认。

### 必须满足

- 原生顶层网页渲染（优先真实 Chromium popup，不使用 iframe 作为主路径），保留登录状态、网页交互、导航历史。
- 支持触控板 pinch-to-zoom 缩放**网页内容**，不是缩放窗口或触发关闭。
- Shift+Click 打开 Peek；Escape 或点击外部关闭。
- 转正式 Tab 时尽可能迁移同一个 Tab，不重新加载网页。
- 打开、关闭、放大动画流畅，目标 60 FPS；尤其不能闪现底层页面。
- 支持 Intel macOS；可在普通 Chrome 上使用。
- 地基应小、容易维护，许可证清晰，优先 MIT 等允许发布衍生项目的许可证。

非目标：自研垂直标签栏、AI 总结、书签管理、分屏、搜索管理及其他无关功能。

## 2. 调研方法

通过 GitHub 仓库搜索、仓库元数据 API 和实际代码文件检查，区分真正的顶层原生窗口与 iframe 浮层。不能只根据项目名称或 README 中的 popup 一词判断。

重点检查：
1. 原生窗口是否使用 chrome.windows.create({type: 'popup', url: ...})。
2. 转正式 Tab 是否使用 chrome.tabs.move()，还是 chrome.tabs.create() + 关闭原窗口。
3. 是否记录原始 windowId、tabId，能否防止焦点/关闭事件竞争。
4. 是否有动画独立模块、截图、合成层或性能测试。
5. 许可证原文、维护活跃程度、代码复杂度及网站兼容性。

下列 Stars 与最后推送日期为本轮查询快照，不应当成未来实时数据。代码链接指向当时默认分支，行号可能随更新漂移。

## 3. 原生 Popup 候选

| 项目 | Stars | 最近推送 | 许可证 | Popup 转 Tab | 判断 |
|---|---:|---|---|---|---|
| [Peek Pop](https://github.com/u-Sir/peek-pop) | 428 | 2026-08-19 | MPL-2.0 | 新建 Tab 并关闭原窗口 | 用户较多，但代码复杂，迁移会重载 |
| [Open in Popup Window](https://github.com/emvaized/open-in-popup-window-extension) | 66 | 2026-11-02 | 自定义 MIT 式 | tabs.move | 现成功能最接近需求；适合个人 Patch |
| [Peek Preview](https://github.com/tomowang/peek-preview) | 24 | 2026-01-14 | MIT | 原生模式未发现 | WXT + TS/React，默认 iframe，亦有原生模式 |
| [PopMeUp](https://github.com/MohamedxSalah/PopMeUp) | 11 | 2025-07-07 | 未标注 | 未发现 | 原生窗口，功能很少 |
| [QuickPopup](https://github.com/chandan7004/QuickPopup) | 2 | 2026-11-11 | MIT | tabs.move，失败则新建 | 当前首选 |
| [PeekLink](https://github.com/sinaryorg/peek-link-chrome-extension) | 1 | 2026-10-23 | MIT | 关闭窗口后新建 Tab | 原生窗口，但全局移除安全响应头，不推荐 |
| [Open in Basic Window](https://github.com/rthaut/open-in-basic-window-browser-extension) | 1 | 2026-12-04 | GPL-3.0 | 未发现 | 右键打开原生窗口，有测试 |
| [Little Wing](https://github.com/octonato/little-wing) | 0 | 2026-11-10 | 未标注 | tabs.move | 原生窗口、较小，但授权不明确 |
| [Lychee](https://github.com/Ryan-the-hito/Lychee) | 0 | 2026-03-21 | GPL-3.0 | 新建 Tab | 原生 Popup 链式导航 |
| [little-helium](https://github.com/sleonia/little-helium) | 0 | 2026-10-26 | 未标注 | tabs.move + fallback | 面向 Helium/macOS 外部链接 |
| [little_helium](https://github.com/cmdurham/little_helium) | 0 | 2026-10-02 | 未标注 | tabs.move + fallback | 有 macOS 全屏窗口 workaround |
| [Eric's Arc for Chrome](https://github.com/ericmigi/erics-arc-for-chrome) | 0 | 2026-11-06 | 未标注 | tabs.move | 包含 Little Arc 模块与垂直 Tab 工作流 |

参考：所有项目的仓库链接均为主要来源；尚未安装逐个测试。未标注许可证不等于可自由复用。

## 4. iframe / 混合模式候选

| 项目 | Stars | 许可证 | 备注 |
|---|---:|---|---|
| [TabBoost](https://github.com/samzong/chrome-tabboost) | 83 | MIT | iframe Peek、分屏、多项额外功能 |
| [BerryPeek](https://github.com/Kain-90/BerryPeek) | 25 | MIT | iframe 浮层 |
| [Peek](https://github.com/lukabirac/peek) | 20 | MIT | Web Animations API、动画可参考 |
| [Link Previewer](https://github.com/Adam-Yung/link-previewer) | 6 | GPL-3.0 | 有性能追踪、测试与优化文档 |
| [Glimpser](https://github.com/ffainy/Glimpser) | 4 | GPL-3.0 | 多 iframe 预览 |
| [arc-like-peek](https://github.com/ekvedaras/arc-like-peek) | 0 | 未标注 | 弹簧动画、逐帧录屏研究 |
| [Arc Peek](https://github.com/cabbry-hq/arc-peek) | 0 | MIT | iframe 浮层、WAAPI、原生窗口 fallback |
| [Peekpane](https://github.com/suiyun08/peekpane) | 0 | MIT | Peek Preview fork，跨站 iframe 限制 |
| [Preview](https://github.com/hamzabellouch/preview-ex) | 3 | Apache-2.0 | iframe + sidebar |

iframe 的主要问题：跨站 Cookie、登录状态与存储分区、CSP/X-Frame-Options、网页自身的 frame-busting、转为正式 Tab 时无法直接迁移同一个 WebContents。移除安全响应头并不能完整解决这些差异，且可能降低浏览器安全性。因此不作为主渲染路径，但可以参考动画与测试工程。

## 5. 重点候选的源码证据

### 5.1 QuickPopup — 当前推荐的长期地基

仓库：https://github.com/chandan7004/QuickPopup

源文件（约 445 行核心 background.js）：
- https://github.com/chandan7004/QuickPopup/blob/main/background.js
- https://github.com/chandan7004/QuickPopup/blob/main/background.js#L15-L45 — 串行队列、会话状态注册表。
- https://github.com/chandan7004/QuickPopup/blob/main/background.js#L91-L130 — 解析原始窗口与 Tab，焦点回退。
- https://github.com/chandan7004/QuickPopup/blob/main/background.js#L132-L190 — 窗口几何、原生 Popup 创建。
- https://github.com/chandan7004/QuickPopup/blob/main/background.js#L222-L255 — promote()，先标记 promoted，再尝试迁移真实 Tab，失败时重开 URL。
- https://github.com/chandan7004/QuickPopup/blob/main/background.js#L361-L405 — 关闭与焦点变化事件。
- https://github.com/chandan7004/QuickPopup/blob/main/manifest.json — MV3。
- https://github.com/chandan7004/QuickPopup/blob/main/LICENSE — 标准 MIT，保留版权与许可证声明。

优点：原生窗口、运行状态保存、切换和关闭事件有一定竞争控制、无构建依赖、代码小、许可清晰。
不足：偏 Little Arc/搜索窗口，未实现 Shift+Click、背景遮罩、Peek 动画；没有广泛用户验证；需要重新设计自动关闭和动画交接。现有 promoted 标记值得借鉴，但不能证明没有 race condition。
判断：适合从其窗口管理模块出发，删减无关功能，独立实现 Peek 控制器。

### 5.2 Open in Popup Window — 当前个人使用最快的 Patch 地基

仓库：https://github.com/emvaized/open-in-popup-window-extension

- https://github.com/emvaized/open-in-popup-window-extension/blob/main/src/background.js#L624-L668 — 原生窗口创建、位置与背景遮罩通知。
- https://github.com/emvaized/open-in-popup-window-extension/blob/main/src/background.js#L279-L349 — 普通窗口重新获得焦点时自动关闭 Popup。
- https://github.com/emvaized/open-in-popup-window-extension/blob/main/src/background.js#L817-L859 — moveTabToRegularWindow()，尝试将原 Tab 移至最近使用的普通窗口。
- https://github.com/emvaized/open-in-popup-window-extension/blob/main/src/content.js#L286-L325 — 背景遮罩相关逻辑。
- https://github.com/emvaized/open-in-popup-window-extension/blob/main/LICENSE — 额外限制：发布衍生浏览器扩展或原生应用前需取得书面许可，不应将其当标准 MIT。

现有功能：Shift+Click、Escape、失焦自动关闭、背景变暗、Alt+Y（Mac Option+Y）转 Tab。代码约 background.js 932 行、content.js 345 行。
不足：迁移目标主要依据最近普通窗口，缺乏严格原始 Tab 绑定；窗口聚焦与自动关闭可能竞争；无专用快照动画系统。
判断：若只追求尽快个人使用，可先做 Patch；如果长期发布衍生产品，不建议未经许可复用。

### 5.3 Peek Pop — 社区规模最大

仓库：https://github.com/u-Sir/peek-pop

- https://github.com/u-Sir/peek-pop/blob/main/source_code/chromium/background.js#L430-L463 — sendPageBack，新建 Tab 再关闭 Popup。
- https://github.com/u-Sir/peek-pop/blob/main/source_code/chromium/background.js#L803-L848 — 原生窗口创建。
- https://github.com/u-Sir/peek-pop/blob/main/source_code/chromium/background.js#L1134-L1174 — 右键操作同样新建 Tab。
- https://github.com/u-Sir/peek-pop/blob/main/README.md — 原生窗口、macOS 全屏限制、早期实现致谢。
- https://chromewebstore.google.com/detail/peek-pop-link-preview/fjllepdpgikphekgbinhpdkalliiejdh — 商店抓取曾显示约 5,000 用户；非实时安装量。

核心 background 约 1,255 行、content 约 3,711 行。功能覆盖广，但迁移模式会丢失运行中的页面状态，维护成本较高。MPL-2.0 许可与早期代码来源需在公开发行前核查。

### 5.4 PeekLink — 不推荐直接安装

- https://github.com/sinaryorg/peek-link-chrome-extension/blob/main/background.js#L31-L68 — 动态网络规则对全局主框架和子框架移除多种安全响应头，包括 CSP、COOP 等。
- https://github.com/sinaryorg/peek-link-chrome-extension/blob/main/background.js#L140-L179 — 实际使用原生 Popup。
- https://github.com/sinaryorg/peek-link-chrome-extension/blob/main/background.js#L349-L358 — 新建正式 Tab 前调用关闭 Popup。
原生窗口不需要上述全局安全头修改。应避免这类设计。

### 5.5 动画参考（不是渲染地基）

[arc-like-peek](https://github.com/ekvedaras/arc-like-peek) 的 README 提及基于逐帧录屏分析调整弹簧动画。
- [choreography.ts](https://github.com/ekvedaras/arc-like-peek/blob/main/src/peek/choreography.ts)
- [motion-tokens.ts](https://github.com/ekvedaras/arc-like-peek/blob/main/src/peek/motion-tokens.ts)
- [spring.ts](https://github.com/ekvedaras/arc-like-peek/blob/main/src/peek/spring.ts)
- [animation-trace.ts](https://github.com/ekvedaras/arc-like-peek/blob/main/e2e/support/animation-trace.ts)

无明确许可证，宜研究工程方法而非复制代码。
另可参考 [lukabirac/peek 的 peek-host.js](https://github.com/lukabirac/peek/blob/main/src/content/peek-host.js) 与 [cabbry-hq/arc-peek 的 peek-view.ts](https://github.com/cabbry-hq/arc-peek/blob/main/entrypoints/content/peek-view.ts) 的 WAAPI 动画与交互管理。

## 6. 拟议架构：真实 Popup + 快照动画

目标是把真实窗口生命周期与动画生命周期解耦，避免逐帧调整窗口大小引起 IPC、网页反复 Layout/Paint，以及关窗/切 Tab 时底层网页闪现。

### 6.1 模块

- Content script：链接触发、页面遮罩、几何信息、操作按钮。
- Window manager：创建/追踪原生 popup，记录精确 originWindowId/originTabId/popupWindowId/popupTabId。
- Transition coordinator：显式状态机、去重、取消/回滚、焦点与关闭事件抑制。
- Snapshot/animation engine：截图、解码、合成层、动画与真实页面交接。
- Test harness：用可辨识颜色、表单、滚动位置和视频测试闪烁、状态保留和性能。

状态机：IDLE → OPENING → ACTIVE → PROMOTING 或 CLOSING → HANDOFF → IDLE。
禁止在多个事件处理器中各自随意关闭、聚焦与延时切换。所有转换须具备取消和超时回退机制。

### 6.2 放大到主窗口（拟议，尚未实证）

1. 捕获真实 Popup 当前网页快照；测量 Popup 客户区和原网页 viewport 几何。
2. 向原网页注入快照层和遮罩，将快照精确匹配原 Popup 位置。
3. 确保快照至少已准备完成，切换原窗口到前台；抑制自动关闭。
4. 在原网页内使用 WAAPI/CSS transform/opacity 执行约 200–300ms 的动画，避免每帧重设 native window bounds。
5. 迁移原 Tab 并尽可能提前准备目标布局；激活前避免过早显示目标 Tab。
6. 目标 Tab 完成视觉交接后移除快照。若需要，目标页自身也预置过渡层；不能假设旧页 DOM 能覆盖切换后的新 Tab。
7. 清理遮罩、锁、图片内存和会话状态。

重要：以上是设计假设。纯扩展的页面遮罩只能覆盖网页 viewport，不能覆盖 Chrome 整个 UI 或跨原生窗口拥有持续顶层合成面。不能保证浏览器焦点切换是原子的，也不能仅依赖 requestAnimationFrame 证明某帧已出现在屏幕。打开动画还需解决目标页面尚未生成快照时的占位/加载交接。如果出现无法消除的闪烁，考虑原生 macOS companion 负责短时顶层动画窗口，而不是盲目承诺纯扩展可解决。

### 6.3 API 约束与证据

- [Chrome tabs API](https://developer.chrome.com/docs/extensions/reference/api/tabs)：captureVisibleTab(windowId) 只捕获该窗口当前活动 Tab 的可见网页区域；需要 all_urls 或 activeTab 授权，最多每秒两次，不能录制 60 FPS 截图。
- [Chrome windows API](https://developer.chrome.com/docs/extensions/reference/api/windows)：可以 create/remove/update/focus/resize，但没有公开的窗口透明度或动画曲线控制。
- [Chrome tabs.move 文档](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-move)：文档仍描述 normal 窗口之间移动；QuickPopup 作者注明 Chrome 157 实测 Popup → normal 可用。需要用用户的 Chrome 版本验证，不能把作者说明当成独立测试。
- [Chromium tabs_api.cc](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/browser/extensions/api/tabs/tabs_api.cc)：TabsMoveFunction::MoveTab 的底层逻辑值得继续核查。

截图策略仅在用户主动触发动画时使用，内存中处理，不上传、不长期存储、不抓取无关网页。对受限页面、截图失败、快速连续操作需降级。

## 7. 验收与验证计划

先验证最关键的 API 和视觉交接，再决定是否 fork：

- [ ] Intel Mac 上确认 popup→normal 的 tabs.move 是否真正保留同一 tab ID、表单、滚动位置、视频、history。
- [ ] 真正的 pinch-to-zoom（macOS 触控板）可用，不改变主页面缩放。
- [ ] 在浅色/深色对比鲜明的测试页逐帧录制打开、关闭、放大，确认无底页闪现、白屏、阴影残留、浮层残留。
- [ ] 测量 captureVisibleTab、解码、GPU 合成、迁移和首次真实画面延迟，区分帧率与交互启动时延。
- [ ] 检查响应式布局跳变、Retina devicePixelRatio、Chrome 垂直标签栏位置、多显示器、全屏 Spaces、不同窗口大小与系统缩放。
- [ ] 测试快速重复 Shift+Click、Escape、切换 Tab、窗口关闭、导航、Service Worker 重启等。
- [ ] 对受限页面与截图错误有合理 fallback；保留实时网页且不丢失状态比动画更重要。

硬验收目标：60Hz 下视觉连续性稳定，不暴露底页；动画时长与曲线需在实机录屏中调整，不应为追求功能数量而降低标准。暂定 200–300ms 只是起点。

## 8. 当前结论

优先选 QuickPopup 的原生窗口状态管理作为长期地基；Open in Popup Window 是快速个人 Patch 的备选。Peek Pop 虽然社区最大，但转 Tab 的方式不符合优先保留运行状态的目标。iframe 项目可参考动画技术，不作为主预览架构。

这是**待验证的推荐**，不是已落地结果。若实机发现 QuickPopup 的迁移、焦点处理仍存在关键缺陷，重新评估自研小型原生窗口扩展、新候选或 macOS 辅助进程，不需要直接 fork Chromium。

## 9. 交给后续模型的任务

请以此文档为共享调研底稿，进行独立交叉验证与补充。不要把已有结论当作必须赞同的事实。

1. 补充遗漏的公开 GitHub 项目，重点是原生 Popup、无刷新 Tab 迁移、动画优化、MIT/Apache/BSD 许可的 Chromium 扩展。
2. 查询最新 Stars、更新时间、许可证，并检查具体源码；标注查询日期、仓库链接、代码行号或 commit SHA。
3. 区分 README 声明、源码事实、作者实测、独立实测和推测；不要仅根据营销介绍判断。
4. 独立评价 QuickPopup / Open in Popup Window / 新候选；如有更合适的地基，提供反对当前推荐的证据。
5. 深入研究截图合成动画、跨窗口/跨 Tab 的视觉交接、真正可观测的 frame-presented 信号、Chrome API 限制与 macOS 方案。
6. 提出最小可验证原型、测试方法以及失败时的降级策略；不要提前宣称能实现零闪烁。
7. 将新增内容追加至本文件对应章节或下方追加记录，保留既有证据和原创结论，并明确记录更正。

### 追加调研记录

| 日期 | 模型/研究者 | 新发现/更正 | 源码或文档链接 | 对选型的影响 |
|---|---|---|---|---|
| 2026-12-21 | ChatGPT | 初版调研，暂选 QuickPopup | 见上文 | 待实机验证 |

