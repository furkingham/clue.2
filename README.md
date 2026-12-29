<div align="center">

<img src="docs/logo.png" width="240" alt="Clue logo: an amber ball of yarn on midnight blue">

# Clue

**See what your Claude agents know. Then change it.**

A live visual map of every Markdown file your agents read—on macOS, Linux, and Windows.

```bash
npx github:justbiar/clue
```

[![Tests](https://github.com/justbiar/clue/actions/workflows/test.yml/badge.svg)](https://github.com/justbiar/clue/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-f0a030.svg)](LICENSE)
![macOS, Linux, Windows](https://img.shields.io/badge/macOS%20%7C%20Linux%20%7C%20Windows-23273a.svg)
![Zero dependencies](https://img.shields.io/badge/npm_dependencies-0-23273a.svg)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-4caf7d.svg)](CONTRIBUTING.md)

[Install](#install) · [Features](#what-you-can-do) · [Usage](#usage) · [Privacy](#privacy) · [Contribute](#contribute) · [Türkçe](README.tr.md)

<img src="docs/map.webp" width="100%" alt="Live map: two agents at work, with glowing threads to the files they are reading and writing">

</div>

## Why

It starts with one `CLAUDE.md`. Then come `AGENTS.md`, rules, notes, and a memory folder. A few weeks later, it becomes hard to tell:

- Which files Claude loads when a session starts
- Which ones it opens only when needed
- Which ones are not referenced by any rule at all

Clue visualizes all three and lets you reorganize them by dragging a file. The name comes from *clew*, the ball of thread that led Theseus out of the labyrinth.

## What you can do

### See what is where

Every folder containing Markdown files is treated as an agent. The Overview shows what each one loads and highlights potential issues: agents starting without rules, broken links, and files exceeding your line limit.

<img src="docs/overview.webp" width="100%" alt="Overview page: four agents, each with a bar of always loaded, read when needed and not mentioned files">

### Decide what an agent sees

Drag a file between **Always loaded**, **Read when needed**, and **Hidden**. Set which one Claude should prioritize first. Each always-loaded file displays its line count and estimated token count, so you know the cost of a session before typing a word.

<img src="docs/agent.webp" width="100%" alt="Agent page with three columns: Always loaded, Read when needed, Hidden">

The same page lists the agent's skills, hooks, and MCP servers, indicating whether each comes from the project or your global setup.

<img src="docs/tools.webp" width="100%" alt="Skills, hooks and MCP servers of an agent, each marked Project, Only you or Global">

### Watch Claude work

The map tracks your active Claude Code sessions. When an agent accesses a file, the thread connecting them glows and an indicator above the file shows what is happening:

- **Reading**: a magnifying glass moves across the lines
- **Writing**: a pencil, along with the number of lines added and removed
- **Erasing**: an eraser, when a file is deleted or lines are removed

<img src="docs/map-actions.webp" width="100%" alt="The same moment in the Classic, Cute and Military styles: the agent reads PLAN, writes in NOTES and erases OLD-IDEAS">

Drag a file's anchor dot onto an agent to load it, or cut the thread to hide it.

Each pot shows who is working and with which model—Claude, Gemini, ChatGPT, or multiple tools side by side. Tools started in a folder not yet on the map get their own pot. Background commands launched by Claude are counted on the pot as well (macOS and Linux).

Switch the map to **Computer** view to see where Claude is currently active: files, Terminal, and apps on one side; websites like X, YouTube, GitHub, or Gemini on the other. The active location lights up, and clicking it reveals recent actions from the last 24 hours of your Claude Code sessions. Only site names, file names, search terms, and Claude's short notes are shown—never full URLs or commands.

Prefer a different look? Open the map, click **Map style** in the top-right corner, and choose one:

- **Classic**: plain cauldrons and glowing threads
- **Cute**: a meadow with little bots
- **Military**: a pixel art camp with couriers

In Cute and Military modes, characters walk to the file, read it, and carry a page back. Light and dark themes are configured separately in the top-right corner of the Overview. You can also [add your own style](CONTRIBUTING.md#add-a-map-style).

<img src="docs/map-styles.webp" width="100%" alt="Two map styles side by side: cute bots around a smiling pot, and pixel art couriers around a field kitchen">

### Hand off when Claude hits its limit

On the map, every agent is a cauldron that fills up with the context of its latest chat. Drag it onto **Gemini** or **ChatGPT** to continue the work there with the conversation history and always-loaded files. Click **See the exact text** to review everything being sent—you can exclude specific files or the entire chat.

*(Note: Because the other tool operates in the same folder, it can still access files you excluded.)*

You can also enable automatic hand-off without a preview: choose a target tool and a threshold (e.g., 99%). When Claude reaches that limit, the other tool takes over in the same chat. Automatic hand-off is off by default and works for chats inside Clue; for chats in the Claude app or terminal, Clue prompts you when the limit is hit.

To use hand-off, you need [Codex CLI](https://github.com/openai/codex) for ChatGPT, and Antigravity CLI (`agy`) or [Gemini CLI](https://github.com/google-gemini/gemini-cli) for Gemini signed in with your own account. Since Google discontinued Gemini CLI for personal accounts, use Antigravity unless you have an API key or a workspace account.

<img src="docs/handoff.webp" width="100%" alt="Hand off window: Gemini is selected, with the list of files that go along and the automatic setting">

### Edit files where they live

Click any paragraph to edit directly. Nothing is imported or copied into a database. Type `[[` to link to another file; moving a file automatically updates incoming links. Restore older versions anytime from **History**.

<img src="docs/editor.webp" width="100%" alt="Editing a CLAUDE.md file, with the files it links to listed below">

### Keep your chats in order

View your Claude chats and Code sessions in a single list. Search, archive, move sessions to another folder, or continue a copy inside Clue.

<img src="docs/chats.webp" width="100%" alt="Chat list with the Move to folder menu open">

### More features

- **Shared rules**: load a single rule across multiple agents; editing the original updates every copy
- **Ask Claude**: query your rules in a read-only chat, or allow Claude to edit them directly
- **Flexible input**: pick the exact model and effort level, attach files, or use voice input
- **Run modes**: let Claude work in the agent's folder, on a new Git branch in a separate copy, or in the cloud *(voice and cloud require macOS or Linux)*
- **Background tasks**: monitor commands Claude leaves running, including status, failures, and output
- **Custom icons**: assign custom icons to agents, folders, and files
- **Themes & Languages**: Light/Dark theme and English/Turkish UI (follows system defaults or your Overview selection)

## Usage

Track your 5-hour and weekly usage limits, daily token consumption, and breakdowns by model, agent, and chat. Clue also displays estimated costs at API list prices *(note: with a subscription, you are not billed per token)*.

**Did Claude really use it?** lists the skills, plugins, MCP servers, and hooks that actually ran—along with how often they ran and which installed ones were never used. You can remove unused items directly from there: Clue confirms first, moves skill folders to the Trash, and removes plugins or MCP servers via Claude Code's own CLI. It also compares tokens per reply 14 days before and after the first run (treat this as a rough hint rather than strict proof, as your models or tasks may have changed).

All metrics are calculated locally from the records kept by Claude Code and Codex. Codex token counts are displayed without cost estimates.

## Install

### Try it in the browser

Works on macOS, Linux, and Windows. Requires [Node.js 22+](https://nodejs.org) and `git`.

```bash
npx github:justbiar/clue           # the folder you are in
npx github:justbiar/clue ~/code    # every project in a folder
```

Your browser will open automatically with the map. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop the server. Run with `--help` to view available options. Chatting with Claude inside Clue also requires [Claude Code](https://code.claude.com/docs).

Linux and Windows support is new—if something looks off, please [open an issue](https://github.com/justbiar/clue/issues). On Linux, deleting files requires `gio` or `trash-cli`.

### Mac app

For a standalone desktop window displaying folders on your Desktop. Requires macOS 13+, Node.js 22+, Claude Code, and the Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone [https://github.com/justbiar/clue.git](https://github.com/justbiar/clue.git)
cd clue
./mac/kur.sh
```

This builds `Clue.app` in `~/Applications` and places a shortcut on your Desktop. The app runs directly from the cloned folder—keep it in place, or re-run the script if you move it.

**Update:** run `git pull && ./mac/kur.sh`, then restart Clue.

### Shortcuts

In the browser on Linux and Windows, use <kbd>Ctrl</kbd> instead of <kbd>⌘</kbd>. Overview/Map switching, the sidebar toggle, and Ask Claude shortcuts are available in the Mac app only.

| Keys | Action |
|---|---|
| <kbd>⌘</kbd> <kbd>K</kbd> | Search or jump to a file |
| <kbd>⌘</kbd> <kbd>N</kbd> | New file |
| <kbd>⌘</kbd> <kbd>1</kbd> / <kbd>⌘</kbd> <kbd>2</kbd> | Overview / Map |
| <kbd>⌘</kbd> <kbd>[</kbd> / <kbd>⌘</kbd> <kbd>]</kbd> | Back / Forward |
| <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>S</kbd> | Show or hide the sidebar |
| <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>C</kbd> | Ask Claude |
| <kbd>⌃</kbd> <kbd>`</kbd> | Show or hide the terminal (macOS and Linux) |
| <kbd>?</kbd> | Show shortcuts list (when outside a text field) |

## How it works

Clue does not invent a proprietary format. It writes standard settings that Claude Code already understands:

| You choose | Clue writes |
|---|---|
| Always loaded | an `@path` line in the folder's `.claude/rules/defter.md` |
| Read when needed | removes that line, or adds an auto-loaded file to `claudeMdExcludes` |
| Hidden | a `Read` deny rule and `claudeMdExcludes` in `.claude/settings.local.json` |
| A rule from another folder | a synced copy in `.claude/rules/defter-ortak/` |

Good to know:

- Changes take effect starting from your next Claude session.
- These settings apply to Claude Code only; other tools do not read them.
- **Hidden is not a vault.** If Claude searches an entire folder via a terminal command, it may still read parts of a hidden file. Do not store passwords in Markdown files.
- Token counts are rough estimates (character count divided by 4).

Under the hood: plain Node.js on the server, plain ES modules on the client, and a lightweight Swift wrapper on macOS. See the code map in [CONTRIBUTING.md](CONTRIBUTING.md).

## Privacy

- The server listens on `127.0.0.1` only. No accounts, no telemetry.
- Your files remain in place. History and settings are stored in `~/Library/Application Support/Clue` on macOS, `~/.local/share/clue` on Linux, and `%APPDATA%\Clue` on Windows.
- The chat panel runs your local `claude` CLI, so messages go directly to Anthropic just like any Claude Code session.
- Voice input uses Claude Code's built-in `/voice` feature. The microphone is active only while the button is red, audio goes directly to Anthropic, and Clue never stores it. Cloud tasks run on Anthropic's servers using that folder's GitHub repository.
- Hand-offs send the previewed text (along with selected files and chat history) to OpenAI or Google via your own account. Common API key formats are redacted first, though you should still check for sensitive details. Hidden files are excluded, and the target tool is instructed not to open them.
- Chat lists are read from the local files maintained by the Claude desktop app. Clue operates read-only unless you use "Archive in Claude too," which appends a small marker next to the transcript.
- Because these internal formats are undocumented, Claude app updates may temporarily break chat listings until Clue catches up.

## Contribute

Clue is young and there is plenty to build: [your language](CONTRIBUTING.md#add-a-language), support for other agents (Codex, Gemini), local models via Ollama, and subagent management.

1. Pick an [open issue](https://github.com/justbiar/clue/issues)—those labeled [`good first issue`](https://github.com/justbiar/clue/labels/good%20first%20issue) are small and self-contained.
2. Leave a comment so others know you are working on it.
3. Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a pull request.

Bug reports and ideas are always welcome. Internal code identifiers are in Turkish, but you do not need to speak Turkish to contribute—the guide includes a short glossary.

Thanks to [everyone who has contributed](https://github.com/justbiar/clue/graphs/contributors).

## License

[MIT](LICENSE). Bundles [marked](https://github.com/markedjs/marked), under [its own license](public/vendor/marked-LICENSE).

Clue is an independent project. It is not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.
