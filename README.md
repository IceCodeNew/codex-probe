# codex-probe

一个零外部依赖（仅依赖 Python 标准库）的 Codex 服务端状态自测脚本。

通过向 Codex Responses API 发送两个最小请求（纯文本 + 音频 Base64），检查社区讨论的常见异常信号：

1. **服务端返回的 `response.top_p`**：正常通常为 `1.0`；若偏离为 `0.98` 等值则标记为疑似降智。
2. **音频输入支持 (`input_audio`)**：在内存中生成一段 0.5 秒 WAV 音频（440Hz→880Hz 双音）以 Base64 `data:audio/wav;base64,...` 发送，检测服务端是否正常接受并识别音频。

> **说明**：`top_p` 与音频支持检测均来自社区自测经验，结果仅供参考，不代表官方状态声明。本脚本默认只读取本机 `~/.codex/auth.json` 中的登录凭证发往官方接口，不会输出或上传任何密钥信息。

## 环境要求

- Python 3.9+（仅使用标准库，无需 `pip install`）
- 本机已登录 Codex CLI（存在 `~/.codex/auth.json`）

## 使用方法

```bash
# 默认请求 gpt-6.3-astra (reasoning effort = low) + 内置 0.5s WAV
python3 codex_probe.py

# 指定 reasoning effort 或模型
python3 codex_probe.py --effort xhigh
python3 codex_probe.py --model gpt-6.3-astra

# 使用自定义本地音频文件 (.wav / .mp3 / .m4a / .ogg / .webm)
python3 codex_probe.py --audio /path/to/sample.wav

# 输出原始 JSON（便于脚本集成或定时监控）
python3 codex_probe.py --json

# 禁用/强制终端配色
python3 codex_probe.py --no-color
python3 codex_probe.py --color
```

### 全部参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--model` | `gpt-6.3-astra` | 目标模型名称 |
| `--effort` | `low` | `reasoning.effort` 档位 |
| `--endpoint` | `https://chatgpt.com/backend-api/codex/responses` | Responses API 地址 |
| `--auth` | `~/.codex/auth.json` | Codex 凭证文件路径 |
| `--audio` | 内置生成 0.5s WAV | 自定义音频文件路径 |
| `--timeout` | `30` | 单次请求超时秒数 |
| `--json` | `false` | 输出原始 JSON 结果 |
| `--no-color` / `--color` | 自动检测 TTY | 控制 ANSI 终端配色 |

## 输出示例

```text
╭─ Codex 自测报告 ─────────────────────────────────────────────────────╮
│ 时间 2026-12-23 22:40:58    模型 gpt-6.3-astra (low)                 │
│ 账号 plan=prolite · limit=premium · 周额度已用=29% · 节点=LAX        │
├──────────────────────────────────────────────────────────────────────┤
│ [1] 文本探针 (Text)  ✓ PASS  HTTP 200 · 2910 ms                      │
│     top_p  1.0 (正常)   temp 1.0   tier default                      │
│     用量   in=15 out=6 total=21                                      │
│     回复   OK.                                                       │
│                                                                      │
│ [2] 音频探针 (Audio Base64)  ✓ PASS  HTTP 200 · 3518 ms              │
│     载荷   builtin wav 0.5s (16044 B)                                │
│     top_p  1.0 (正常)   temp 1.0   tier default                      │
│     用量   in=54 out=13 total=67                                     │
│     回复   A short, high-pitched electronic beep.                    │
├──────────────────────────────────────────────────────────────────────┤
│ ● 结论  正常（top_p=1.0 且音频输入受支持）                           │
╰──────────────────────────────────────────────────────────────────────╯
```

## 退出码

- `0`：`top_p == 1.0` 且音频输入正常
- `1`：疑似降智（`top_p` 偏离或音频被拒）或请求失败
- `2`：本地初始化失败（如找不到 `auth.json`）

## License

[MIT](./LICENSE)
