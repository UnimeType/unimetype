<p align="center">
  <a href="https://unimetype.com/zh">
    <img src="./assets/hero-unimetype.png" alt="UnimeType — 一个键盘输入多种语言，跨应用切换与日常打字再也不用切换键盘" width="100%" />
  </a>
</p>

<h1 align="center">UnimeType</h1>

<p align="center">
  <strong>一个键盘输入多种语言，跨应用切窗口与句内双语混打再也不用切换键盘。</strong><br/>
  UnimeType 官方社区门户、包管理器安装指南与公开问题反馈仓库（覆盖 macOS、Windows、Linux、iOS、Android 与 ChromeOS）。
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="https://unimetype.com/zh/download">前往下载</a> ·
  <a href="https://unimetype.com/zh/docs">使用文档</a> ·
  <a href="https://unimetype.com/zh/bilingual-keyboard">工作原理</a> ·
  <a href="https://github.com/UnimeType/transliteration">端侧推理工具箱</a> ·
  <a href="https://huggingface.co/UnimeType">Hugging Face 模型权重</a> ·
  <a href="https://github.com/UnimeType/unimetype/issues">提交反馈</a>
</p>

---

## 为什么做 UnimeType

日常用「一门母语 + 英语」工作和聊天时，传统输入法总让你在每次切窗口、每敲一句双语消息前猜当前停在中文还是英文：

- **设计软件（`Figma` / `Photoshop` / `Blender`）** — 刚去微信回完改稿消息切回画布，按 `V`、`R`、`T` 单键快捷键，屏幕上直接弹出一排拼音候选框。
- **科研写作（`Overleaf` / `LaTeX` / `Markdown`）** — 想敲一行 `\cite{}` 或半角数学符号，输入法却吐出全角括号和汉字候选。
- **外贸与跨软件沟通** — 一边在 `WhatsApp`、`Mail`、`Excel` 里写英文报价单，一边切回微信或 `Slack` 跟国内工厂和同事对排期，每次落指前都得确认输入状态。
- **游戏操作（`WASD` / `Shift`）** — 按下 `Shift` 冲刺，输入法候选条突然抢走焦点让角色卡在原地。
- **开发终端（`VS Code` / `Terminal` / `Vim`）** — 系统记住每个窗口上次用过的输入源，切回编辑器按 `Esc` 依然被中文状态拦住。

UnimeType 把「打字」和「转换」拆开：键盘全程保持干净的英文 ASCII 状态，快捷键和英文单词直接上屏；需要输入母语时用拼音（或罗马音等拉丁转写）与英文连在一起敲完整句，按一次 **Caps Lock**（手机端点一下 **转换**），整句原地转成母语，句中的英文专业词、`@用户名`、网址、文件路径和代码片段原样保留。

---

## 支持的 12 门语言与免安装在线体验

每一门语言都面向真实的「一门母语 + 英语」双语输入场景设计，无需注册即可直接在浏览器里体验整句转换：

