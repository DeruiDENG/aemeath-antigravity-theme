<p align="center">
  <img src="assets/logo.svg" alt="Aemeath Theme Logo" width="96" height="96" />
</p>

<h1 align="center">Aemeath Theme for Antigravity</h1>

<p align="center">
  一款以《鸣潮》角色 <strong>爱弥斯（Aemeath）</strong> 为灵感的 Google Antigravity 双模式 UI 主题插件。<br/>
  融合「电子幽灵」星光粉青美学与「隧者」机甲精密 HUD 视觉，附带聊天栏右上方轻盈漂浮的 Q 版爱弥斯与宽度自适应全息光带。
</p>

---

## 设计元素（Design Elements）

### 1. 视觉灵感与双模式配色

主题围绕爱弥斯的标志性视觉语汇——**星光樱粉长发、全息冰青光环、香槟金瞳、太空白与深空靛紫星空裙摆**，以及**隧者机甲驾驶舱 HUD**——构建了深浅双模式配对主题（共用预设名称 `Aemeath`），所有核心前景色与按钮均通过 **WCAG AA** 对比度校验：

| 色彩语义 | 深色模式（隧者机甲 · 深空驾驶舱） | 浅色模式（星穹冷靛灰 × 洁净冷雾） |
| :--- | :--- | :--- |
| **主背景 `background`** | `#111022` 深空靛紫 | `#F0F3FA` 星穹冷雾 |
| **侧边栏 `sidebar`** | `#0C0B1C` 沉静舱体深靛 | `#E1E6F4` 淡星穹靛灰 |
| **卡片 / 输入框 `card`** | `#1B1936` 装甲面板深靛 | `#FFFFFF` 纯净太空白 |
| **正文文字 `foreground`** | `#F4F2FF` 珠光银白（对比度 `16.9:1`） | `#1B1F33` 深空靛墨（对比度 `14.7:1`） |
| **主强调色 `primary`** | `#FF6BA6` 星光樱粉 | `#D63373` 明艳樱玫粉 |
| **行内代码 / 链接** | `#5CE8FF` / `#4CE2FF` 全息冰青 | `#007EA8` 深全息青蓝 |
| **状态点缀（成功 / 警告 / 错误）** | `#42F0B5` / `#FFD15C` / `#FF5E7E` | `#0B8A63` / `#B56F00` / `#D62452` |

### 2. 代码语法高亮（Prism 18 Tokens）

- **关键字 / 标签**：星光樱粉（`#FF6BA6` / `#D63373`）
- **函数 / 内置符号**：全息冰青（`#4EE5FF` / `#007EA8`）
- **类名 / 属性名**：香槟星瞳金（`#FFD25A` / `#B06B00`）
- **字符串**：星光薄荷青（`#64F0C8` / `#0C8560`）
- **数字 / 正则**：热熔琥珀橘（`#FF9B5E` / `#D15314`，呼应角色热熔属性）
- **常量 / 属性**：星穹紫与航宇钴蓝

### 3. 动态矢量壁纸与角色装饰

全部壁纸采用纯自包含内联 SVG（零外部网络请求，PNG 精灵以透明 RGBA Base64 内嵌，单文件控制在 130 KiB 以内）：

- **聊天栏上方悬浮 Q 版爱弥斯**：深浅模式统一使用常驻立绘 Q 版爱弥斯，锚定在对话栏右下角安全悬浮高度，以柔和的 8 字轨迹在小范围内轻盈漂浮，并配有一枚错相游弋的星棱小伴侣。
- **宽度自适应输入框全息光带**：横向青-粉-金渐变全息光带通过 SVG CSS 几何（`calc(100% - 116px)`）随对话栏实时伸缩，无论窗口拉宽、缩窄还是开关侧边栏，都能贴合单行输入框的顶部边缘。
- **差异化对话背景**：
  - **深色对话区（`chat-dark.svg`）**：平衡反差的同心星轨圆弧、双倾斜椭圆轨道、顶部角度刻度标尺、右侧金色双螺旋共振曲线与外围下落星光流丝。
  - **浅色对话区（`chat-light.svg`）**：去除弧线干扰，仅保留柔和的星穹蓝靛 / 全息冰青 / 樱粉 / 暖金渐变雾感底晕与四角闪烁星芒，长时间阅读清爽无划痕感。
