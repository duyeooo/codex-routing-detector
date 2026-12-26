<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/mascot.png">
    <img src="art/source/mascot_anim.webp" width="210" alt="举着放大镜观察的薄荷色小侦探">
  </picture>
</p>

<h1 align="center">Codex Routing Detector（简体中文汉化版）</h1>

<p align="center">
  <b>你调用了 <code>gpt-6.3-astra</code>……但真正回答的真的是它吗？🔍</b><br>
  <sub>一个轻量 Windows 小工具，薄荷色小侦探举起放大镜，替你看清服务器给出的真相。</sub>
</p>

<p align="center">
  <a href="https://github.com/duyeooo/codex-routing-detector/releases/latest"><img alt="最新发行版" src="https://img.shields.io/github/v/release/duyeooo/codex-routing-detector?style=flat-square&color=8b7bff&label=release"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-exe-5cc8ff?style=flat-square">
  <img alt="Python 3.8+" src="https://img.shields.io/badge/python-3.8%2B-3ee6a0?style=flat-square">
  <a href="LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/badge/license-MIT-c46bff?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/darkdarkcocoa/codex-routing-detector/releases/latest"><b>⬇️ 原版下载</b></a> ·
  <a href="README.en.md">🇺🇸 English</a> ·
  <a href="README.ko.md">🇰🇷 한국어</a> ·
  <a href="#faq">💬 常见问题</a>
</p>

