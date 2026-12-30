# Claude Code Playbook

I'm Alec Foster, Chief Agent Officer & Responsible AI Lead at the Marketing + Media Alliance (MMA). This is the Claude Code setup I run every day, written for experienced users and for people configuring Claude Code for a team: the architecture, the settings and the reasons behind them, the multi-model routing, and 37 lessons that each cost something to learn. It is extracted from my private setup notes with everything organization-specific removed. Facts are dated: version-sensitive claims carry the version and date they were checked, and the baseline is Claude Code 2.1.286 and codex-cli 0.159.2 on 2026-09-30. The multi-model section was rechecked on 2026-12-06 with Claude Code 2.1.337, codex-cli 0.169.0, agy 1.5.25, and grok 1.0.100. The cmux section and the model catalog were added on 2026-12-20 (cmux 0.65.2, codex-cli 0.178.0). Models, commands, and the multi-model section were rechecked on 2026-12-30 with Claude Code 2.1.358, codex-cli 0.180.0, agy 1.6.6, and grok 2.0.31.

A styled version with a section map lives at [alecfoster.com/tools/claude-code-playbook](https://www.alecfoster.com/tools/claude-code-playbook); this repo is the source of truth. More at [alecfoster.com](https://www.alecfoster.com).

## Install the tools from this playbook

Most rows are one command. `claude plugin install ... --marketplace` needs Claude Code 2.1.275 or later.

| What you get | Claude Code | Codex |
|---|---|---|
| [Delegation kit](https://github.com/alectivism/cross-model-agent-delegation): hands work to Codex, Gemini, and Grok, runs a second Claude login, keeps the model catalog, and holds the slash commands the model types into its own session ([multi-model section](#multi-model-orchestration-codex-gemini-grok-and-quota-routing)) | `claude plugin install cross-model-delegation --marketplace alectivism/cross-model-agent-delegation` | `codex plugin marketplace add alectivism/cross-model-agent-delegation && codex plugin add cross-model-delegation@cross-model-agent-delegation` |
| One chat that runs your other chats. Skills: `orchestrator` (keeps numbered questions waiting on you, its workers, and a log), `agent-chats` (opens, reads, messages, waits for, and closes other agent chats in cmux; macOS with cmux 0.65 or later), `home-chat` (lists the chats waiting on you, no cmux needed), `handoff` (a decision log that survives a closed chat) | `claude plugin install chat-orchestrator --marketplace alectivism/cross-model-agent-delegation` | `codex plugin marketplace add alectivism/cross-model-agent-delegation && codex plugin add chat-orchestrator@cross-model-agent-delegation` |
| Guards that block risky commands and key leaks | `claude plugin install agent-guards --marketplace alectivism/cross-model-agent-delegation` | `codex plugin marketplace add alectivism/cross-model-agent-delegation && codex plugin add agent-guards@cross-model-agent-delegation` |
| Prompt extras: the last reply survives a compaction, a list of background commands above the prompt, thumbnails of pasted images | `claude plugin install prompt-extras --marketplace alectivism/cross-model-agent-delegation` | Claude Code only |
| Codex or ChatGPT that hands work to Claude (its main home is Codex) | `claude plugin install delegate-to-claude --marketplace alectivism/cross-model-agent-delegation` | `codex plugin marketplace add alectivism/cross-model-agent-delegation && codex plugin add delegate-to-claude@cross-model-agent-delegation` |
| Office skills for organizations: [organization-ai-skills](https://github.com/alectivism/organization-ai-skills), 32 skills in 6 plugins per app; these commands install `org-research` | `claude plugin install org-research --marketplace alectivism/organization-ai-skills` | `codex plugin marketplace add alectivism/organization-ai-skills && codex plugin add org-research@organization-ai-skills` |
| [Agent Launcher](https://github.com/alectivism/agent-launcher): an Alfred workflow and four cmux sidebars ([cmux section](#cmux-sidebars-a-launcher-and-commands-the-model-types)) | Install steps in its README | Install steps in its README |
| [MAVEN](https://github.com/alectivism/maven-template): my AI chief-of-staff template for Claude Code | Use the template on GitHub | |

To take one skill into any agent, run `npx skills add alectivism/cross-model-agent-delegation --skill <name>`. That route copies the skill only: no hooks, agents or panes.

## Contents

1. [Install the tools from this playbook](#install-the-tools-from-this-playbook)
2. [Operating principles](#operating-principles)
3. [Three-layer architecture: personal repo, team template, org plugin](#three-layer-architecture-personal-repo-team-template-org-plugin)
4. [Configuration layout and key settings](#configuration-layout-and-key-settings)
5. [MCP strategy: connectors, local servers, and context cost](#mcp-strategy-connectors-local-servers-and-context-cost)
6. [Per-project MCP defaults, and letting Claude turn servers on](#per-project-mcp-defaults-and-letting-claude-turn-servers-on)
7. [Multi-model orchestration: Codex, Gemini, Grok, and quota routing](#multi-model-orchestration-codex-gemini-grok-and-quota-routing)
8. [Skills: loading, descriptions, and retirement](#skills-loading-descriptions-and-retirement)
9. [Subagents: model pinning, return formats, and nesting](#subagents-model-pinning-return-formats-and-nesting)
10. [Rules, skills, and hooks as enforcement layers](#rules-skills-and-hooks-as-enforcement-layers)
11. [Permissions, secrets, and the security model](#permissions-secrets-and-the-security-model)
12. [Statusline for rate limits and context](#statusline-for-rate-limits-and-context)
13. [Remote control, notifications, and agent teams](#remote-control-notifications-and-agent-teams)
14. [cmux: sidebars, a launcher, and commands the model types](#cmux-sidebars-a-launcher-and-commands-the-model-types)
15. [Memory and session continuity](#memory-and-session-continuity)
16. [Verification and adversarial review](#verification-and-adversarial-review)
17. [Lessons learned](#lessons-learned)
18. [License](#license)

---

## Operating principles

I treat Claude Code as an operating layer that sits between me and every tool I use: email, calendar, task tracking, web research, drafting, code, and automation. The goal is one interface and no context switching. Five principles shape everything below:

- **One interface:** email, chat, tasks, documents, research, and code are all reachable from the same terminal session through MCP servers and CLIs.
- **Context persists:** Claude Code's auto-memory (a `MEMORY.md` index plus one file per fact) carries preferences and project facts between sessions, and a task tracker carries active work. I re-explain nothing.
- **Proactive surfacing:** a daily-briefing skill pulls new mail, unanswered sent mail, the calendar, and open commitments into one ranked list before I ask.
- **Parallel by default:** independent tasks go to subagents in one message, and the agent that researches a piece of content also writes it.
- **Several model families:** Claude orchestrates; GPT (through the Codex CLI), Gemini (through the Antigravity CLI), and Grok handle cross-family review, large-file synthesis, and live web research.

## Three-layer architecture: personal repo, team template, org plugin

The pattern serves three audiences, and each gets its own layer:

```
Personal assistant repo (full integrations, private)
  |
  |-- sync, strip private detail --> Team template (public, for power users)
  |
  |-- sync, strip private detail --> Org plugin marketplace (distributed through the Claude admin console)
```

- **Personal assistant repo:** my working instance. About 22 local MCP servers plus about 40 claude.ai connectors, auto-memory, multi-model CLI access, and auto-mode permissions with a curated allowlist. It is a git repo with a `CLAUDE.md`, a `.claude/rules/` folder of auto-loaded rules, project skills, and slash commands.
- **Team template:** a public GitHub template (mine is [MAVEN](https://github.com/alectivism/maven-template)) that a colleague clones to get org context, brand rules, and a set of skills, with a setup script. It bundles no integrations; each person adds their own.
- **Org plugin marketplace:** a private plugin repo that an admin can distribute to staff through the Claude organization admin console. It holds skills with org-specific substance that staff cannot easily reproduce, plus org-defined subagents so everyone delegates to the same pinned targets. Generic drafting skills stay out of it; people build those for themselves with the skill-creator.

**Two-branch context model:** the personal layer holds operational detail (file-share paths, channel IDs, integration configs). The outer layers get the same org facts with that detail removed, because staff do not have the same tools and a path they cannot open wastes their context and confuses the model. Changes flow personal-first, then outward, scrubbed on the way.

## Configuration layout and key settings

Configuration lives at two levels.

### User level: `~/.claude/`

```
~/.claude/
  CLAUDE.md              # Communication style, safety rules, delegation policy
  settings.json          # Plugins, permissions, hooks, effort, statusline, env flags
  settings.local.json    # Machine-local allowlist and skill overrides (not synced)
  remote-settings.json   # Cached copy of server-managed org settings (written by Claude Code)
  keybindings.json       # Custom key bindings
  agents/                # Shared subagents, each pinning model and effort
  hooks/                 # PreToolUse guards (blocked tools, git push, attribution, large reads)
  scripts/
    mcp-profile.sh       # SessionStart hook: detect project type, toggle MCPs and plugins
    mcp-profiles.conf    # Directory-to-profile overrides
    quota-probe.sh       # Prints the QUOTA routing line each turn
    statusline.sh        # Two-line statusline
  mcp-servers/           # Custom MCP server code (thin API wrappers)
  skills/                # User-level skills available in every project
  projects/              # Per-project auto-memory directories
```

MCP server definitions live in `~/.claude.json`, which Claude Code writes when you run `claude mcp add`.

### Project level: `<repo>/.claude/`

```
<repo>/.claude/
  rules/                 # Auto-loaded every session: small, focused files
  skills/                # On-demand project skills
  commands/              # Slash commands
  agents/                # Project-scoped subagents
```

Rules files hold short always-on guardrails (naming, voice, routing). Long reference material goes in skills, which load only when relevant.

### Key settings in `settings.json`

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "70",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000"
  },
  "permissions": { "defaultMode": "auto", "allow": ["..."], "deny": ["..."] },
  "effortLevel": "medium",
  "tui": "fullscreen",
  "theme": "auto",
  "teammateMode": "auto",
  "remoteControlAtStartup": true,
  "agentPushNotifEnabled": true,
  "awaySummaryEnabled": false,
  "autoDreamEnabled": true,
  "statusLine": { "type": "command", "command": "~/.claude/scripts/statusline.sh" }
}
```

What each one buys:

- **`permissions.defaultMode: auto`:** runs everything on the curated `allow` list without a prompt, hard-blocks the `deny` list, and lets the auto-mode classifier decide the rest. See [Permissions](#permissions-secrets-and-the-security-model).
- **`effortLevel: medium`:** I ran `xhigh`, then `high`, and reverted to `medium` on 2026-08-03. High effort on Opus 5 made ordinary work worse: it over-planned bounded tasks, added scope nobody asked for, and revised correct first answers. Raise effort per task with `/effort`; agents that need depth pin `effort: high` in their own frontmatter, which survives the global default.
- **Model:** set with `/model`; there is no `model` key in my `settings.json`. On 2.1.358 the aliases `opus`, `fable`, `sonnet`, and `haiku` resolve to Opus 5.6 (`claude-opus-5-6`, my orchestrator), Fable 5.2 (`claude-fable-5-2`), Sonnet 5.6 (`claude-sonnet-5-6`), and Haiku 5.5 (`claude-haiku-5-5`). No subagent runs on Fable.
- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000`:** compaction math tracks the 1M-token window instead of the 200K default.
- **`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=70`:** compaction starts at 70% of the window, leaving headroom before the summary runs.
- **Commit attribution:** I also set `CLAUDE_CODE_SUPPRESS_SESSION_ATTRIBUTION=1`, which is undocumented (absent from the official env-var reference on 2026-09-30). The enforcement is a `git-attribution-guard.py` hook that blocks commits or PRs carrying Claude attribution.
- **`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` and `teammateMode: auto`:** named, addressable teammate agents that render in split panes when the terminal supports it. See [Agent teams](#agent-teams-and-terminal-orchestration).
- **`tui: fullscreen`:** works around a rendering glitch where scrolling duplicated text indefinitely.
- **`remoteControlAtStartup` and `agentPushNotifEnabled`:** every session is steerable from web and mobile from its first prompt, and I get a push when a background agent finishes or blocks.
- **`autoDreamEnabled`:** background consolidation of auto-memory between sessions.

### A second Claude login, same configuration

Checked on Claude Code 2.1.318, 2026-11-04. I run a work login and a personal login. Claude Code ties its login to the config dir (on macOS a Keychain item named after the dir; the docs say other platforms keep `.credentials.json` inside the dir), so `/login` inside a session replaces the account for every session sharing that dir, and switching back means another browser sign-in. A second config dir is a second login:

- `~/.claude-personal` holds symlinks back to `~/.claude` (settings, CLAUDE.md, skills, agents, hooks, plugins, and the session store) plus its own `.claude.json`, whose MCP servers are copied from the main one on each launch. Account fields never cross.
- `claude-personal` is a launcher that sets `CLAUDE_CONFIG_DIR` and runs `claude`. Both logins stay signed in.
- Because the session store is shared, `/exit` then `claude-personal --resume <id>` continues the same conversation on the other account. I checked it with a session that was told a code word on one login and asked for it on the other.
- Agent-tool subagents always run on the caller's login, so a task for the other login goes through a wrapper with the same contract as the Codex one (`OUT=<file>`).
- If the main login is an org seat, the launcher layers the cached org-managed settings onto the second login so both follow the same permission rules.

The scripts are the `claude-accounts` skill in the [delegation kit](https://github.com/alectivism/cross-model-agent-delegation).

## MCP strategy: connectors, local servers, and context cost

Two kinds of MCP server reach a Claude Code session, and they behave differently.

- **claude.ai connectors (remote):** configured once in claude.ai and available on web, mobile, desktop, and Claude Code with no local install. Good defaults for mainstream SaaS (mail, chat, docs, meeting transcripts, search).
- **Local servers (`claude mcp add`):** run on your machine, can be scoped per project, and can do things a connector will not. My clearest case: the hosted Microsoft 365 connector strips `style=`, `<span>`, and `<img>` from mail HTML, so a styled email signature is impossible through it. A local Graph server (Softeria's `ms365`) keeps all three, so drafting and sending go through the local server and the connector handles search.

Rules I follow:

- **Pick one route per job and deny the other:** when a connector and a local server both offer a write tool for the same system, put the connector's write tools in `permissions.deny` so the model cannot choose the weaker path.
- **Never run the same server twice:** a hand-written `mcpServers` entry plus the same package installed as a managed connector produced one healthy instance and one crash-looping one. Prefer the managed copy; diagnose duplicates by server-name casing in the logs.
- **Route GPT through the subscription CLI:** an API-key GPT MCP wrapper billed per token while the same models sat on a flat ChatGPT subscription through Codex. The wrapper is unregistered and a PreToolUse hook blocks any `mcp__openai__*` call.
- **Keep names lowercase and hyphenated:** every non-alphanumeric character in a server name becomes `_` in tool names, so `Notion (Personal)` surfaces as `mcp__Notion__Personal___*`.

### Tool-schema cost and cold starts

Every enabled server costs context. On 2.1.286, MCP tool schemas are deferred: the session sees tool names, and full JSON schemas load on demand through the `ToolSearch` tool. That makes a large roster affordable, but the name list itself still grows with each server, and plugins still load their commands, agents, and skill descriptions into every session. Two consequences:

- **Prune plugins aggressively:** I keep 2 marketplace plugins enabled globally (feature-dev and hyperframes) and turn the rest on per project. LSP plugins (TypeScript, Pyright, and others) stay off by default and turn on only in coding profiles.
- **Strip MCP from headless worker processes:** a Codex run inheriting my MCP and plugin config took minutes to cold-start. The fix starts with `--ignore-user-config`, and since codex-cli 0.177.4 it also takes turning off Codex's built-in app, plugin, computer-use, browser and web-search features (see the [Codex section](#codex-cli-through-a-wrapper)); the obvious-looking `-c 'mcp_servers={}'` does nothing.

### Two accounts on one service: the URL collision

Claude Code identifies a remote MCP server by its exact URL string. If a local server points at the same URL as a claude.ai connector, both are treated as one server and the local copy wins: the connector goes inactive in that project. I verified this on 2026-07-30 with two Notion accounts, one through the connector and one through a local server, both on `https://mcp.notion.com/mcp`.

Any distinguishing query parameter makes the strings differ, and both stay live:

```bash
cd ~/personal-project
claude mcp add --transport http notion-personal 'https://mcp.notion.com/mcp?account=personal'
```

```
claude.ai Notion: https://mcp.notion.com/mcp - ✔ Connected
notion-personal:  https://mcp.notion.com/mcp?account=personal (HTTP) - ✔ Connected
```

Notion ignores the unknown parameter. If a provider validates the canonical URL and rejects it, two other ways to break the match:

- **mcp-remote bridge:** `claude mcp add notion-personal --env MCP_REMOTE_CONFIG_DIR=$HOME/.mcp-auth/notion-personal -- npx -y mcp-remote https://mcp.notion.com/mcp` registers a stdio command with no `url` field, and each account gets its own token directory.
- **Provider token over stdio:** `@notionhq/notion-mcp-server` with an integration token created inside the target workspace. One token maps to exactly one account; keep the token in your secrets store, never in `~/.claude.json`.

Three details that bite:

- **Scope the second account per project:** `claude mcp add` run inside a project writes local scope, so the personal server loads only there.
- **The browser picks the identity:** OAuth consent authorizes whichever account is signed in. Run it in a private window signed in as the account you want, then read a page only that account can see to confirm.
- **A legacy endpoint exists:** `https://mcp.notion.com/sse` also answers, as a fallback with a different URL.

## Per-project MCP defaults, and letting Claude turn servers on

Every enabled MCP server adds its tool names to every session, and local servers start a process. So most optional servers start **off**, and each project turns on only what it uses.

**The defaults:** A hook (`mcp-defaults.py`) runs at SessionStart and SessionEnd. It rewrites the project's `disabledMcpServers` list in `~/.claude.json`, the same list `/mcp` toggles. It works from three tables:

- `DEFAULT_OFF`: the servers that are off everywhere.
- `OPT_IN`: directory prefix → servers kept on there.
- `OFF_IN`: directory prefix → extra servers turned off there.

It leaves entries it does not manage alone, and it skips project paths Claude Code never registered (headless `claude -p` runs in temp dirs would otherwise pile up stub entries). One trap: setting `"disabled": true` on a user-scope server definition does nothing. Only `disabledMcpServers` is honored.

To decide what goes in `DEFAULT_OFF`, count real tool calls per server across your transcripts:

```bash
rg -o --no-filename -g '*.jsonl' '"name":"mcp__[A-Za-z0-9_.-]+__' ~/.claude/projects | sort | uniq -c | sort -rn
```

Servers with zero calls in months go off. Duplicates go off too, such as a claude.ai Google Sheets connector when a local Google Workspace server already covers it.

**Turning a server on mid-session, without the human:** Editing `~/.claude.json` does not load a server into a running session. I tested it: the tools never appeared. `/mcp enable <name>` loads it, but only the user can type slash commands at the prompt.

If the session runs in a terminal with a socket API, such as [cmux](https://github.com/manaflow-ai/cmux), the model can type the command itself. A small script (`mcp-live.sh enable "<name>"`) runs in the background. It polls `cmux read-screen` until the session is idle, then sends `/mcp enable <name>` plus Enter with `cmux send`, and exits. Claude Code re-invokes the model when a background command finishes, so the next turn starts with the server connected. The model loads the tools through tool search and carries on.

`cmux send` refuses when the prompt holds text the user is typing or a dialog is open, so the script waits and retries instead of typing over the person. A skill holds the procedure, and one line in `CLAUDE.md` tells the model to use it instead of asking. Outside cmux, the model asks the user to type `/mcp enable <name>`.

Once the model can enable servers itself, lean defaults cost almost nothing: one background command and a turn boundary when a task needs the tool.

The same route works for any slash command the model needs in its own session. Two more uses I run:

- **Compacting at a natural break:** A UserPromptSubmit hook reads the last turn's token usage from the transcript (input, cache-read and cache-creation tokens). Past 250k it prints one `CONTEXT <n>k` line. The model then compacts at the end of a turn that finished a piece of work, and passes `/compact` instructions naming what the summary must keep. The automatic compaction stays as a backstop, but it tends to fire in the middle of something.
- **Moving the conversation to a second login:** When the quota line says the work account is nearly spent, a detached script does four things. It types `/compact`, but only at 200k or more, because a bare session already carries about 110k of system prompt and tool definitions. It types `/exit` and waits for the process to end. At the shell it types the other account's launcher with `--resume <session id>` and the original flags. Then it checks that the statusline names the new account. The script has to double-fork, or `/exit` takes it down with the session.

## Multi-model orchestration: Codex, Gemini, Grok, and quota routing

Claude Code runs the show, and it hands work to three other model families on their own subscriptions: GPT through the Codex CLI on my ChatGPT plan, Gemini through Google's Antigravity CLI (`agy`) on Google AI Ultra, and Grok through xAI's Grok Build CLI (`grok`) on SuperGrok. I've got two Claude logins on top of that. Each plan has its own rate limits, so where work goes depends on the quota line further down.

Most of the payoff is in file-heavy jobs. A worker CLI opens the files itself, thinks on its own, and sends back a summary, so if it reads 15 files and returns 200 words, Claude only takes in the 200. The rest is workshopping: I run one prompt through two or three models and look at where they split, which helps on strategy calls, voice comparisons in drafts, and tiebreaks. A few image jobs still go through an API-billed Gemini MCP server instead, when they need a model agy doesn't offer.

```bash
# Codex CLI on the ChatGPT subscription.
codex-run.sh review "<full-context prompt>"

# Antigravity CLI on a Google AI subscription: Gemini 4 Neon by default,
# Carbon for the hardest work, the fast tier (Gemini Helium) for mechanical work.
agy-run.sh review "<full-context prompt>"
agy-run.sh --escalate review "<full-context prompt>"   # Neon at high effort

# Grok Build CLI on SuperGrok, read-only by construction.
grok-run.sh research "<what changed this week, with sources>"
```

The three wrappers work the same way. The model picks a class and the script owns every flag. The last stdout line is `OUT=<file>`, and the answer lives in that file. I always read the file, because piping a worker's output through `tail` once chopped off a real finding with no error at all. A failed run exits non-zero. agy and grok write the reason into OUT, and Codex prints it to stderr. If you start with `--session`, the wrapper prints `SESSION=<id>`, and `--resume <id>` picks the conversation back up later. The scripts are in the [delegation kit](https://github.com/alectivism/cross-model-agent-delegation).

These CLIs need the network and write to their own config folders, so you can't nest them inside another tool's sandbox. Call `agy` or `grok` from a Codex session in Codex's standard workspace sandbox and both exit 1: agy can't write `~/.gemini`, and grok can't start its own macOS sandbox inside Codex's. I run Codex with full access, so I only hit this in testing.

### Codex CLI through a wrapper

`codex-run.sh <class>` maps each class to a tier and an effort level. When it runs, a resolver reads Codex's live catalog (`~/.codex/models_cache.json`) and grabs the newest model in each family, so I don't touch anything when OpenAI ships a new GPT.

| Class | Tier / effort | Model on 2026-12-30 |
|---|---|---|
| `review` | frontier / medium | GPT-6.3 Astra (`gpt-6.3-astra`) |
| `hardest` | frontier / high | GPT-6.3 Astra |
| `implement`, `explore`, `ingest`, `prose` | standard / medium | GPT-6.2 Sol (`gpt-6.2-sol`) |
| `commit` | fast / low | GPT-6 Luna (`gpt-6-luna`); I override it to Sol with `CODEX_FAST_FAMILY=sol` |

It matches on family name because ranking burned me. On 2026-09-22 the catalog put Sol above Astra, and my old rank-based resolver quietly swapped the frontier and standard tiers. I keep the frontier tier for `review` and `hardest` because it's pricey. On 2026-09-30, GPT-6 Astra cost five times GPT-6.1 Sol's Codex credits per uncached token, on 2026-12-06 GPT-6.2 Astra cost four times GPT-6.2 Sol, and on 2026-12-30 GPT-6.3 Astra cost four times GPT-6.2 Sol.

Most classes run at medium effort. `commit` runs at low and `hardest` at high. `--escalate` bumps a class up a rung, and I use it after a failure or when a wrong answer would set off something I can't undo; only `hardest --escalate` reaches xhigh. If a model doesn't support the effort I asked for, the wrapper takes the closest supported level below it instead of jumping to the top.

The priority service tier (Fast mode in the Codex app, `--priority` on the wrapper) bills 2x included usage on GPT-6.3 Astra, GPT-6.2 Astra, and GPT-6.2 Sol, and 2.5x on older models. Background work doesn't need the speed, so the wrapper sets `service_tier` on every call and usually refuses `--priority`. December 2026 is different. A promotion makes priority free on my plan, so the wrapper sends it through 2026-12-31, and a date check shuts that off on 2027-01-01. I pin verbosity to low as well, so a catalog change can't quietly make every answer longer.

Cold starts took a separate fix. A Codex run that inherited my MCP and plugin config took minutes just to start. TOML table overrides merge, so `-c 'mcp_servers={}'` did nothing; on 2026-07-15, `codex mcp list -c 'mcp_servers={}'` still showed every server. `--ignore-user-config` skips `$CODEX_HOME/config.toml` entirely, so the servers and plugins configured there don't start, and auth still works through `CODEX_HOME`. It is not fully headless, though: on codex-cli 0.177.4 (2026-12-13) ChatGPT connectors (over 1,800 tools), bundled plugin servers, computer use and web search still loaded. By default the wrapper now turns off every feature whose name contains apps, plugin, computer or browser, confirms each one reads false in `codex features list` before it sends the prompt (exit 3 otherwise), and sets `-c 'web_search="disabled"'`. `--web` turns search back on, and `--apps <names>` turns on only the read-only tools of the connectors you name. The trade-off is that Codex workers have no MCP tools unless I name connectors with `--apps`, so the prompt has to carry everything. Writes are still limited by the sandbox flag. And a PreToolUse hook (`codex-guard.sh`) blocks Bash calls that run `codex exec` directly, unless the command starts with `CODEX_RAW=1`, which I keep for flags the wrapper can't express.

### Gemini through the Antigravity CLI

Google retired the Gemini CLI on 2026-06-18, which killed the free-tier `gemini -p` setup this section used to describe. On my Mac, `gemini` is now just a shim that launches `agy`. agy signs in with a regular Google account, never an API key, and `agy-run.sh` maps classes to models like this:

| Class | Model | With `--escalate` |
|---|---|---|
| `review` | Gemini 4 Neon (Medium) | Neon (High) |
| `prose` | Neon (Medium) | Neon (High) |
| `hardest` | Carbon (High) | already the top rung |
| `task` | Orchestrator: Neon plans, Gemini Helium executes | Orchestrator with Carbon planning |
| `fast` | Helium (Low) | Helium (Medium) |
| `image` | Neon (Medium) writes the image prompt | Neon (High) |

Neon handles most of it. Carbon is Google's strongest model and eats the most of the shared Gemini quota, so it runs only in `hardest` and an escalated `task`. Images threw me at first. agy draws every image with the same image model no matter which model you choose; Google's docs now name it as Nano Banana Pro. The model you pick writes a brief, and agy's built-in image subagent turns it into the final prompt, so a stronger model only buys a more careful brief. That's why `image` runs on Neon.

agy can edit files, too. By default the wrapper drops it into an empty temp folder, and `-C` points it at a real one, so for reviews I hand it a scratch copy and leave bulk edits to Codex.

agy's `/usage` report shows two separate pools, one for Gemini and one for Claude and GPT, and the second one serves the same Opus 5.5 without touching either of my Claude logins. On 2026-12-06 a short `agy-run.sh --model claude-opus-5-5-medium review` call used 0.19% of that pool's week, and the Gemini pool didn't budge. So when both my Claude logins are running low, a self-contained Claude review goes there instead of getting skipped. agy doesn't give those models skills, MCP servers, or `CLAUDE.md`, so the prompt has to carry everything.

### Grok through the Grok Build CLI

Grok runs on my SuperGrok login. The wrapper strips every `*_KEY` and `*_TOKEN` variable before calling grok, because until you first log in, grok will fall back to `XAI_API_KEY` and bill the API. With the variables gone, an expired login just fails. It picks the newest plain `grok-X.Y` (4.7 as I write this) and rechecks once a day.

Grok can't change my files. It gets `read_file`, `grep`, and `list_dir` (plus `web_fetch` in `research`), has no MCP, and runs in grok's read-only macOS Seatbelt profile, which still lets it write its own `~/.grok` state and temp files. On first launch grok imported my Claude Code hooks and rules, so the wrapper runs it from a temp folder it has never trusted, and none of that loads. `research` turns on web and X search. A high-effort review of a folder once took 16 minutes and about 1% of my week, so I run those in the background.

### Quota-aware routing

A `UserPromptSubmit` hook adds one line to every turn, and each wrapper prints it again after a run. The Codex and Grok wrappers refresh their own reading first; agy's comes from a cache that refreshes once it's more than 15 minutes old. The percentages show how much is used, then the time until reset:

```
QUOTA claude 5h 21%/2h28m 7d 79%/2d12h H=0.58 TIGHT | codex 45%/3d7h H=1.16 OPEN age=5m | agy 5h 1.9%/3h37m 7d 0.9%/6d22h | grok 7d 5%/2d17h | personal 7d 51%/1d19h H=1.89 OPEN | prefer=codex | delegate=personal
```

Every segment comes from that platform's own usage report, read without a model call. The flags at the end are instructions the model follows from a rules file. Nothing enforces them.

`H` is a pace ratio, the share left divided by the share of the window left, capped at 3. Under 1, I'm burning faster than the window refills. A platform's `H` is its worst bucket; in this example Claude's comes from the week, where 21% left with 36% of the week to go works out to 0.58. `TIGHT` means some bucket is under 25% left or `H` is under 0.7. `CLOSED` means under 10% left or a hard limit the platform reports, and a Claude or Codex meter that can't be read shows `UNKNOWN`. `age=` is how old the Codex reading is.

Three flags change where work goes:

- `prefer=codex` sends work that can move (summaries, reviews, bulk edits, repo search) to Codex or `agy-run.sh fast`, and whatever Claude subagents are left run on Sonnet or Haiku. `prefer=claude` keeps Codex to `review` and `hardest`. Normally a platform has to be ahead by 1.25x to flip the flag, so it doesn't bounce back and forth every turn. When Claude is closed or its 5-hour window is 75% used, and Codex is open, the flag goes to Codex right away.
- `delegate=personal` means my personal login has room while my work login is tight, or its 5-hour window is at least 20% used and on pace to run out before it resets (50% at any pace). Claude subagent work then runs on my personal login through `personal-run.sh` (see [A second Claude login, same configuration](#a-second-claude-login-same-configuration)). If that one's low too, self-contained reviews go to Opus inside agy.
- The `agy` and `grok` segments don't set any flag. I look at them when I'm deciding who gets a second opinion.

Some work never moves, whatever the quota says. Anything that needs live MCP or this conversation's context stays on Claude, since the other workers have neither. Same for anything in my voice: the other models critique drafts and suggest wording, but Claude writes what goes out.

Claude's own meter has a blind spot. Claude Code only exposes the `five_hour` and `seven_day` buckets, and the per-model weekly limit you see in `/usage` doesn't show up in the CLI, so Claude's `H` looks better than it is. Once the week passes 70%, I check `/usage` before any big fan-out.

### Cross-family review

For anything consequential, like an adversarial review or research that's going to drive a decision, I send the same brief to a Claude agent and to Codex (`review` to critique, `explore --web` to research). Models from one family make the same mistakes. So Claude and GPT agreeing counts for more with me than two Claudes agreeing, and when they disagree, that's where I dig. On writing I add Neon as a third reader. Grok gets a vote too when the stakes are high, or when one of the others is low on quota.

### A model catalog instead of copied model facts

By December the same model facts lived in at least seven places: the kit's price table (last read in September), wrapper pins, Codex agent files, the org plugin's templates, two apps' model settings and an eval issue. Each copy drifted on its own schedule. The kit now keeps one file, [`models/catalog.json`](https://github.com/alectivism/cross-model-agent-delegation/blob/main/models/catalog.json), with each model's slug and kit roles plus, where known, its list price, release date and independent scores; every price and score carries its source URL and the date it was read. The kit README's price and benchmark tables are generated from it, CI fails if they drift, and `python3 models/catalog.py check-pins` lists slugs in the wrappers that the catalog doesn't know or marks retired.

Scores are stored per model, and per effort level where the source reports one, with their cost per task, the comparison Lukas Schwab argues for in [Don't Pay Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html): models differ so much in tokens spent per task that price per token misleads. On [Vals' Terminal-Bench 4.1](https://www.vals.ai/benchmarks/terminal-bench-4-1) (mini-swe-agent harness, effort not stated, read 2026-12-20), GPT-6.2 Sol scores 58.08% for $1.13 a test and Opus 5.5 62.12% for $13.48. Each benchmark keeps its own table, because they count cost differently: the Intelligence Index per task on a fixed panel, Terminal-Bench per test.

The catalog records; it doesn't route. A daily job on my Mac (part of my private setup, built on the kit's `catalog.py add-candidate`) lists the models each CLI and API offers without a model call, and when a new ID appears it opens a pull request that adds a `candidate` stub. I fill in price and scores from primary sources, and a model reaches `trial` or `adopted` only after an eval on the real task. Within a family the wrappers still move on their own: the Codex tiers resolve to the newest release on every call, and Grok's model list refreshes daily.

## Skills: loading, descriptions, and retirement

Skills are folders with a `SKILL.md` that load into context only when relevant. Rules load every session; skills cost almost nothing until used. That split decides where knowledge lives: org context, brand guidelines, and program detail go in skills, and only the short guardrails (naming, voice, security) stay in always-on rules.

### How skills load

A skill enters context when:

1. A slash command invokes it by name.
2. Its description matches the current task, and the model calls the `Skill` tool.

Enabling a plugin makes its skills discoverable: their names and descriptions join the listing, and each body loads only when invoked.

At session start the model sees each skill's name and description. That listing is the whole trigger surface, which makes the description the most important line in the skill.

### Writing descriptions that trigger correctly

- **Lead with the job in plain verbs:** "Draft, reply to, and send Outlook email as the user" beats a paragraph of background.
- **Name the trigger phrases people type:** "Use for 'hand this off' or 'write this down'."
- **Name the boundary and the sibling:** "For summaries use summarizer; not for making changes." Overlapping skills with no boundary line trigger unpredictably.
- **Keep mechanism out of the description:** scripts, flags, and paths go in the body, which loads only after the skill fires.

### Retiring a skill

Skills are discovered by directory presence under a `skills/` path, and there are three levels of off:

1. **Name-only:** `skillOverrides` in `.claude/settings.local.json` (managed from the `/skills` dialog) keeps the name in the listing but suppresses the description. It costs a few tokens and stops description-match triggering, while `/name` still works.
2. **Hidden:** use the visibility overrides that settings support (the `/skills` dialog writes them to `skillOverrides`). Moving the directory out of the discovered path, for example into `.claude/_disabled-skills/`, also removes it from the listing, and moving it back restores it.
3. **Delete:** only when it is dead. Git keeps the history.

Whole plugins toggle through `enabledPlugins` in `settings.json`. In a 2026-07-12 audit I cut 9 project skills, and on 2026-09-15 I merged two overlapping writing-style skills into one skill plus a linter script.

## Subagents: model pinning, return formats, and nesting

### When to spawn one

Spawn when the task would flood the main context with intermediate noise:

- 3 or more web searches.
- Content over about 500 words that needs research first.
- 3 or more integration API calls.
- A genuinely independent subtask where only the result matters.

Handle it directly for 1 or 2 lookups, edits to existing content, and anything with several decision points for the user. The saving is compression: a researcher that runs 5 searches and returns a 300-word brief costs the parent 300 words.

**Never split research from writing:** the agent that gathers the material also produces the output. Handing research notes to a separate writer is a telephone game, and the nuance dies in the handoff.

### Model tiers

Route by the judgment the task needs. The `model:` and `effort:` frontmatter fields pin each custom agent.

- **haiku (Haiku 5.5):** high-token, low-judgment work where any competent reader would produce the same output and the decision rule fits in the prompt as an explicit threshold. Briefs must be mechanical: exact calls, numeric thresholds, a hard call budget, raw values next to computed ones, and an instruction to return results through `SendMessage` (in my runs through September 2026, Haiku otherwise often ended its turn without reporting).
- **sonnet (Sonnet 5.6):** the default for delegation. Review, search, docs lookup, summarization, classification, multi-step retrieval.
- **opus (Opus 5.6):** research that feeds a decision, docs, tests, critiques, red-teaming, architecture calls, high-stakes prose. Effort is a stronger cost lever than tier, so most of my Opus agents run at medium effort and only three at high.

### The built-in-agent trap

Custom agents (in `~/.claude/agents/`, a project's `.claude/agents/`, or a plugin) pin their model in frontmatter. Most built-in types have no pin of their own, per the docs on 2026-09-30 (rechecked 2026-12-30):

- **`Explore` and `Plan`:** inherit the session model. The docs state no Opus cap for `Plan`; for `Explore`, the cap applies to a Fable session on a subscription or the API. Dispatch `Explore` to grep for a symbol from an Opus session and the grep runs on Opus.
- **`general-purpose`:** uses the per-call `model` parameter, then frontmatter, then `CLAUDE_CODE_SUBAGENT_MODEL`, then the session model.
- **Fixed built-ins:** `claude-code-guide` runs on Haiku and `statusline-setup` runs on Sonnet.

Two fixes. Per call: pass `model` explicitly on every built-in dispatch (the Agent tool also takes `effort` per call since 2.1.292). Globally: set `CLAUDE_CODE_SUBAGENT_MODEL`, which sets the default model for subagents, teammates, and workflow agents not assigned one another way (a per-call `model` and a definition's `model` still win). `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) forces it over everything, built-ins included. My CLAUDE.md also states the per-call rule, but a rule is compliance; it holds only when the orchestrator remembers.

### Agent anatomy

```yaml
---
name: researcher
description: Gather source-attributed findings across web and local files. Use for research needing three or more searches.
model: opus
effort: medium
tools: Read, Grep, Glob, WebSearch, WebFetch
---

Role and context paragraph.

## Process
1. Step one
2. Step two

## Output format
The exact structure to return.

## Rules
- Constraint one
```

Design choices:

- **Tool restrictions:** each agent gets only what it needs. The bug investigator has no edit tools; the reviewer is read-only.
- **Return format baked in:** the worker's final message is re-read by the parent on every later turn, so it must be tight. Ask for evidence, sources, and reasoning in a short brief, and forbid raw dumps. A non-fork subagent sees none of the parent conversation, so the brief must carry full context. A `fork` subagent inherits the full conversation.
- **Rules section:** task guardrails, such as "do NOT edit files" for an investigator or banned-word lists for a content writer.

My shared set is 20 agents: bug-investigator, test-writer, and red-teamer (opus / high); researcher, fact-verifier, meeting-prep, content-reviewer, and doc-writer (opus / medium); summarizer and a task tracker manager (sonnet / low); phone-worker and ui-critic (sonnet / medium); bulk-worker, pr-preparer, dependency-auditor, and browser-worker (haiku / low); and four runner agents (codex, agy, grok, claude; haiku / low). Each runner runs one wrapper job and hands back its answer, so a delegated job shows up as an agent I can open. The runners ship in the [delegation plugin](https://github.com/alectivism/cross-model-agent-delegation).

### Nesting and parallelism

- **Nesting limit:** subagents can spawn their own subagents, by default up to 3 layers below the main conversation, configurable with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (v2.1.219+). Use it to keep intermediate output out of the parent: a researcher fans out per-source readers, a reviewer dispatches one verifier per finding. One level covers most work.
- **Run independent work in one message:** several Agent calls in a single message run concurrently.
- **Build nothing on partial results:** when agents are out for research or review, the deliverable waits until every one has reported. I learned this by building one deck three times, once per late-arriving result.
- **Known failure:** an agent told it may delegate sometimes nests an Agent call and returns empty. Tell research agents to research directly, and resume them if they come back blank.

## Rules, skills, and hooks as enforcement layers

Four layers, from soft to hard:

1. **Rules** — `CLAUDE.md` and `.claude/rules/*.md`, always in context. Hold the policy in a sentence.
2. **Skills** — loaded on demand. Hold the mechanism: long procedures, scripts, reference tables.
3. **Definitions** — agent frontmatter and Codex TOML roles. Pin model and effort mechanically.
4. **Hooks** — shell scripts on lifecycle events. Block the bypass path outright.

A model reading a rule is compliance; a script owning the behavior is determinism. Anything that has failed twice under a rule gets a hook.

Hooks I run:

| Event | Script | What it does |
|---|---|---|
| SessionStart | `mcp-profile.sh` | Applies the MCP profile |
| SessionStart, UserPromptSubmit | `quota-probe.sh --line` | Prints the QUOTA line; refreshes a stale Codex reading in the background without a model call |
| PreToolUse | `block-openai-mcp.py` | Denies any `mcp__openai__*` call |
| PreToolUse | `codex-guard.sh` | Denies raw `codex exec`; points to the wrapper |
| PreToolUse | `git-push-guard.py` | Blocks `git push <remote> <branch>` when HEAD is on a different branch |
| PreToolUse | `git-attribution-guard.py` | Blocks commits or PRs carrying Claude attribution or a foreign author |
| PreToolUse | `precise-read.py` | Blocks an unscoped Read of a text file over 64 KB and offers grep-then-range, a summarizer agent, or successive ranges |
| PreToolUse | writing-style `lint.py` | Lints any Bash command that copies text to the clipboard |
| PostToolUse | writing-style `lint.py --hook` | Lints written prose for banned words and em dashes |

Notes on three of them:

- **Clear stray API keys before launch:** a stray `ANTHROPIC_API_KEY` in the environment makes Claude Code bill the API instead of the subscription. A hook subprocess cannot change the parent's auth environment, so unset it in your shell profile before launching Claude, and confirm with `/status` which auth is active.
- **The push guard exists because of a 12-day miss:** in August 2026 a push run from the wrong branch reported success while the target branch stayed unpublished for 12 days.
- **The clipboard lint scans the whole command:** a heredoc that merely mentions the clipboard tool gets linted too, which is a false positive I accept.

**CLAUDE.md holds the rule; the skill holds the mechanism:** a 2026-08-03 audit of my global CLAUDE.md cut about a quarter of it with no change in behavior, mostly mechanism detail duplicated from skills, dated provenance notes, and history about retired systems. Provenance belongs in git.

## Permissions, secrets, and the security model

### Auto mode plus an allowlist

I moved off blanket `bypassPermissions` to `defaultMode: auto` with a curated allowlist of tool patterns (git, gh, npm, and the read tools of my MCP servers). Anything on `allow` runs without a prompt, anything on `deny` is blocked, and the auto-mode classifier decides the rest. Day-to-day friction matches bypass, and a novel command still gets a decision.

```json
{
  "permissions": {
    "defaultMode": "auto",
    "allow": ["Bash(git status*)", "Bash(gh pr view*)", "mcp__ms365__list-mail-messages", "..."],
    "deny": ["mcp__claude_ai_<Connector>__<write_tool>", "..."]
  }
}
```

- **Deny duplicates of a better path:** my local `deny` list holds a hosted connector's file-search and write tools, because a local server handles that system with fewer limits.
- **Destructive commands are gated three ways:** a CLAUDE.md rule (state what the command does and what could be lost, then wait for approval), the auto-mode classifier, and the git hooks.
- **`settings.local.json`:** a smaller machine-local allowlist that does not sync.
- **Untrusted repos:** a `.claude/` directory in a cloned repo can carry permissions and hooks. For team deployments use the standard permission modes and review `.claude/` before trusting a repo.

### Org-wide rules belong in server-managed settings

Rules that must hold for every person and every session (hard `deny` entries for `rm -rf /`, reads of `.env` or `~/.ssh`, `ask` on force pushes) belong in server-managed settings set by an admin in the Claude admin console, which apply to every session. Claude Code caches them locally as `~/.claude/remote-settings.json` (or `{}` when the organization has none), checks for updates at startup and hourly, and deletes the cache on logout. Edit the admin console, never the cache.

**Deny versus ask:** a `deny` match is refused with no prompt, even when the person at the keyboard would approve. A managed policy I tested denied `rm` against whole path classes (`~/.claude`, `~/Library`, cloud-sync folders, `.git`), and it silently blocked a temp-file cleanup I had asked for. Moving those rules to `ask` fixed it: per the docs, `ask` still prompts in auto mode and matches any subcommand of a compound command. Keep `deny` for targets nobody should approve on reflex: `/`, `~`, `~/.ssh`, `~/.aws`, `sudo rm`, world-writable `chmod`, and secret reads written as `**/.env` so they match at any depth. The docs also state that Bash rules are not a security boundary: the same deletion via `mv` to the Trash isn't matched.

### Secrets live in a password manager

No `.env` files. Secrets live in a password-manager environment, never in a repo, and MCP servers read their keys from the shell environment. Rotating a key means editing it in the password manager; nothing in any repo changes.

Safety rules in my global CLAUDE.md:

1. **Confirm before external actions:** sending mail, posting to chat, deleting or overwriting files, publishing, and calendar changes. State exactly what will happen and wait for approval of that specific action.
2. **Secrets:** never hardcode, echo, print, or commit a credential. If one appears in a conversation or file, flag it and recommend rotation.
3. **Destructive commands:** state what the command does and what data could be lost, then wait for approval.
4. **Safe alternatives first:** `git stash` over `git reset --hard`, move to trash over `rm -rf`.

## Statusline for rate limits and context

A custom script replaces the default statusline. It is the most-glanced-at part of the setup:

```
~/assistant | Opus 5.6 high | 🧠123k | work 5h 32% (2h10m) 7d 18% | personal 5h 6% 7d 4% | codex 12%
💬 audit the best-practices doc, it's outdated…
```

- **Directory:** `$HOME` shown as `~`. I dropped the git branch and uncommitted-file count on 2026-11-04: they took about 20 characters of a line that wraps, and I never acted on them.
- **Model and effort merged:** effort is color-coded (low gray, medium blue, high green, xhigh orange, max red).
- **Context:** tokens in use, in thousands.
- **Rate limits, both logins:** the session's own login first (5-hour usage with a countdown, then weekly), then the other login. A dot appears only at 70% (🟡) or 90% (🔴), and a weekly bucket adds its reset day and time only past 70%, so a healthy line stays short.
- **Line 2:** the start of the last message I typed, dimmed, so each block in the scrollback is labeled by its task.

**The numbers come straight from stdin:** Claude Code 2.1.x passes `rate_limits.five_hour` and `rate_limits.seven_day` (each with `used_percentage` and `resets_at` in Unix epoch seconds) plus `context_window` token counts. These are the numbers `/usage` shows, so the script needs no cost model or calibration. The earlier version estimated usage with `ccusage` and hand-tuned divisors that drifted.

**The other login's numbers** come from the OAuth usage endpoint `/usage` reads, cached and refreshed in the background at most every three minutes. It is undocumented, so the parser treats every bucket as optional.

**Staleness:** `rate_limits` refreshes only on an API response, so an idle session's snapshot freezes. When a window lapses during idle time the script prints `now` instead of a misleading `0m`.

**Silent freeze:** a snapshot froze for seven weeks without an error. Several sessions rendered at once, all writing the same `usage-snapshot.json.tmp` before renaming it, and one render left trailing junk in the file. From then on `jq --argjson` rejected the previous snapshot on every render, so nothing was written and the routing line read `UNKNOWN`. The fix: a unique `mktemp` file per render, and an unreadable previous snapshot treated as empty. Eight simultaneous renders now leave valid JSON.

**The remote-control badge is core UI:** the `/rc` indicator is drawn by Claude Code, and its state is absent from the statusline's stdin, so the script cannot recolor or hide it. When it wrapped onto a third line, the fix was compressing line 1: merge model and effort, drop the context percentage, strip "(1M context)" from the model name, and truncate long branch names (the branch segment has since been dropped).

## Remote control, notifications, and agent teams

### Remote control and push notifications

`remoteControlAtStartup: true` arms remote control on every session start, so a session begun at the desk can be steered from claude.ai web or the mobile app later. `agentPushNotifEnabled: true` sends a push when a long-running or background agent finishes or needs input. Together: start a long task, walk away, get pinged when it finishes or blocks, and resolve it from the phone. The leash is useful only when armed automatically; a manual toggle never gets flipped. I keep `awaySummaryEnabled: false` because the push and the statusline already cover what the away digest would say.

### Agent teams and terminal orchestration

Three layers let Claude Code workers collaborate, and they differ in whether workers can talk to each other:

| Layer | What it is | Workers message each other? |
|---|---|---|
| **Subagents** (Agent tool) | Helpers spawned inside one session | No. They report only to the caller. |
| **Agent teams** (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) | A lead plus independent Claude instances sharing a task list and a mailbox | Yes, by name through `SendMessage`. |
| **Terminal orchestration** (cmux, tmux) | Separately launched agent processes, including Codex or Gemini | Yes, through terminal primitives such as `send` and `read-screen`. |

Agent teams, as of 2.1.286:

- **Spawn by describing the team:** "Spawn three teammates to review PR #142: one on security, one on performance, one on test coverage. Have them challenge each other's findings." There has been no setup step since 2.1.178.
- **Steer:** in-process mode lists teammates in a panel below the prompt; select one, press Enter to open its transcript and type to it. `x` stops it; Ctrl+T toggles the task list.
- **Models:** teammates inherit the lead's effort level but not its `/model`. Say "use Sonnet for each teammate" or set the default teammate model in `/config`.
- **Guardrails:** require plan approval before teammates edit, and enforce quality with the `TeammateIdle`, `TaskCreated`, and `TaskCompleted` hooks.
- **Cost:** each teammate is a full Claude instance, so tokens scale linearly with team size. Start with 3 to 5, for research, parallel review, or debugging competing hypotheses. Sequential or same-file work belongs in one session.
- **Limits:** one team per session; teammates cannot spawn teammates; `/resume` and `/rewind` do not restore in-process teammates.
- **Display:** `teammateMode` is `in-process` by default (since 2.1.179), `auto` for split panes inside tmux or iTerm2, or `tmux` / `iterm2` to force a backend. Split panes are unsupported in Ghostty, VS Code's terminal, and Windows Terminal. The experimental flag name has churned, so check the current docs before relying on it.

I run [cmux](https://github.com/manaflow-ai/cmux), a Ghostty-based macOS terminal for parallel agents. Because Ghostty lacks split-pane support, `cmux claude-teams` installs a shim `tmux` binary, sets `TMUX` and `TMUX_PANE`, and execs `claude --teammate-mode auto`, so teammates render as cmux panes while Claude Code believes it is talking to tmux. For mixed-vendor swarms, cmux's socket CLI lets agents coordinate directly: `cmux send --surface <id> "message"` types into a peer's prompt, `cmux read-screen --surface <id>` watches a peer without interrupting it, and `cmux hooks setup` wires permission requests and notifications into the cmux UI. On real tmux, add `set -g focus-events on` to `~/.tmux.conf` so Claude Code knows which pane has focus.

## cmux: sidebars, a launcher, and commands the model types

I run every agent chat, Claude Code or Codex or agy or Grok, as a tab in [cmux](https://cmux.com). Three pieces sit on top. The sidebars and the Alfred launcher are public in [agent-launcher](https://github.com/alectivism/agent-launcher), the self-typed commands in [cross-model-agent-delegation](https://github.com/alectivism/cross-model-agent-delegation); only the state fixer below stays private. Each piece is optional and none needs the others.

Opening, messaging, waiting for, and closing one chat from another is public too, as the `chat-orchestrator` plugin: `claude plugin install chat-orchestrator --marketplace alectivism/cross-model-agent-delegation`. Its `agent-chats` skill needs cmux 0.65 or later.

### Sidebars that sort chats by what needs me

cmux loads custom sidebars from plain JavaScript files in `~/.config/cmux/sidebars/`. I keep four: Inbox (chats waiting on me, then running chats, then every project), Projects (one card per folder with its chats inside), Compact (one line per project with live counts and its oldest waiting chat) and a details view of the chat in front of me (state, branch, my last prompt, the latest reply, subagents, pull requests, running servers). A project is a folder, so every chat working in `~/repos/api` is grouped on one card (the card shows up to six). They read only what cmux already reports about its tabs and need no socket setting. `sidebars/build.sh` installs them, refuses to overwrite a sidebar it didn't build, and `--uninstall` removes only its own files.

Two limits on cmux 0.65.2: every custom sidebar sits inside one scroll view, so the view-switcher bar at the top of each of mine scrolls away with the list, and a sidebar can't open cmux's Option-Command-F search.

### When a finished chat still shows as working

cmux sets a chat's state from the agent's hooks: a prompt or tool call means working, the Stop hook means idle. Three things left finished chats marked working. Pressing Esc fires no Stop hook. Some Stop hooks never reached cmux: the hook's queued fallback, `cmux hooks enqueue claude stop`, silently did nothing when cmux was slow, while the direct `cmux hooks claude stop` applied at once. And a Codex or Grok run started from a chat registers on that chat's tab and often fails to report stopping. The public sidebars handle the third: when a tab has a Claude agent, its state comes from that agent, not from the child runs it started. For the first two I run a private reconciler every 15 seconds: when cmux has had a chat working with no hook activity for 20 seconds and two screen reads 10 seconds apart show an idle prompt, it sends cmux the missing Stop. It stays private because it reads terminal screens and transcripts.

### An Alfred launcher (optional)

The Alfred workflow starts a chat in a project folder from one note (`agent api-server add rate limits`; a modifier key picks the agent), finds open and recently closed chats, and types a message into a chat without switching to it. It checks with `ps` that the agent, not a bare shell, is in the foreground before it types, and cmux refuses to type over unsent text. Alfred is an outside program, so cmux's Socket Control Mode has to be set to Automation first. My own copy does more (it has GPT-6.2 Sol rewrite each note into an opening prompt, and a phone page over Tailscale uses the same code), but those parts need my keys and accounts, so the public version is a separate rewrite, one Python file, on cmux's documented commands.

### Commands the model types into its own session

Because cmux has a socket CLI, Claude Code can type slash commands into its own chat: `/mcp enable <name>` for a server it needs (see [letting Claude turn servers on](#per-project-mcp-defaults-and-letting-claude-turn-servers-on)) or `/compact` at a natural break. It can also move the conversation to my other Claude login when one is tight, by exiting and resuming the same session under that login. The [`session-control`](https://github.com/alectivism/cross-model-agent-delegation/tree/main/for-claude-code/skills/session-control) skill in the delegation kit holds the procedure in one script, `session_ctl.py`; it waits until the chat is idle and never types over me.

## Memory and session continuity

### Auto-memory

Claude Code's auto-memory stores facts per project under `~/.claude/projects/<project-slug>/memory/`:

- **`MEMORY.md`:** an index loaded every session, kept under 200 lines.
- **One file per fact:** YAML frontmatter (name, description, type) plus the fact.
- **Four types:** user (role, preferences), feedback (corrections and confirmed approaches), project (ongoing work and decisions), reference (pointers to external resources).
- **Exclusions:** code patterns (read the code), git history (use `git log`), fixes (they are in the code), and anything already in a CLAUDE.md.
- **Point in time:** memories go stale, so verify against current state before acting on one.

My index covers 105 memory files as of 2026-09-30, and about 45 of them are feedback rules. `autoDreamEnabled` consolidates them between sessions.

### Why I retired end-of-session rituals

I used to run `/start`, `/end`, and `/update` commands that wrote state files. I retired them on 2026-07-09. A manual `/end` fails exactly when a session dies uncleanly (compaction, a rate limit, an accidental close), and that is when a record matters most. Continuity now runs on auto-memory, a task tracker for active work, and a write-first decision log.

### HANDOFF.md: an append-only log written before the work

For work that spans sessions, a `handoff` skill maintains `HANDOFF.md` at the project root. Entries are written **before** the work:

- Before a decision that constrains later work.
- Before a destructive or hard-to-reverse operation.
- Before a long or expensive step.
- When a fact took real effort to establish.
- When an approach fails. A recorded dead end is worth as much as a recorded decision.

Structure: a rewritten top block (Goal, Current state, Next steps, Open questions) over an append-only log. Each entry carries **Decision / Why / Evidence / Reversible**, with evidence labeled observed, reported, or assumed. Failures get **Tried / Result / Do not retry unless**. Entries are never edited or pruned, including wrong ones: a wrong decision followed by its correction is the record that stops the mistake repeating. Anything derivable from the code, the git log, or CLAUDE.md stays out.

## Verification and adversarial review

The highest-impact practice here, and the first practice in Anthropic's [Claude Code best practices](https://code.claude.com/docs/en/best-practices): **give the model a way to observe the result, then make it use that way.** If Claude can close the feedback loop, it iterates until the output is right. If it cannot, it guesses and reports the guess with the same confidence.

The rule in my global CLAUDE.md:

> Give yourself a way to observe the result, then use it. If a check exists (test suite, bash command, browser, simulator, log, live app), run it and report what you actually saw. A claim that something works is not evidence that it does.
>
> This applies to delegated work too. A subagent or a Codex run reporting "tests pass" is a claim. Re-run the check yourself before acting on it, and say which you did: observed or reported.

The observed-versus-reported label is the operative part. Collapsing the two is how a bad assumption survives three sessions.

| Work | How to observe it |
|---|---|
| Frontend | Claude in Chrome (`/chrome`) or Playwright MCP. Would an engineer build a website well without a browser? |
| Code | Test suite, `py_compile`, type-check, a timed dry run, diff inspection |
| Hardware and GUI automation | A physical check on the device. Files cannot prove a button works, so name what still needs a human press. |
| Documents and decks | Render the PDF, open the file, take a screenshot |
| Data and numbers | Re-query the source; report raw values next to computed ones |

### Adversarial review in three tiers

Self-review fails because a model that just wrote something defends its own choices. The fix is a fresh context with an explicitly adversarial framing, ideally on a different model family. Cheapest first:

1. **`red-teamer` agent** (Opus 5.6, effort high): one critic for plans, architecture, and decisions, run before code exists, when flaws are cheap.
2. **`war-council` skill:** named personas critique in parallel, and the orchestrator reconciles their findings. For consequential calls on spend, hiring, positioning, or program direction.
3. **Cross-model review** (`codex-run.sh review`): GPT-6.3 Astra reviewing Claude's diff, told to refute it. For consequential calls, run tiers 1 and 3 in parallel on the same brief.

**Make the critic terminate:** "Find the problems" is unbounded: a critic will always find some, including invented ones, and never signals completion. Since 2026-08-03 both `red-teamer` and `war-council` instead state what must be true for the plan to be correct (facts that must hold, people who must act, dependencies that must exist, numbers that must land in a range) and mark each condition supported, unsupported, or unknown. That is a bounded checklist with a stopping rule, and a condition nobody could challenge counts as a green light.

Prompts worth reusing:

- "Grill me on these changes and don't make a PR until I pass your test."
- "Prove to me this works." It diffs behavior between `main` and the branch instead of asserting success.
- "Knowing everything you know now, scrap this and implement the elegant solution."

## Lessons learned

### Architecture

1. **Context is the scarce resource.** Adaptive profiles, on-demand skills, subagents, and CLI offloading all exist to protect the context window. Large tool results, exploratory research, and whole-file reads are the biggest consumers.
2. **Split instructions into small rules files.** One large CLAUDE.md becomes hard to maintain; five focused files under `.claude/rules/` each stay reviewable.
3. **Domain knowledge belongs in skills.** Rules load every session and skills load on demand, so org context, brand guidelines, and program detail go in skills; naming, voice, and security stay in rules.
4. **Org deployment needs the two-branch context model.** Shipping internal paths and channel IDs to people who cannot open them wastes their context and misleads the model.

### Multi-model

5. **Several model families beat one.** Gemini brings Google Search grounding and a 1M-token window for large-file synthesis; GPT through Codex catches different bugs in review; in my use through September 2026, Claude had the deepest tool integration.
6. **CLI offloading is context economics.** When Gemini reads 15 files and returns 200 words, Claude ingests 200 words. Model quality is a separate question.
7. **Subscriptions are rate-limited.** Codex, agy, and grok add no marginal charge within included subscription allowances, but every platform has windows that bind, Claude's 5-hour bucket most often. The QUOTA line turns that into a routing signal.

### Workflow

8. **Never split research from writing.** A separate writer working from a researcher's notes loses the nuance the researcher saw.
9. **Spawn subagents to compress.** Protecting the main context from noise is the reason; speed is a side benefit.
10. **Continuity must survive an unclean exit.** Auto-memory, a task tracker, and `HANDOFF.md` replaced an `/end`-plus-state-files design on 2026-07-09, because that design lost everything whenever a session died before `/end`.

### MCP and integration

11. **Use the cheapest search that fits.** Native WebSearch and WebFetch for single lookups, a bulk search MCP for breadth and non-US queries, Jina Reader as the default page fetch, and credit-metered tools (Firecrawl at 1 credit per page, Perplexity per query) only for JS rendering, anti-bot, or synthesis.
12. **Some sites block every generic fetcher.** As of 2026-07-01, Reddit returned a 403 challenge to Firecrawl, Jina, WebFetch, and `curl` of the `.json` endpoints from my machine, and in my tests on the same date Claude's WebSearch returned no reddit.com results. A dedicated scraper (an Apify actor) or scripted browser works. LinkedIn needs a dedicated MCP for the same reason.
13. **Pin MCP versions when latest breaks.** A minor release of a chat MCP server once required an OAuth scope my token lacked; pinning the previous version fixed it. Read the changelog before upgrading.
14. **Custom MCPs are easy to build and easy to overpay for.** My Dynalist and Grok servers are thin wrappers over existing APIs. My GPT wrapper had the same shape and billed per token while the same models sat on a flat subscription.

### Subagent economics

15. **Pin the model on every subagent.** In my use through September 2026, Sonnet followed structured prompts (output formats, brand rules, tool preferences) as reliably as Opus. `Explore`, `Plan`, and `general-purpose` can inherit the session model, so pass `model` per call or set `CLAUDE_CODE_SUBAGENT_MODEL`.
16. **Design for context economy.** A researcher that runs 5 searches and returns 300 words saves the parent the 5 result pages; that is the whole economic case.
17. **A haiku tier pays off when the brief is mechanical.** Bulk edits, PR descriptions, and dependency scans run fine on Haiku 5.5 with explicit thresholds and a call budget. Task tracker CRUD moved back up to Sonnet.

### Scraping and data access

18. **Server-side and local IPs get different answers.** Reddit's `.json` endpoints still returned full comment trees to server-side workers on other IPs in July 2026 while 403-ing my laptop, so the same code can pass in CI and fail at the desk.
19. **Know each scraper's limits.** Firecrawl handles Cloudflare and JS rendering and is blocked on Reddit and LinkedIn; route those to dedicated tools up front.
20. **A database makes a good staging buffer.** When an automation platform hands data to Claude, a database both sides can reach by API (I use a Notion database) gives a schema and a status field (pending, triaged, drafted, published) that track the pipeline.

### Security

21. **Auto mode plus an allowlist beats blanket bypass.** Same low friction for common patterns, and novel commands still get a decision. Team deployments should use standard modes, since a `.claude/` folder in an untrusted repo can carry permissions.
22. **Confirm-before-send stays on in every mode.** A CLAUDE.md rule requires approval before any email, chat post, task change, or publish. Org-wide hard blocks belong in server-managed settings, which apply to every session.

### Operations and visibility

23. **A rate-limit statusline prevents budget surprises.** Reading the real 5h and 7d percentages from stdin replaced a cost proxy that needed recalibration. When 7d goes yellow, ease off high effort and parallel agents.
24. **Remote control must be armed automatically.** With `remoteControlAtStartup: true` every session is reachable from the phone from its first prompt.

### Claude Code versus Claude Desktop

25. **Never run one MCP server twice.** A manual filesystem server (logged as `[filesystem]`, healthy) beside the bundled directory connector (logged as `[Filesystem]`, "process exiting early") left one instance crash-looping. Removing the manual entry fixed it.
26. **`-32601 Method not found` on `resources/list` or `prompts/list` is normal.** A tools-only server declares `capabilities: { tools: {} }` and rejects that polling correctly. The real failure signatures are `transport closed unexpectedly` and `process exiting early`.
27. **Code and Desktop need different MCPs.** Claude Code has native file tools and Bash, so a filesystem MCP is redundant and `osascript` runs through the shell. Filesystem and macOS-control MCPs earn their place only in Claude Desktop.
28. **Pick one macOS-control tier and mind its privileges.** A single-tool AppleScript server needs only per-app Automation permission. A GUI-driving server with accessibility clicking, screenshots, and a shell runs unsandboxed with full Accessibility access, so scope it in its config and weigh it against any sensitive data synced to the machine.

### Effort, verification, and community advice

29. **Effort is a dial.** I ran `xhigh` for months on the theory that reasoning was free on a subscription. Subscription reasoning is rate-limited, and on Opus 5 high effort made ordinary work worse. `medium` is the global default, raised per task.
30. **Instructions written for an older model can hurt a newer one.** Guardrails that stopped earlier failure modes read to Opus 5 as constraints to satisfy, and satisfying them costs turns. Cutting a quarter of my global CLAUDE.md on 2026-08-03 changed no behavior.
31. **"Find the problems" never terminates.** "State what must be true, then check those things" turns an open-ended hunt into a checklist with a stopping rule.
32. **Handoffs are claims.** Re-run the check a subagent or Codex run reports and label the result observed or reported. It costs one command and catches confident summaries of code that was never written.
33. **Write the decision log before the work.** A summary written at the end is lost when the session has no end.
34. **Audit community advice against what you already run.** Of ten well-regarded recommendations I reviewed on 2026-08-03, four were already in place, three were counterproductive for this setup, and three were worth adopting. The most-cited one, a plugin for Claude orchestrating Codex, spent far more tokens on one feature in its own author's write-up than my wrapper spends on comparable work. Check the numbers in a post before adopting its pattern, and distrust benchmark tables with no cited source.
35. **`/login` switches every session on the config dir.** The login is stored per config dir, so a mid-conversation `/login` moves every parallel session on that dir too. Give the second account its own `CLAUDE_CONFIG_DIR` and share the rest by symlink.
36. **A shared temp-file name is a race.** Concurrent statusline renders writing one `.tmp` path corrupted the snapshot, and a strict parser then refused it forever. Use `mktemp` and treat an unreadable previous state as empty.
37. **Path-class rules belong in `ask`.** A deny never prompts, so it blocks the person as well as the model. Reserve `deny` for targets nobody should approve on reflex.

## License

Text © 2026 Alec Foster, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
