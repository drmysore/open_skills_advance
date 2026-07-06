---
name: kunchenguid-gsh
description: Generative shell — POSIX-compatible REPL with built-in AI agents, agentic scripting language, and model-agnostic LLM integration. From kunchenguid/gsh (397 stars). Use when building agent-native shells, composing agent workflows, or integrating LLMs into shell pipelines.
---

# kunchenguid-gsh — Generative Shell

Based on [kunchenguid/gsh](https://github.com/kunchenguid/gsh) (397 stars).
A battery-included, POSIX-compatible, Generative Shell with built-in agents.

## Core Concept

gsh is a shell where AI agents are first-class citizens. You can interact with your shell using natural language, compose intelligent agents with a scripting language, and delegate to external agents via ACP — all while keeping standard POSIX shell compatibility.

## Key Features

### 1. POSIX-Compatible REPL
You don't need to completely change how you use your shell. Command history, auto-suggestion, and syntax highlighting work out of the box.

### 2. Built-in Agents
Agents are first-class citizens. Interact with your shell using natural language with the `#` prefix:
```bash
gsh> # look at my unstaged changes and write test cases for them
```

### 3. Model Agnostic
Use any LLM provider or model, including local LLMs via Ollama.

### 4. Agentic Scripting Language
Compose intelligent agents and deterministic workflows:

```gsh
#!/usr/bin/env gsh

agent CommitWriter {
    model: gsh.models.workhorse,
    systemPrompt: "Write concise, conventional commit messages. Output only the message.",
}

diff = exec("git diff --cached")
if (diff.stdout == "") {
    print("No staged changes")
} else {
    result = diff.stdout | CommitWriter
    print(result.lastMessage.content)
}
```

### 5. External Agents via ACP
Delegate to powerful external agents:

```gsh
# ~/.gsh/repl.gsh
acp ClaudeCode {
  command: "npx",
  args: ["-y", "@zed-industries/claude-code-acp"],
}

tool mentionClaude(ctx, next) {
  if (ctx.input.includes("@claude")) {
    __claudeCodeSession = ctx.input | ClaudeCode
    return { handled: true }
  }
  return next(ctx)
}

gsh.use("command.input", mentionClaude)
```

Then: `gsh> @claude Please analyze the current directory and suggest improvements.`

### 6. Generative Command Suggestions
gsh automatically completes the next command you're likely to run based on context and history.

## Install

```sh
# Check the latest install instructions at:
# https://github.com/kunchenguid/gsh
```

## Agent Capabilities

Agents in gsh can:
- Run shell commands and analyze output
- Search, read, and modify files
- Use custom MCP servers
- Maintain conversation context across multiple turns

## Configuration

```sh
# ~/.gsh/repl.gsh — gsh-specific features (models, agents, prompts, middleware)
# ~/.gshrc — POSIX-compatible config (still works, but no gsh-specific features)
```

## Integration with Vibe Coding IDEs

Add to your AGENTS.md:
```
For shell-based agent workflows, consider the gsh pattern:
- Agents are first-class shell citizens with natural language (#) prefix
- Compose agentic scripts that pipe shell output to LLMs
- Delegate to external agents via ACP (@mention pattern)
- Model-agnostic: works with local Ollama or remote OpenAI-compatible APIs
```

## Key Patterns

### Pattern 1: Pipe Shell to Agent
```gsh
diff = exec("git diff --cached")
result = diff.stdout | CommitWriter
```

### Pattern 2: Agent Chat in Shell
```bash
gsh> # find all TODO comments and create GitHub issues for them
```

### Pattern 3: External Agent Delegation
```bash
gsh> @claude refactor the authentication module to use the new pattern
```

### Pattern 4: Middleware Hooks
```gsh
gsh.use("command.input", myMiddleware)
gsh.use("command.output", myOutputHook)
```

## Source

- Repo: https://github.com/kunchenguid/gsh
- Docs: https://github.com/kunchenguid/gsh/tree/main/docs
- License: GPL-3.0
