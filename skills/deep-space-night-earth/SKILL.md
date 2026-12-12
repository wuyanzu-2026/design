---
name: deep-space-night-earth
description: >-
  Applies the "Deep Space Night-Earth Console" (极深空宇宙·深夜地球控制台) UI theme to web pages and apps.
  Use this skill whenever the user asks to apply the deep-space style, cosmic dark theme, night-earth background,
  or says "套用深空地球风格" / "宇宙深邃风格" / "深夜地球风格".
---

# Deep Space Night-Earth Console UI Skill

将目标网页或前端应用升级为「极深空宇宙 · 深夜地球控制台」视觉风格。

## 1. 核心审美红线（必须严格遵守）

1. **只改视觉，保留原功能**：改造已有页面时，严禁破坏原有的 DOM 绑定、模板占位符、表单逻辑、API 路由及无障碍属性（如 `[hidden]`、`aria-expanded`、`prefers-reduced-motion`）。
2. **文字与按钮严禁使用渐变色**：所有标题（`h1`/`h2`）、正文、徽标及按钮背景必须使用纯色（Solid Color），禁止任何 `linear-gradient` 文字裁切或渐变色按钮。
3. **极深宇宙黑背景，不泛亮泛紫**：页面底色固定为 `#000104`，环境星云光晕透明度不得超过 `0.14`，确保背景深邃纯粹。
4. **地球必须超清锐利**：严禁使用 2D 色块拼凑地球，严禁叠加低分辨率模糊云层遮挡地表细节；必须采用 WebGL 球面着色器加载 4K 贴图，并开启最高 `16x` 各向异性过滤与 5 点 Unsharp Mask 锐化采样。
5. **无生硬几何描边**：大气散射圈与流星射线均采用柔和渐变过渡，禁止出现生硬的实体圆弧描边线。

---

## 2. 标准实施步骤

1. **挂载背景画布**：
   - 在页面 `<body>` 顶部插入 `<canvas id="spaceCanvas" aria-hidden="true"></canvas>`。
   - 确保页面前景主容器（如 `.container`、`main`、`.site-header`）设置 `position: relative; z-index: 1`（或更高），画布设置 `position: fixed; inset: 0; z-index: 0; pointer-events: none;`。
2. **套用色彩与毛玻璃样式**：
   - 读取并参考 [theme-tokens.css](./resources/theme-tokens.css)，将页面背景、半透明深空黑曜石毛玻璃卡片、输入框、纯色标题与纯色主按钮（`#3730a3` / 悬停 `#4338ca`）对齐到该规范。
3. **接入 4K 深夜地球与粒子慢速射线脚本**：
   - 读取并接入 [space-earth-bg.js](./resources/space-earth-bg.js)。
   - **贴图部署**：
     - 若项目支持静态资源目录，直接将本 Skill `./resources/textures/` 下的 3 张 4K 贴图（`earth-blue-marble.jpg`、`earth-night.jpg`、`earth-topology.png`）复制到项目的 `textures/` 目录以获得最快同源加载；
     - 若项目不便新增静态图片目录，脚本已内置自动回退至 `unpkg.com` CDN 4K 贴图（支持 CORS），无需额外配置即可生效。
4. **提交等待交互（若页面含表单提交）**：
   - 使用 [theme-tokens.css](./resources/theme-tokens.css) 中的 `.loading-overlay` 与双环反向旋转 `.spinner-ring` 提供全屏毛玻璃提交状态遮罩。

---

## 3. 验收检查清单

- [ ] 检查所有文字（`h1`、`h2`、品牌名）和按钮样式，确认不存在任何 `linear-gradient` 或 `-webkit-background-clip: text`。
- [ ] 检查页面底色是否为 `#000104`，卡片是否为半透明毛玻璃 `rgba(6, 9, 20, 0.80)` + `backdrop-filter: blur(18px)`。
- [ ] 确认 3 张 4K 地球贴图可通过本地静态路由（HTTP 200）或 CDN 正常加载，且自转速度保持静谧缓慢（`0.00005`/frame）。
- [ ] 若改造已有项目，逐一核对原有交互事件、路由及模板变量未丢失。