- **阅读列两侧机甲 HUD 细轨（`chatColumn`）**：利用嵌套 `<svg>` 无拉伸锚定在阅读列外侧 `3rem` 留白边距中，正文与代码块中央区域 100% 保持纯净零遮挡。
- **主页氛围（`home-dark.svg` / `home-light.svg`）**：顶部居中悬浮爱弥斯搭配同心星轨圆环、角度标尺与机甲边角定位框，向下自然淡出融入背景。
- **无障碍动效支持**：所有 CSS `@keyframes` 动画均原生响应系统的 `prefers-reduced-motion: reduce` 设置。

---

## 使用方法（Usage）

### 方式一：直接在 Antigravity Chatbox 输入提示词安装（推荐）

打开 Antigravity 任意对话窗口，直接复制下面任意一段提示词发送给 Agent 即可自动拉取并安装插件：

#### 中文提示词

```text
请帮我安装这个 Antigravity 主题插件：https://github.com/DeruiDENG/aemeath-theme
将仓库克隆到全局插件目录 ~/.gemini/config/plugins/aemeath-theme（Windows 为 %USERPROFILE%\.gemini\config\plugins\aemeath-theme），检查 plugin.json、themes/ 和 assets/ 完整无误后，给我提供打开插件页的链接让我点击 Apply 应用。
```

#### English Prompt

```text
Please install the Antigravity theme plugin from https://github.com/DeruiDENG/aemeath-theme into ~/.gemini/config/plugins/aemeath-theme (or %USERPROFILE%\.gemini\config\plugins\aemeath-theme on Windows), verify that plugin.json, themes/, and assets/ are intact, and give me the link to open the plugin page so I can click Apply.
```

---

### 方式二：终端手动克隆安装

**macOS / Linux：**

```bash
git clone https://github.com/DeruiDENG/aemeath-theme.git ~/.gemini/config/plugins/aemeath-theme
```

**Windows (PowerShell)：**

```powershell
git clone https://github.com/DeruiDENG/aemeath-theme.git "$env:USERPROFILE\.gemini\config\plugins\aemeath-theme"
```

---

### 应用、切换与微调

1. **应用主题**：在 Antigravity 中打开 **Customizations / Plugins → Aemeath Theme**，在 **Themes** 栏点击 **Apply**（如果刚安装完尚未出现在列表中，刷新界面或重启一次客户端即可）。新建对话（Home）或切回聊天页即可看到完整壁纸与漂浮爱弥斯效果。
2. **切换明暗 / 恢复默认**：随时可在 **Settings → Appearance → Preset** 中切换深浅模式、选择 `Aemeath`，或切回 `Default`。
3. **个性化微调**：安装后可以在 Antigravity Chatbox 中直接输入 `/theme` 进行二次定制，例如：
   - `/theme 帮我把 Aemeath 深色主题的星轨透明度再调高 15%`
   - `/theme 帮我把聊天框上方漂浮的爱弥斯往左移一点`

---

## 目录结构

```text
aemeath-theme/
├── plugin.json                  # 插件清单与元信息
├── themes/
│   ├── aemeath-dark.json        # 深色模式配色、语法高亮与壁纸配置
│   └── aemeath-light.json       # 浅色模式配色、语法高亮与壁纸配置
├── assets/
│   ├── logo.svg                 # 插件图标
│   ├── home-dark.svg            # 深色主页壁纸（星轨 + 悬浮爱弥斯）
│   ├── home-light.svg           # 浅色主页壁纸（星轨 + 悬浮爱弥斯）
│   ├── chat-dark.svg            # 深色对话区星轨背景
│   ├── chat-light.svg           # 浅色对话区纯净柔雾背景
│   ├── chat-column-dark.svg     # 深色阅读列 HUD 细轨 + 自适应光带 + 漂浮爱弥斯
│   └── chat-column-light.svg    # 浅色阅读列 HUD 细轨 + 自适应光带 + 漂浮爱弥斯
└── README.md
```

---

## 致谢与声明

- 视觉灵感源自库洛游戏《鸣潮（Wuthering Waves）》角色 **爱弥斯（Aemeath）**，本主题为非官方同人风格 UI 主题，仅供个人学习与交流使用。
