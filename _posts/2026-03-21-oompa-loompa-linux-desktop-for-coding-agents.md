---
title: "Oompa Loompa: A Linux Desktop Container for Coding Agents"
---

# Oompa Loompa: A Linux Desktop Container for Coding Agents

![Oompa Loompa](/assets/oompa-loompa.png)

> Oompa Loompa, do-ba-dee-doo. Put four AI agents in a container for you. Claude, Copilot, Codex, Gemini too -- they'll code your app while you go get food.

[Oompa Loompa](https://github.com/catinthesack/Oompa-Loompa) is a Podman container that bundles four coding agent CLIs -- Claude Code, GitHub Copilot CLI, OpenAI Codex CLI, and Google Gemini CLI -- inside a full Linux desktop environment with Fluxbox, noVNC, and browsers.

![Claude Code running inside Oompa Loompa via noVNC](/assets/oompa-loompa-desktop.png)
*Claude Code running inside the container, accessed via noVNC*

## Why

AI coding agents need a sandbox. You don't want them running `rm -rf` on your host or installing random packages into your system Python. A container gives them a disposable environment where they can do whatever they want -- install dependencies, spawn processes, open browsers -- without touching your machine.

The desktop environment means agents that need a browser (for testing, screenshots, or Playwright) get one. You can watch what they're doing via VNC or noVNC in your browser, or just let them run headless and check on them later.

## What's Inside

- **Claude Code** -- Anthropic's CLI agent
- **GitHub Copilot CLI** -- GitHub's agent
- **OpenAI Codex CLI** -- OpenAI's agent
- **Google Gemini CLI** -- Google's agent
- **Fluxbox** desktop with noVNC (browser-based) and VNC access
- **Chromium + Firefox** for web testing
- **tmux** sessions for each agent, attachable from the host

## Quick Start

```bash
# Build
podman build -t oompa-loompa -f Containerfile .

# Run interactively
podman run -it --rm \
  -p 6080:6080 \
  -v "$(pwd)":/workspace \
  -e CLAUDE_CODE_OAUTH_TOKEN="sk-..." \
  oompa-loompa
```

Open `http://localhost:6080/vnc.html` for the desktop.

## Run All Agents with a Prompt

Pass a prompt and all authenticated agents run in parallel:

```bash
podman run -it --rm \
  -e ANTHROPIC_API_KEY="..." \
  -e OPENAI_API_KEY="..." \
  -e GITHUB_TOKEN="..." \
  -e GEMINI_API_KEY="..." \
  oompa-loompa "build a todo app in React"
```

Or target a specific agent:

```bash
podman run -it --rm -e ANTHROPIC_API_KEY="..." oompa-loompa claude "build a todo app"
```

## Attach from the Host

No need to use the VNC desktop -- attach to any agent's tmux session directly:

```bash
podman exec -it oompa-loompa tmux a -t claude
podman exec -it oompa-loompa tmux a -t copilot
podman exec -it oompa-loompa tmux a -t codex
podman exec -it oompa-loompa tmux a -t gemini
```

Detach with `Ctrl+B D`. The agent continues running in the background.

## Authentication

Each agent uses your own subscription. Pass tokens via environment variables (recommended) or authenticate interactively inside the container. The README covers all options in detail, including OAuth tokens, API keys, and config file mounts for each agent.

## Companion: avm for macOS VMs

Oompa Loompa gives you a Linux sandbox. If you need a macOS sandbox instead -- with hardware-accelerated video encoding -- check out [avm](/hardware-video-encoding-macos-vms/), which runs headless macOS VMs on Apple Silicon with paravirtualized VideoToolbox.

---

The source is at [github.com/catinthesack/Oompa-Loompa](https://github.com/catinthesack/Oompa-Loompa).
