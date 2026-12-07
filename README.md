# Tuwe-Issue-Skills

<p align="center">
  <img src="assets/logo.png" alt="base.tuwe.com" width="720">
</p>

Skill packages for issuing one TuweIssue free master on Windows through https://base.tuwe.com. The sample mailbox is `xxxx@yyyy.com`.

Each directory includes the guide `tuwe-issue-free-example.docx`. The install path for that client is in `INSTALL.txt`. The full list is in `PACKAGES.txt`.

The skill needs Windows PowerShell 5.1 and access to https://base.tuwe.com. One request issues one text body, or one file of at most 20MB.

## Clients that read SKILL.md

Copy the `tuwe-issue` folder from the matching directory into that client's skills directory:

- grok
- claude
- cursor
- codex
- gemini-cli
- github-copilot
- chatgpt
- opencode

## Local apps and other clients

| Directory | File to import |
| --- | --- |
| lmstudio | `tuwe-issue.preset.json` |
| ollama | `Modelfile` |
| jan | `assistant.json` |
| open-webui | `tuwe-issue.skill` |
| gpt4all | `system-prompt.txt` |
| anythingllm | `system-prompt.md` |
| cherry-studio | `system-prompt.md`, plus the `tuwe-issue` folder |
| continue | `tuwe-issue.md` |
| cline | `tuwe-issue.md` |
| roo-code | `tuwe-issue.md` |
| windsurf | `tuwe-issue.md`, plus the `tuwe-issue` folder |
| lobe-chat | `agent.json` |
| chatbox | `system-prompt.txt` |
| gemini-gem | `instructions.md` |

The first line of the Ollama `Modelfile` is `replace-with-local-model`. Replace it with a model already installed on this machine before you create the model.
