---
name: deep-space-mars
description: >-
  Applies the "Deep Space Mars Console" (极深空宇宙·温润8K火星控制台) UI theme to web pages and apps.
  Use this skill whenever the user asks to apply the Mars theme, deep-space Mars background,
  or says "套用火星风格" / "深空火星风格" / "火星背景风格".
---

# Deep Space Mars Console UI Skill

将目标网页或前端应用升级为「极深空宇宙 · 8K 温润火星控制台」视觉风格（奶油暖沙杏金高光 + 赤陶棕橙中调 + 烟熏灰紫峡谷暗斑 + 右下 30% 球面深空阴影）。

## 1. 核心审美红线（必须严格遵守）

1. **只改视觉，保留原功能**：改造已有页面时，严禁破坏原有的 DOM 绑定、模板占位符、表单逻辑、API 路由及无障碍属性（如 `[hidden]`、`aria-expanded`、`prefers-reduced-motion`）。
2. **文字与按钮严禁使用渐变色**：所有标题（`h1`/`h2`）、正文、徽标及按钮背景必须使用纯色（Solid Color），禁止任何 `linear-gradient` 文字裁切或渐变色按钮。
3. **极深宇宙黑背景，不泛亮**：页面底色固定为 `#000104`，环境星云光晕透明度不得超过 `0.14`。
4. **温润电影级火星调色，严禁刺眼荧光红**：必须使用三段式柔和调色（奶油暖沙杏金受光区 + 赤陶棕橙中调 + 烟熏灰紫玄武岩/水手大峡谷暗斑）配合 `1 - exp(-x)` 胶片软高光滚降，禁止高饱和荧光红与刺眼外发光圈。
5. **右下 30% 球面阴影与超清微浮雕**：使用原生 8K 火星贴图（`mars-8k.jpg`）开启 `16x` 各向异性过滤与双尺度微锐化，右下方精准占据约 30% 球面面积自然沉入深空暗影。

---

## 2. 标准实施步骤

1. **挂载背景画布**：
   - 在页面 `<body>` 顶部插入 `<canvas id="spaceCanvas" aria-hidden="true"></canvas>`。
   - 确保前景主容器（如 `.container`、`main`、`.site-header`）设置 `position: relative; z-index: 1`（或更高），画布设置 `position: fixed; inset: 0; z-index: 0; pointer-events: none;`。
2. **套用色彩与毛玻璃样式**：
   - 读取并参考 [theme-tokens.css](./resources/theme-tokens.css)，使用 `#000104` 底色、`rgba(6, 9, 20, 0.80)` 毛玻璃卡片、纯色标题 `#f1f5f9` 与纯色主按钮 `#3730a3`（悬停 `#4338ca`）。
3. **接入 8K 火星与粒子慢速射线脚本**：
   - 读取并接入 [space-mars-bg.js](./resources/space-mars-bg.js)。
   - 将本 Skill `./resources/textures/mars-8k.jpg` 复制到目标项目的静态 `textures/` 目录以获得最快同源加载（脚本同时内置多路径与公网 CORS 贴图回退）。

---

## 3. 验收检查清单

- [ ] 检查所有文字和按钮样式，确认不存在任何渐变色。
- [ ] 确认火星色调温润柔和（奶油杏金 + 赤陶橙 + 烟熏灰紫暗斑），无刺眼红光圈，右下角深空阴影约占 30% 面积。
- [ ] 确认 `mars-8k.jpg` 可通过本地静态路由（HTTP 200）正常加载，自转速度保持静谧缓慢（`0.00005`/frame）。
- [ ] 若改造已有项目，确认原有交互事件、路由及模板变量未丢失。