| 双语组合 | 在英文键盘上直接输入 | 按一次 `Convert` 原地输出 | 免登录在线转换器 |
| --- | --- | --- | --- |
| **中英混打**（拼音） | `wo gang push le new build, ming tian kan yi xia metrics` | `我刚 push 了 new build，明天看一下 metrics。` | [拼音在线转换](https://unimetype.com/zh/tools/pinyin-to-chinese) |
| **日英混打**（罗马音） | `ashita no design review, Figma no link okuru ne` | `明日の design review、Figma の link 送るね。` | [罗马音在线转换](https://unimetype.com/zh/tools/romaji-to-hiragana) |
| **印英混打**（Hinglish） | `main abhi cab me hoon, 7pm tak main gate ke paas milte hain` | `मैं अभी cab में हूँ, 7pm तक main gate के पास मिलते हैं।` | [Hinglish 在线转换](https://unimetype.com/zh/tools/english-to-hindi) |
| **阿英混打**（Arabizi） | `7abibi el PDF gahez, ab3ato 3ala WhatsApp?` | `حبيبي ال PDF جاهز، ابعته على WhatsApp؟` | [Arabizi 在线转换](https://unimetype.com/zh/tools/arabizi-to-arabic) |
| **俄英混打**（Translit） | `ya popravil maket v Figma i skinul PDF v Slack` | `я поправил макет в Figma и скинул PDF в Slack.` | [俄语拉丁转写](https://unimetype.com/zh/tools/translit-to-cyrillic) |

其余支持语种与免安装网页工具：**[越南语声调还原](https://unimetype.com/zh/tools/vietnamese-tone-converter)**、**[希腊语 Greeklish](https://unimetype.com/zh/tools/greeklish-to-greek)**、**[西班牙语](https://unimetype.com/zh/tools/spanish-accent-converter)**、**[法语](https://unimetype.com/zh/tools/french-accent-converter)**、**[葡萄牙语](https://unimetype.com/zh/tools/portuguese-accent-converter)**、**[德语变音](https://unimetype.com/zh/tools/german-umlaut-converter)** 与 **[意大利语](https://unimetype.com/zh/tools/italian-accent-converter)**。

---

## 下载与包管理器安装

请始终从 **[unimetype.com/zh/download](https://unimetype.com/zh/download)** 或下方官方应用商店与软件源获取签名安装包：

| 平台 | 官方应用商店 / 签名安装包 | 命令行包管理器 / 软件源 |
| --- | --- | --- |
| **macOS**（`14.0+`，Apple Silicon & Intel） | [下载公证 `.dmg`](https://unimetype.com/zh/download#macos) | `brew install --cask losdwind/tap/unimetype` |
| **Windows**（`11`，`x64` & `ARM64`） | [Microsoft Store](https://apps.microsoft.com/detail/xp9mnldwmc0xz3) · [签名 `.exe`](https://unimetype.com/zh/download#windows) | `winget install xp9mnldwmc0xz3` |
| **Linux**（`X11` & `Wayland`，`IBus`） | [下载 `.deb` / `.rpm`](https://unimetype.com/zh/download#linux) | [APT 源](https://downloads.unimetype.com/apt/dists/stable/Release) · [DNF `.repo`](https://downloads.unimetype.com/rpm/unimetype.repo) · [Arch `PKGBUILD`](./packaging/arch/PKGBUILD) |
| **iOS & iPadOS**（`17.0+`） | [Apple App Store](https://apps.apple.com/app/id6478013435) | App Store 自动更新 |
| **Android**（`8.0+`） | [Google Play](https://play.google.com/store/apps/details?id=com.figurich.unimetype.android) · [签名 `.apk`](https://unimetype.com/zh/download#android) | Google Play / 官网签名 APK |
| **ChromeOS**（`ChromeOS` & `Crostini`） | [Chrome 应用商店](https://chromewebstore.google.com/detail/unimetype/fpghahkgnabhebiegilekfbkdnafhjgc) · [`.zip`](https://unimetype.com/zh/download#chromeos) | Chrome 应用商店自动更新 |

---

## 端侧开源模型与本地推理工具箱（`Transliteration 2.0` · `v2.6`）

桌面端（`macOS`、`Windows`、`Linux`）支持通过本地 `LM Studio`、`Ollama`、`mlx_lm.server` 或 `llama-server` 运行 **100% 断网离线转换**：

- **端侧推理工具箱与协议规范**：**[`UnimeType/transliteration`](https://github.com/UnimeType/transliteration)** —— 包含 `unimetype-convert-short-v3` 极简 JSON 协议、受保护片段无损还原、一键启动 `Ollama` / `LM Studio` / Apple Silicon `MLX` / `llama.cpp` 脚本，以及开源 60 题真机盲打基准集 `Smoke-60`。
- **Hugging Face 开源权重（`Apache-2.0`，覆盖 12 门语言 / 13 种输出模式）**：
  - [`UnimeType/Transliteration-2.0-0.8B`](https://huggingface.co/UnimeType/Transliteration-2.0-0.8B) · [`Safetensors`](https://huggingface.co/UnimeType/Transliteration-2.0-0.8B-Safetensors) · [`GGUF`](https://huggingface.co/UnimeType/Transliteration-2.0-0.8B-GGUF)
  - [`UnimeType/Transliteration-2.0-4B`](https://huggingface.co/UnimeType/Transliteration-2.0-4B) · [`Safetensors`](https://huggingface.co/UnimeType/Transliteration-2.0-4B-Safetensors) · [`GGUF`](https://huggingface.co/UnimeType/Transliteration-2.0-4B-GGUF)
  - [`UnimeType/Transliteration-2.0-9B`](https://huggingface.co/UnimeType/Transliteration-2.0-9B) · [`Safetensors`](https://huggingface.co/UnimeType/Transliteration-2.0-9B-Safetensors) · [`GGUF`](https://huggingface.co/UnimeType/Transliteration-2.0-9B-GGUF)
- **浏览器在线体验台**：**[`UnimeType/Transliteration-Playground`](https://huggingface.co/spaces/UnimeType/Transliteration-Playground)**

---

## 与常见输入方案的边界对比

- **[UnimeType 对比搜狗拼音](https://unimetype.com/zh/vs/sogou-pinyin)** — 告别搜狗、微信输入法（WeType）、微软拼音跨窗口 `Shift` 中英状态错位，也无需像 Input Source Pro 那样维护复杂的浏览器标签页切源规则，日常普通敲字 `0 Bytes` 上传。
- **[UnimeType 对比 Rime（鼠须管 / 小狼毫）](https://unimetype.com/zh/vs/rime)** — 无预编辑候选条拦截 Figma、Overleaf、Vim 与游戏单键快捷键，同时支持挂载本地 GGUF / MLX 模型离线运行。
- **[UnimeType 对比 Google Input Tools](https://unimetype.com/zh/vs/google-input-tools)** — 覆盖原生桌面应用与手机键盘的整句语境转换，不再每按一次空格键就把句中英文词误转成音译字母。
- **[UnimeType 对比 Google 日语输入法（Mozc）](https://unimetype.com/zh/vs/google-japanese-input)** — 在标准美式键盘上保持单一英文布局完成日英混打，省去「英数 / かな」切换与全角英数误触。
- **[UnimeType 对比 Gboard](https://unimetype.com/zh/vs/gboard)** 与 **[微软 SwiftKey](https://unimetype.com/zh/vs/swiftkey)** — 在微信、WhatsApp、LINE 与 Slack 之间切屏无需反复按地球键切非拉丁键盘。
- **[UnimeType 对比 Yamli](https://unimetype.com/zh/vs/yamli)** 与 **[Keyman](https://unimetype.com/zh/vs/keyman)** — 在任意原生应用内直接将 Arabizi（`2/3/5/7/9`）与拉丁转写整句转成目标文字，免去网页复制粘贴或死记复杂键位映射。
- **[UnimeType 对比 Grammarly 键盘](https://unimetype.com/zh/vs/grammarly-keyboard)** — 同时提供 12 语种拉丁转写 `Convert`、保原意 `Polish` 与只读俚语拆解 `Explain`，日常打字零后台上传。

---

## 提交 Bug 与宿主软件兼容性反馈

本仓库承担 UnimeType 客户端公开问题反馈与兼容性跟踪职责：

- **[提交 Bug 反馈](https://github.com/UnimeType/unimetype/issues/new?template=bug_report.yml)** — 闪退、界面异常、转写错误或安装包问题。
- **[提交宿主软件 / 编辑器 / 游戏兼容性问题](https://github.com/UnimeType/unimetype/issues/new?template=app_compatibility.yml)** — 在特定桌面应用、富文本网页编辑器、终端或游戏里遇到原地替换失败、光标偏移或快捷键冲突时直接反馈。
- **[提交功能与语种建议](https://github.com/UnimeType/unimetype/issues/new?template=feature_request.yml)** — 快捷键、个人词库或新拼写方案建议。

---

## 隐私与安全承诺

- **日常敲键绝不联网**。平时敲下的英文与拉丁字符 100% 留在本机（`0 Bytes` 上传），只有当你主动按下 **转换（Convert）**、**润色（Polish）** 或 **解释（Explain）** 时才会处理当前草稿（详见[隐私架构说明](https://unimetype.com/zh/private-ai-keyboard)）。
- **支持纯本地零联网运行**。在桌面端将模型端点指向本机 `LM Studio`（`127.0.0.1:1234`）或 `Ollama`（`127.0.0.1:11434`），所有转写均在本机芯片内闭环完成。
- 如发现安全隐患，请参阅 **[`SECURITY.md`](./SECURITY.md)** 或发送邮件至 **[security@unimetype.com](mailto:security@unimetype.com)**。
