# 开发与发布指南

本文档面向维护者与贡献者，记录本仓库的开发环境、架构与兼容边界、设计参考及发布验收流程。面向最终用户的使用说明见 [README.zh-CN.md](README.zh-CN.md) 与 [README.md](README.md)。

## 开发环境

使用 **Node 24.9+** 与 **pnpm 12.6.0**（运行时支持的 Node / DSH 范围以 `package.json` 中的 `engines` 为准）。本仓库包含独立的源码、构建工具、TypeScript 配置与锁文件，不依赖原 monorepo、相邻 checkout 或 submodule，也不使用 workspace catalog。

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm pack
```

- **类型与构建**：源码与构建工具均采用 strict TypeScript。`tools/build-plugin.ts` 使用 Vite 生成根目录的 `index.js` 和 `client.js`，React 与宿主组件保持 external。`build.ts` 同时校验未知的 `--dsw-*` 设计变量与写死的宿主 hash 选择器。
- **本地预览**：`pnpm dev` 仅监听源码并重新构建，不做类型检查，也不会安装或启用插件。本地预览时由维护者显式将 profile 链接到本仓库，确认宿主加载此处产物后刷新现有 DSH 页面；不要另起独立 Vite 页面替代宿主集成，不要提交本机绝对路径或修改他人 profile。
- **国际化与错误文案**：设置菜单、偏好、提示与导航标题通过宿主 locale 服务维护中英文，`src/locale.ts` 保持键一致；插件元数据由 `locale/en.json` 和 `locale/zh.json` 提供。底层浏览器或存储异常仅保留在「技术详情」中。

## 样式协作与兼容边界

本插件通过宿主 `theme.overrideTokens` 和 CSS 提供主题，不强依赖 Mermaid 或行内代码复制。第三方插件可继承宿主 `--dsw-*` 变量，并按需监听以下公开 `body` 标记：

- `body[data-acrylic-wallpaper]`：壁纸材质当前实际生效。
- `body[data-acrylic-fluent]`：Win10 风格当前实际生效。

标记随功能开关、系统无障碍限制（减少透明度、高对比度）与插件启停动态更新；第三方插件不应假设本主题已安装，在无标记时须保持正常可用。

- **第三方工作区列表**：[工作区文件夹](https://github.com/shellRaining/dsh-workspace-folders/tree/main/packages/client/ui-workspace/fork) 替换官方工作区列表但保留原有行类名，本主题同时读取其 `Rows.module.css`，以在两种列表下保持一致的 Win10 行样式。
- **宿主非公开适配边界**：优先使用语义属性（如主聊天 `data-message-bubble`），但部分宿主控件仍需在运行时解析 CSS Module ID、类名格式与规则签名，侧栏过渡也由本插件重放。这些并非稳定公开主题 API；升级 DSH 后必须复核弹层、设置、侧栏、引用、输入区、长对话滚动及启停清理，类型检查不能证明运行时兼容。

## 视觉与动效实现备注

插件效果为网页近似实现，核心参数与取舍参考微软公开文档与源码：

- **应用内亚克力（输入区与底部信息栏）**：壁纸模式清空宿主底色后，原本用于遮挡滚动正文的 36px 渐变失效；改为从输入框顶边延伸至对话栏底边的等宽应用内亚克力（不覆盖上方待办面板），不支持背景模糊时回退为接近不透明的同色底。参考微软 [Acrylic 材质规范](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)。
- **Reveal 光效**：参考 WinUI 2 [RevealHoverLight.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/17bf1fc470bae72749998f2350cf19c9534da3f7/dev/Lights/RevealHoverLight.cpp)，采用 66ms 点亮、200/266ms 快速淡出及 1000/1500ms 慢速淡出。用户消息、侧边聊天、代码块、输入卡片与待办卡片仅显示边缘光；按钮、菜单项与行内代码胶囊显示表面光、边缘光及独立按压光。光效挂在 `body` 上、由主线程定位，滚动却由合成线程先行，单靠脚本定位的光效会落在边框后面。所以被照亮的控件会临时加上 `--acrylic-reveal-*` 锚点名（保留宿主已有的锚点名），光效用 CSS 锚点定位挂在它上面，合成线程滚动时连同边框一起移动（经由锚定弹层也一样），下一帧再把光心对回指针。锚点定位忽略 transform，带 transform 的控件及其后代仍由脚本定位。macOS 的弹性回弹不改变滚动偏移，没有事件也不改变几何，锚点跟不上，固定定位的光效还会抵消根节点的回弹；Win10 本来没有回弹，所以 Reveal 开启时关闭根节点和指针进入的最外层滚动容器的纵向回弹（`overscroll-behavior-y: none`），嵌套滚动容器保留原样，以免切断滚动链。不支持锚点定位的浏览器、顶层弹窗和带 transform 的控件，改为滚动时隐藏该容器内的光效，停下 150ms 后再重绘。减少动态效果、高对比度或减少透明度模式下关闭。
- **实体按压反馈与控件覆盖**：参考 [ThemeAnimations.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/4a5d99f46230f25599a190b12d34ccb7daaeaaa8/dxaml/xcp/dxaml/lib/ThemeAnimations.cpp#L239-L391) 与 [PointerAnimationUsingKeyFrames.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/4a5d99f46230f25599a190b12d34ccb7daaeaaa8/dxaml/xcp/core/animation/PointerAnimationUsingKeyFrames.cpp#L202-L306)，沿用尺寸曲线、10ms 按下延迟、松手 150ms 保持与 200ms 恢复（`cubic-bezier(.1,.25,.75,.9)`），CSS 透视取 999px 近似，中心缩放 97% 过渡至边角 100%，并将投影四角约束在静止布局盒内以免朝镜头一侧越界。按操作语义分层处理：
  - 普通按钮、工具栏图标、个人菜单、确认卡片选项、侧栏会话/项目行、搜索结果、子任务树行：适合变换时启用方向性倾斜，行内按钮优先且不联动父行。
  - 会话拖拽行、Dock 标签：移动超过每轴 4px 或开始拖拽时立即清理形变。
  - `overflow: hidden` 按钮及靠近滚动容器可滚动轴边缘的控件（如菜单项、列表首尾行）不挂载逆变换热区伪元素，先试算最大形变防止边缘点按漏出或撑出临时滚动条；带弹出层或展开语义的触发器在宿主点击定位前恢复几何。
  - 轨迹表行、市场卡片扩展热区、滚动容器、固定定位后代等结构仅补瞬时按压底色；消息正文、输入框、编辑器、拖拽空白区和尺寸手柄不加形变。
  - 宿主 outline、toolbar 与 primary 按钮补齐原生 `:active` 按压底色（与光效、减少动态效果独立）；ghost 沿用宿主配色。
- **侧栏开合重放、行收起裁剪与正文定宽**：0.2.2+ 宿主在同次 React 提交中更新栏宽与 `data-animating`；开启 Win10 风格后插件按宿主声明的时长和缓动重放过渡，并在过渡开始前将对话正文锁定为最终栏宽，避免长对话逐帧重排折行，结束后交还宿主值。拖动分隔条、窗口缩放、全屏/瞬时切换及减少动态模式下不重放。右侧栏带动画收起时沿用壁纸淡色，非动画收起盖住对话时维持亚克力底。侧栏会话树（`[data-sidebar-scrollport] [role="tree"]`）按自然高度裁剪纵向溢出（保留横向可见以容纳拖拽插入角标），防止折叠工作区或文件夹时下方行的上移位移动画短暂撑出右侧滚动条。
- **兼容性结构依赖**：依赖 DSH 0.2.2-rc.1 起引入的 HoverCard portal 包裹层、右键菜单阶段属性与窄屏侧栏抽屉。右键菜单保留宿主自身退出动画，避免叠加闪烁。

## 发布前验收

实际页面验收必须单独在真实 DSH 页面完成，CI 与打包检查不能替代浏览器交互验证：

- 在实际 DSH 页面切换中英文、明暗主题，检查导航标题与设置面板。
- 验证图片选择、移除、刷新重载、同源窗口同步，以及超大/损坏图片与存储失败提示（确认底层错误归入「技术详情」）。
- 验证「隐藏变更文件悬浮预览」开关、持久化、恢复默认与停用插件后的宿主恢复。
- 验证 Reveal、实体按压、右键菜单、悬浮卡、对话框、引用文本、插件更新面板、侧栏开合、文本选择、减少动态效果与高对比度模式。
- 分别验证单独启用本主题，以及与 Mermaid、行内代码复制组合使用；关闭主题时另外两个插件须保持可用。
- 依次运行 `pnpm typecheck`、`pnpm build`、`pnpm pack`，检查压缩包包含 `index.js`、`client.js`、`cordis.patch.yml`、`icon.png`、`locale`、`README.md`、`README.zh-CN.md` 与 `LICENSE`，并同步审查源码与生成产物差异。

## CI、发布与迁移维护

- **工作流约束**：CI 仅校验 PR 与 `main` 推送，不自动发布。`.github/workflows/release.yml` 仅支持在 `main` 分支手动触发，需显式确认与 `package.json` 一致的版本号，并通过 npm OIDC 发布带 provenance 的打包归档（不保存 npm token）。
- **版本与回滚**：已有 npm 版本不可覆盖，发版前须经维护者明确授权递增版本、重新构建并提交。回滚时直接安装历史 npm 版本即可，无需清除用户浏览器数据。
- **身份与仓库迁移**：保持 npm 包名（`@shellraining/dsh-fluent-theme`）、ModuleLoader ID、Cordis 配置 ID（`acrylic-wallpaper`）、本地存储 ID（`dsh-acrylic-wallpaper`）和现有 DOM 标记不变，确保旧包 `@shellraining/dsh-acrylic-wallpaper` 用户的壁纸与设置无缝延续。
- **重绑 npm Trusted Publisher**：更改或迁移 GitHub 仓库地址不会自动迁移发布权限；需核对 `package.json` 链接、完成组织维护者登记，并由 npm 包所有者重新绑定：

```sh
npm trust github @shellraining/dsh-fluent-theme --repo omdsh-dev/dsh-fluent-theme --file release.yml --allow-publish
```

在 npm 绑定有效期内完成发布验证后，及时撤销旧仓库的发布权限，并停止在原 monorepo 中递增本包版本。
