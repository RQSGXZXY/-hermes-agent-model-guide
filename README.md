# Hermes Agent 模型切换指南

Hermes Agent（由 Nous Research 开发）是一个开源的终端 AI 智能体。本文档详细介绍了在 Hermes Agent 中切换模型的多种方式。

---

## 目录

- [方法一：终端命令 `hermes model`（交互式，推荐）](#方法一终端命令-hermes-model交互式推荐)
- [方法二：CLI 参数启动（单次生效）](#方法二cli-参数启动单次生效)
- [方法三：修改配置文件（持久生效）](#方法三修改配置文件持久生效)
- [方法四：配置多模型 + 后备模型](#方法四配置多模型--后备模型)
- [配置文件详解](#配置文件详解)
- [支持的服务商列表](#支持的服务商列表)
- [配置优先级](#配置优先级)
- [常见问题排查](#常见问题排查)

---

## 方法一：终端命令 `hermes model`（交互式，推荐）

在终端中运行以下命令，进入交互式向导：

```bash
hermes model
```

向导会依次引导你：

1. 选择目标服务商（OpenRouter、Anthropic、OpenAI、Ollama 等）
2. 输入 API Key（如果需要）
3. 选择具体模型
4. 自动写入 `~/.hermes/config.yaml`，**持久生效**

---

## 方法二：CLI 参数启动（单次生效）

适合临时测试不同模型，不修改配置文件。

```bash
hermes --model "openrouter/anthropic/claude-opus-4"
hermes chat -m "deepseek/deepseek-v4-flash"
hermes chat -m "gpt-5.4" --provider openai-codex
```

---

## 方法三：修改配置文件（持久生效）

### 通过命令设置

```bash
# 设置服务商
hermes config set model.provider openrouter

# 设置默认模型
hermes config set model.default "anthropic/claude-opus-4"

# 设置 API 地址
hermes config set model.base_url "https://openrouter.ai/api/v1"
```

### 直接编辑配置文件

```bash
hermes config edit
```

这会打开 `~/.hermes/config.yaml`，核心结构如下：

```yaml
model:
  default: "anthropic/claude-opus-4"   # 模型名称
  provider: "openrouter"               # 服务商
  base_url: "https://openrouter.ai/api/v1"  # API 地址
```

### 本地模型配置（Ollama、LM Studio 等）

```yaml
model:
  provider: "custom"         # 也可用 "ollama"、"lmstudio"、"vllm"、"llamacpp"
  base_url: "http://localhost:11434/v1"  # Ollama 示例
  default: "llama3.2"
```

---

## 方法四：配置多模型 + 后备模型

可以为不同场景配置不同模型，并在主模型失败时自动降级：

```yaml
# 主模型
model:
  provider: deepseek
  default: deepseek-v4-pro
  base_url: https://api.deepseek.com/v1
  thinking:
    type: enabled           # 启用思维链
  reasoning_effort: high

# 辅助任务（用便宜模型处理简单操作）
auxiliary:
  default:
    provider: deepseek
    model: deepseek-v4-flash

# 主模型失败时自动降级
fallback:
  provider: openrouter
  model: deepseek/deepseek-v4-flash
```

---

## 配置文件详解

| 文件 | 用途 |
|------|------|
| `~/.hermes/config.yaml` | 主配置文件 — 模型、服务商、终端后端、工具、TTS |
| `~/.hermes/.env` | API Key 和密钥（自动设置 600 权限） |
| `~/.hermes/state.db` | SQLite 数据库，用于跨会话记忆 |

> **安全提醒**：切勿将 API Key 直接写入 `config.yaml`，始终使用 `.env` 文件。

---

## 支持的服务商列表

| 服务商 | 配置值 | 所需环境变量 |
|--------|--------|-------------|
| 自动检测 | `auto` | （根据凭证自动判断） |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` |
| OpenAI Codex | `openai-codex` | （通过 `hermes auth` 配置） |
| OpenAI | `openai` | `OPENAI_API_KEY` |
| GitHub Copilot | `copilot` | `GITHUB_TOKEN` |
| Google Gemini | `gemini` | `GOOGLE_API_KEY` / `GEMINI_API_KEY` |
| DeepSeek | `deepseek` | `DEEPSEEK_API_KEY` |
| Nous Portal | `nous` / `nous-api` | OAuth 或 `NOUS_API_KEY` |
| 自定义（本地等） | `custom` | （视情况而定） |
| Ollama Cloud | `ollama-cloud` | `OLLAMA_API_KEY` |
| MiniMax | `minimax` / `minimax-cn` | `MINIMAX_API_KEY` |
| Kimi/Moonshot | `kimi-coding` | `KIMI_API_KEY` |
| 智谱 GLM | `zai` | `GLM_API_KEY` |
| Hugging Face | `huggingface` | `HF_TOKEN` |
| NVIDIA NIM | `nvidia` | `NVIDIA_API_KEY` |

---

## 配置优先级

```
CLI 参数（--model）  >  config.yaml  >  .env 默认值
（单次生效）            （持久生效）       （兜底）
```

三种切换方式对比：

| 方式 | 命令 | 持久化 | 能否添加新服务商 |
|------|------|--------|----------------|
| 终端命令 | `hermes model` | 是 | 是 |
| CLI 参数 | `hermes --model xxx` | 否（单次） | 否 |
| 修改配置 | `hermes config set` | 是 | 是 |
| 直接编辑文件 | `hermes config edit` | 是 | 是 |

---

## 常见问题排查

模型切换不生效时，使用以下命令诊断：

```bash
hermes config       # 查看当前实际生效的配置
hermes doctor       # 诊断配置健康状态
```

---

## 参考资源

- [Hermes Agent GitHub 仓库](https://github.com/NousResearch/hermes-agent)
- [Feature: Add /model command to switch models within an active session](https://github.com/NousResearch/hermes-agent/issues/5999)
- [Unsloth Documentation - Hermes Agent](https://unsloth.ai/docs/integrations/hermes-agent)
