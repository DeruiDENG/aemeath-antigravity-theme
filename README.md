<p align="center">
  <img src="assets/logo.svg" alt="Aemeath Theme Logo" width="96" height="96" />
</p>

<h1 align="center">Aemeath Theme for Antigravity</h1>

<p align="center">
  一款以《鸣潮》角色 <strong>爱弥斯（Aemeath）</strong> 为灵感的 Google Antigravity 双模式 UI 主题插件。<br/>
  融合「电子幽灵」星光粉青美学与「隧者」机甲精密 HUD 视觉，附带聊天栏右上方轻盈漂浮的 Q 版爱弥斯与宽度自适应全息光带。
</p>

---

## 效果预览（Preview）

### 浅色模式（Light Mode）

| 主页（Home） | 对话页（Chat） |
| :---: | :---: |
| ![Light Home](previews/home-light.png) | ![Light Chat](previews/chat-light.png) |

### 深色模式（Dark Mode）

| 主页（Home） | 对话页（Chat） |
| :---: | :---: |
| ![Dark Home](previews/home-dark.png) | ![Dark Chat](previews/chat-dark.png) |

---

## 使用方法（Usage）

### 方式一：直接在 Antigravity Chatbox 输入提示词安装（推荐）

> 仅支持**本地桌面版 Antigravity App（v2.42.0+）**；若为 Antigravity Web / 远程 Agent 会话，请改用方式二在本机终端安装。

在本地桌面版 Antigravity 中打开对话窗口，复制下面任意一段提示词发送给 Agent 即可自动拉取、校验并安装（或更新）插件：

#### 中文提示词

```text
请帮我安装或更新这个 Antigravity 主题插件：https://github.com/DeruiDENG/aemeath-antigravity-theme
放到 ~/.gemini/config/plugins/aemeath-theme（Windows 为 %USERPROFILE%\.gemini\config\plugins\aemeath-theme），校验完整性后，给我打开插件页的链接或告诉我如何点击 Apply 应用。
```

#### English Prompt

```text
Please install or update the Antigravity theme plugin from https://github.com/DeruiDENG/aemeath-antigravity-theme into ~/.gemini/config/plugins/aemeath-theme (or %USERPROFILE%\.gemini\config\plugins\aemeath-theme on Windows), verify it is intact, and give me the plugin page link or instructions to click Apply.
```

---

### 方式二：终端手动克隆安装

**macOS / Linux：**

```bash
git clone https://github.com/DeruiDENG/aemeath-antigravity-theme.git ~/.gemini/config/plugins/aemeath-theme
```

**Windows (PowerShell)：**

```powershell
git clone https://github.com/DeruiDENG/aemeath-antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\aemeath-theme"
```

---

### 应用、切换与微调

1. **应用主题**：在 Antigravity 中打开 **Customizations / Plugins → Aemeath Theme**，在 **Themes** 栏点击 **Apply**（如果刚安装完尚未出现在列表中，刷新界面或重启一次客户端即可）。新建对话（Home）或切回聊天页即可看到完整壁纸与漂浮爱弥斯效果。
2. **切换明暗 / 恢复默认**：随时可在 **Settings → Appearance → Preset** 中切换深浅模式、选择 `Aemeath`，或切回 `Default`。
3. **个性化微调**：安装后可以在 Antigravity Chatbox 中直接输入 `/theme` 进行二次定制，例如：
   - `/theme 帮我把 Aemeath 深色主题的星轨透明度再调高 15%`
   - `/theme 帮我把聊天框上方漂浮的爱弥斯往左移一点`

---

## 开源协议与版权声明（License & Disclaimer）

- **开源协议**：本仓库的主题配色配置、代码与 SVG 布局结构采用 [MIT License](LICENSE) 开源，你可以自由使用、修改与二次分发。
- **同人形象声明**：主题壁纸中的 Q 版爱弥斯形象为基于角色设定**由 AI 生成**的同人素材，MIT 协议仅适用于本仓库的主题配置与代码本身；《鸣潮（Wuthering Waves）》及角色 **爱弥斯（Aemeath）** 的名称、设定与相关形象权利均归 **库洛游戏（KURO GAMES）** 所有。本主题为非官方同人作品，仅供个人学习与交流使用。
