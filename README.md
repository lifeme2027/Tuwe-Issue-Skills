# Tuwe-Issue-Skills

<p align="center">
  <img src="assets/logo.png" alt="base.tuwe.com" width="720">
</p>

Skill packages for issuing a TuweIssue master on Windows through https://base.tuwe.com. Free and standard use a verified mailbox. Pro uses the member session after kasnet-wallet signs the site's exact message. The sample mailbox is `xxxx@yyyy.com`.

Each directory includes `tuwe-issue-free-example.docx` and `tuwe-issue-pro-example.docx`. The install path for that client is in `INSTALL.txt`. The full list is in `PACKAGES.txt`.

The skill needs Windows PowerShell 5.1 and access to https://base.tuwe.com. A pro issue also needs kasnet-wallet on this PC. Free and standard send one text body or one file. Pro sends one text body or up to 10 files. One work is at most 20MB.

Version 1.0.2.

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