> [!NOTE]
> **汉化版说明**
>
> 本仓库是 [darkdarkcocoa/codex-routing-detector](https://github.com/darkdarkcocoa/codex-routing-detector) 的**简体中文汉化 Fork**，主要改动如下：
> - **完整汉化界面**：涵盖 Web UI 主窗口、所有帮助/术语/实时监控指南/关于弹窗，以及 tkinter 备用窗口。
> - **默认中文 + 三语切换**：启动默认显示简体中文，右上角可在 `中文 / 한국어 / EN` 间随时切换，也可通过 `--lang zh|ko|en` 指定（自动记住选择）。
> - **中文字体优化**：新增 `:lang(zh)` 字体回退链（优先 `PingFang SC` / `Microsoft YaHei UI` / `Microsoft YaHei`），避免韩文字体回退导致的字形差异。
> - **CLI 保持英文**：命令行工具（`codex_routing_detector.py` 等）、报告格式与判定词（`ok` / `REROUTED` / `UNSUPPORTED` / `ERROR` / `UNKNOWN` / `NO_DATA`）保持英文，确保报告兼容上游反馈与测试。
> - **自动更新提醒**：汉化版 exe 在上游发布新版本时若触发自动更新会被官方英文版覆盖，如不希望自动替换，启动时请加上 `--no-auto-update` 参数。

![检查完成后的 Codex Routing Detector 窗口](docs/screenshot-zh.png)

## ✨ 功能简介

Codex 界面上总是*声称*正在使用你选择的模型。本工具改为直接询问**服务器**，并用一句通俗易懂的话告诉你：你调用了哪个模型，实际回答的又是哪个模型。

| | | |
|:-:|---|---|
| <img src="docs/mood-ok.png" width="44"> | **正常** 💚 | 你选择的模型亲自回答了。 |
| <img src="docs/mood-rerouted.png" width="44"> | **被替换** ❤️‍🔥 | 实际由其他模型回答，例如 `gpt-6-astra → gpt-5.6-luna`。 |
| <img src="docs/mood-error.png" width="44"> | **需排查** 💛 | 当前套餐不包含该模型，或服务器正忙，请稍后再试。 |

- 🔍 **检查**：点一下按钮，大约 30 秒，给你一个明确答案。
- 👀 **实时监控**：在你使用 Codex CLI 工作时逐条监控每次响应，无额外请求开销。
- 🔒 **数据留在本机**：不保存提示词和回答，唯一一次联网操作只是检查是否有新版本。

## 📦 安装

- **从本仓库源码运行（推荐体验汉化版）**：
  ```
  pipx install git+https://github.com/duyeooo/codex-routing-detector
  pipx inject codex-routing-detector pywebview
  codex-routing-detector-gui
  ```
- **自行打包 Windows exe**：
  克隆本仓库后双击或运行 `build_exe.bat`，即可生成单文件 `dist\codex-routing-detector.exe`。
- **原版 Windows exe**：
  可从原仓库 [Releases](https://github.com/darkdarkcocoa/codex-routing-detector/releases/latest) 下载（不含简体中文）。
- **切换界面语言**：可通过窗口右上角的 `中文 / 한국어 / EN` 实时切换，或使用 `--lang zh|ko|en` 启动（会记住你的选择）。

只需安装并登录 ChatGPT 账号的 Codex（CLI 或 Desktop）。实时监控功能需要 Codex CLI。

## 🚀 使用方法

1. 打开应用，程序会自动读取 `~/.codex/config.toml` 中配置的模型。
2. 点击 **开始检查**，等待大约半分钟。
3. 查看结果卡片：**请求的模型** 旁边就会显示 **实际响应的模型**。🎉

想在平时工作时持续监控？切换到 **实时监控** 标签页，点击 **开始监控**。程序会自动打开一个新的 Codex 窗口，之后每次响应都会在这里新增一行记录。

![会话中的实时监控标签页](docs/screenshot-live-zh.png)

> 💡 对话开头出现的小模型行（如 `gpt-5.6-luna → gpt-5.6-luna`）只是 Codex 在给对话起标题。只有 *你的模型 → 其他模型* 才算被替换。

## 💭 为什么做这个工具

2026 年 9 月，`gpt-6-astra` 突然感觉变弱了。请求里写的明明是 `gpt-6-astra`，但服务器返回的响应里写的却是 `gpt-5.6-luna`，而且 Codex 里没有任何提示。😿 Codex 的界面和日志只记录你*请求*的模型，因此本工具直接读取服务器声明实际执行的模型。

<a name="faq"></a>

## 💬 常见问题

<details>
<summary><b>使用这个工具会导致账号被风控吗？</b></summary>

它做的事情与普通使用 Codex 没有任何区别。检查只是调用你自己的 Codex CLI 发送一条 `Reply with exactly the single word: pong`，在服务器看来和你自己手动输入完全一样。实时监控不会自行发送任何请求，只是按 Codex 官方支持企业代理的方式（[`CODEX_CA_CERTIFICATE`](https://developers.openai.com/codex/auth)）逐字节原样转发流量。没人能保证零风险，因此请不要死循环高频连续检查。
</details>

<details>
<summary><b>检查一次消耗多少额度？</b></summary>

一到两个小请求（一个正式回合，Codex 0.179 之前版本还会多一个预热请求），每个请求约含 12–16k 输入 token 的系统提示词和寥寥数个输出 token，按普通 Codex 回合计费。实时监控不增加任何额外消耗。
</details>

<details>
<summary><b>工具会保存什么内容？会联网吗？</b></summary>

检查时只在私有临时目录中保留服务器原始消息（点击 **日志目录** 可打开），绝不保存你的请求正文、认证头或 Cookie。实时监控仅在内存中保留模型名、ID、状态和时间。启动时会向 `api.github.com` 请求一次是否有新版本；exe 版本在校验 SHA-256 后自动更新（可用 `--no-update-check` 关闭，或用 `--no-auto-update` 防止覆盖汉化版）。字体和图片都已内置在程序中。
</details>

<details>
<summary><b>显示「被替换」了，反馈时该附带什么？</b></summary>

点击 **复制报告**：它会自动打包响应 ID、时间（UTC）、请求/实际响应的模型对、套餐和用量信息以及你的 Codex 版本。📮
</details>

<details>
<summary><b>为什么 <code>openai/gpt-6-astra</code> 会变成 <code>gpt-6-astra</code>？</b></summary>

Codex 模型名称不带提供商前缀，服务器也会拒绝带前缀的名称，因此本工具会自动去掉前缀后再检查，并在 **详细信息** 中注明。
</details>

## 🧰 进阶说明

<details>
<summary><b>窗口选项</b></summary>

- **模型**：列表来自 Codex 自身的模型目录；选择 *手动输入...* 可填写其他名称。
- **推理强度**：只列出所选模型支持的档位（已排除 `ultra`：探测成本过高）。
- **重复**：1～10 次，用于判断路由是否稳定或来回波动。
- **Wire 模式**：使用 mitmproxy（`pip install mitmproxy`）从 Codex 外部抓包，给出同样判定。
- **预热 / 回合**：Codex 0.179 之前会在回合前发送预热请求；任一请求由其他模型回答即判为被替换。0.179 及之后版本仅发送回合请求。
- **复制报告 / 保存 JSON / 日志目录**：分别以文本、JSON 和原始服务器消息保存证据。
</details>

<details>
<summary><b>命令行用法</b></summary>

```
codex-routing-detector                        # 检查 config.toml 模型 + 对照模型
codex-routing-detector -m gpt-6-astra         # 指定模型
codex-routing-detector -r 3                   # 每次探测重复 3 次
codex-routing-detector --json out.json --full-ids
codex-routing-detector --wire                 # 使用 mitmproxy 进行数据包级抓包
codex-routing-detector --live                 # 在新窗口中监控 Codex CLI 会话
```

退出码：`0` 全部按请求响应，`2` 至少有一次被其他模型响应，`1` 无法完成检查或参数错误。

| 选项 | 说明 |
|---|---|
| `-m/--model MODEL` | 要检查的模型（可重复指定）。默认：`~/.codex/config.toml` 中的 `model`，否则为 `gpt-6.3-astra` |
| `--control MODEL` / `--no-control` | 一同检查的对照模型（默认 `gpt-5.6-sol`）。若对照正常而你的不正常，说明替换只针对你的模型 |
| `-e/--effort LEVEL` | 探测使用的 `model_reasoning_effort`，默认 `low` |
| `-t/--tier TIER` | 覆盖 `service_tier` |
| `-r/--repeat N` | 每次探测重复 N 次 |
| `--prompt TEXT` | 探测回合发送的提示词 |
| `--timeout SEC` | 单次探测超时时间（秒，默认 240） |
| `--codex PATH` | 指定 codex 可执行文件路径（也可设置 `CODEX_BIN`） |
| `--wire` | 使用 mitmproxy 代替 trace 日志 |
| `--live` / `--live-dir DIR` | 监控真实的 Codex CLI 会话；`--` 后的参数会透传给 codex |
| `--json FILE` / `--out DIR` / `--full-ids` | 输出 JSON 报告、指定原始日志目录、显示完整响应 ID |
| `--no-update-check` / `--no-auto-update` | 跳过更新检查 / 不自动替换 exe |
| `--version` | 打印工具版本号 |
</details>

<details>
<summary><b>所有判定状态</b></summary>

- `REROUTED`：服务器响应对象中的模型名与请求不同（同一模型的带日期快照视为匹配并记录备注）。
- `ok`：按请求响应且回合正常完成。
- `UNSUPPORTED`：服务器拒绝让当前账号使用该模型。
- `ERROR`：服务器返回了错误，例如 `server_is_overloaded`（"at capacity"）。
- `UNKNOWN`：无法确认模型（缺少 `model` 字段，或回合未完成）。
- `NO_DATA`：未捕获到任何 WebSocket 消息（未登录、API Key 模式、无网络，或使用了自定义 `model_provider`）。
</details>

<details>
<summary><b>工作原理</b></summary>

**检查** 会以 `RUST_LOG=tungstenite::protocol=trace,tungstenite::protocol::frame=off` 运行真正的 `codex exec`，让 Codex 内部的 WebSocket 库原样记录每条收到的服务器消息，然后读取 `response.created` / `response.completed` 中的 `response.model`。每次探测都在全新的只读临时会话中执行。

**Wire 模式** 通过 `CODEX_CA_CERTIFICATE` 向 Codex 传入一次性 CA 证书，在 Codex 前置运行 mitmproxy，不向系统安装任何证书。

**实时监控** 在 `127.0.0.1` 上运行内置 CONNECT 代理并生成仅本次会话有效的 CA 证书，原样转发所有字节，仅在内存中解码 responses WebSocket。
</details>

<details>
<summary><b>不使用本工具手动检测</b></summary>

PowerShell：

```
$env:RUST_LOG = 'tungstenite::protocol=trace,tungstenite::protocol::frame=off'
codex exec --ephemeral -s read-only --skip-git-repo-check -c model=gpt-6-astra "Reply with exactly the single word: pong" 2>&1 |
  Select-String -Pattern '"type":"response.completed".*?"model":"([^"]+)"' | ForEach-Object { $_.Matches[0].Groups[1].Value }
Remove-Item Env:RUST_LOG
```

bash / Git Bash：

```
RUST_LOG='tungstenite::protocol=trace,tungstenite::protocol::frame=off' codex exec --ephemeral -s read-only --skip-git-repo-check \
  -c model=gpt-6-astra "Reply with exactly the single word: pong" 2>&1 </dev/null \
  | grep -o '"type":"response.completed","response":{"id":"[^"]*"[^}]*"model":"[^"]*"' | grep -o '"model":"[^"]*"'
```

上述命令会分别打印预热和回合中实际提供响应的模型名。
</details>

## 💜 致谢

- 原项目：[darkdarkcocoa/codex-routing-detector](https://github.com/darkdarkcocoa/codex-routing-detector)。
- 薄荷色小侦探由 NovelAI Diffusion V5 绘制，并由 [`tools/make_idle_loop.py`](tools/make_idle_loop.py) 制作待机动画；详见 [`art/`](art/README.md)。
- 字体：NanumSquareRound、JetBrains Mono 和 Fredoka，均遵循 SIL Open Font License 1.1（[许可说明](docs/FONT-LICENSES.txt)）。
- 构建、测试与设计说明：[`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md)。
- [MIT 许可证](LICENSE)。

<p align="center"><sub>愿你的模型永远名副其实。🔍✨</sub></p>
