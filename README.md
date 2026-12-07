# Tuwe-Issue-Skills

<p align="center">
  <img src="assets/logo.png" alt="base.tuwe.com" width="720">
</p>

TuweIssue 免费版发行技能发布包。在 Windows 上通过 https://base.tuwe.com 发行一份免费母版。示例邮箱是 `xxxx@yyyy.com`。

每个目录都带有说明书 `TuweIssue免费版发行示例.docx`。具体放置位置写在该目录的 `安装.txt`。完整对照见 `发布说明.txt`。

技能正文要求 Windows PowerShell 5.1，以及访问 https://base.tuwe.com。一次只发行一份正文或一个不超过 20MB 的文件。

## 读取 SKILL.md 的平台

把对应目录里的 `tuwe-issue` 文件夹复制到该平台的 skills 目录：

- grok
- claude
- cursor
- codex
- gemini-cli
- github-copilot
- chatgpt
- opencode

## 本地框架和其他客户端

| 目录 | 导入文件 |
| --- | --- |
| lmstudio | `tuwe-issue.preset.json` |
| ollama | `Modelfile` |
| jan | `assistant.json` |
| open-webui | `tuwe-issue.skill` |
| gpt4all | `system-prompt.txt` |
| anythingllm | `system-prompt.md` |
| cherry-studio | `system-prompt.md`，另附 `tuwe-issue` 文件夹 |
| continue | `tuwe-issue.md` |
| cline | `tuwe-issue.md` |
| roo-code | `tuwe-issue.md` |
| windsurf | `tuwe-issue.md`，另附 `tuwe-issue` 文件夹 |
| lobe-chat | `agent.json` |
| chatbox | `system-prompt.txt` |
| gemini-gem | `instructions.md` |

Ollama 的 `Modelfile` 第一行是 `replace-with-local-model`，创建前改成这台机器上已经安装的模型名。
