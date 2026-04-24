# b-mem

Agent memory management CLI for agentic coding harnesses.

## What it is

`b-mem` is a small CLI that agent harnesses can call from their hooks to **store** and **load** persistent memory across conversations. It is designed to support multiple providers — starting with [Claude Code](https://claude.com/claude-code) and [OpenCode](https://github.com/opencode-ai/opencode) — so the same memory store can be consumed by any agent that speaks `b-mem`.

## Two scopes, like skills

Memory can be written at either of two scopes:

- **Global** — per-user, lives outside any repository. Follows you across projects.
- **Project** — lives inside the current repository and is intended to be **checked into version control** so that every agent (and every teammate's agent) working in that repo starts with the same shared memory.

This mirrors the project/global split used by skills in Claude Code and OpenCode.

## Status

Early. This repository currently contains only the project skeleton — no CLI implementation yet. See issues for tracked work.

## License

[MIT](./LICENSE)
