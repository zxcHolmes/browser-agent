# Browser Agent

A Chrome Extension that gives AI agents full control of your everyday Chrome browser — no Puppeteer, no special launch flags, no separate browser instance.

---

## Why Browser Agent?

Most browser automation tools (Playwright, Puppeteer) launch a **fresh, sterile browser instance**:

- No cookies → locked out of every site
- No saved sessions → blocked by login walls  
- Detectable bot fingerprints → anti-scraping triggers

**Browser Agent runs inside your everyday Chrome.** The extension reuses your existing cookies, active login sessions, and real browser fingerprint — the agent operates exactly as you would, bypassing most anti-bot measures transparently.

> Scrape sites you're already logged into. Automate internal dashboards. Post to social media. No authentication config needed.

---

## For AI Agents (Setup & Operating Guide)

If you are an AI coding agent operating Chrome through this repository, follow this workflow:

1. **First-time Chrome extension setup (user step)**
   If the extension is not installed in Chrome yet, ask the user to:
   - Open `chrome://extensions/` and enable **Developer mode**
   - Click **Load unpacked** and select this repository's `chrome-extension/` directory
   - Open extension **Settings → Browser Agent Proxy**, confirm the port (default `12345`), and click **Connect**

2. **Start the Go proxy bridge and wait for the extension**
   Before running any browser commands, check whether the proxy is up and connected to the extension:
   ```bash
   curl -sS http://127.0.0.1:12345/api/capabilities
   ```
   If the server is not running, start the Go bridge in the background from `browser-agent-proxy/`:
   ```bash
   cd browser-agent-proxy && go run .   # or: make run
   ```
   Then wait a few seconds and poll `GET /api/capabilities` until it returns `"success": true` with the loaded `implementationRevision` and `actions` list.

3. **Use, maintain, and grow the platform CLIs (`cli/`)**
   - Check the ready-made CLIs under `cli/` first (`youtube`, `twitter`, `tiktok`, `douyin`, `wechat_channels`, `medium`, `linkedin`, `facebook`, `publish_plan`, built on `cli/common/`).
   - **Maintain broken or outdated CLIs**: if an existing CLI fails because a website changed its DOM or lacks a feature you need (for example, native scheduling), fix and update that CLI (`main.py`, `probe.js`, `README.md`, and offline `tests/`) instead of leaving it broken.
   - **Precipitate reusable workflows**: if you build a reliable new site automation flow, turn it into a clean CLI under `cli/` following [cli/common/README.md](cli/common/README.md) (no local paths, personal accounts, or secrets).

4. **Modify the Go bridge or extension when capabilities are missing**
   - If the Go proxy or Chrome extension cannot satisfy your automation needs, you are welcome to modify them directly.
   - **Go bridge (`browser-agent-proxy/`)**: rebuild and restart it yourself, then verify with `GET /api/capabilities`.
   - **Chrome extension (`chrome-extension/`)**: Chrome extensions cannot reload themselves from outside; after editing extension files, **ask the user to reload the extension** on `chrome://extensions/`, then re-verify `GET /api/capabilities` before proceeding.

---

## What's in this repository

| Part | What it is | Docs |
|---|---|---|
| **Chrome extension** (`chrome-extension/`) | The core: tab registry, `chrome.debugger` bridge, and a built-in LLM agent with chat, scheduled tasks and history | [chrome-extension/README.md](chrome-extension/README.md) |
| **Browser Agent Proxy** (`browser-agent-proxy/`, Go, optional) | REST + WebSocket hub so external programs can drive Chrome through the extension | [API.md](API.md) |
| **Python CLIs** (`cli/`) | `agent.py` (LLM agent over the proxy API); platform publishing CLIs without API keys: `youtube/`, `twitter/`, `tiktok/` (posts, drafts, or scheduled), `douyin/`, `wechat_channels/`, `medium/`, `linkedin/`, `facebook/`, plus `publish_plan.py` and shared modules in `common/` | [cli/youtube](cli/youtube/README.md), [cli/twitter](cli/twitter/README.md), [cli/tiktok](cli/tiktok/README.md), [cli/douyin](cli/douyin/README.md), [cli/wechat_channels](cli/wechat_channels/README.md), [cli/medium](cli/medium/README.md), [cli/linkedin](cli/linkedin/README.md), [cli/facebook](cli/facebook/README.md), [cli/PUBLISHING.md](cli/PUBLISHING.md), [cli/common](cli/common/README.md) |
| **Agent skill** (`skills/`) | Instructions that let an AI coding agent use the proxy | [SKILL.md](skills/browser-agent-skill/SKILL.md) |

## Quick start

**Built-in agent** — no server needed:

1. Open `chrome://extensions/` → enable **Developer mode**
2. **Load unpacked** → select the `chrome-extension/` folder
3. Click the extension icon → Settings → configure your LLM provider (OpenRouter, OpenAI, Ollama, or any OpenAI-compatible API)
4. Click **▶ Open Chat**

**From your own code** — start the proxy, then connect the extension to it:

```bash
cd browser-agent-proxy
make run            # or: go build -o browser-agent-proxy . && ./browser-agent-proxy --port 12345
curl -s http://127.0.0.1:12345/api/capabilities
```

In the extension: Settings → **Browser Agent Proxy** → set the port → **Connect**. Only tabs created through the API are controlled; your own tabs are never touched.

```
Your App (HTTP REST)
      ↓
Go Proxy Server (WebSocket hub + event store)
      ↓
Chrome Extension (tab registry + chrome.debugger)
      ↓
Chrome Browser
```

## Example

```
$ python3 cli/agent.py "Open Hacker News and return the top 5 story titles"

[agent] model=gemma4:26b
[agent] prompt: Open Hacker News and return the top 5 story titles

[agent] iteration 1 — calling model...
  [tool call] create_tab({"url": "https://news.ycombinator.com/"})
  [tool result] {"tabId": 123, "isAttached": true, ...}

[agent] iteration 2 — calling model...
  [tool call] eval({"expression": "Array.from(document.querySelectorAll('.titleline > a')).slice(0, 5).map(a => a.innerText)", "tab_id": 123})
  [tool result] []

[agent] iteration 3 — calling model...
  [tool call] screenshot({"tab_id": 123})
  [tool result] {"path": "/tmp/tab123.png", "size_bytes": 532916}

[agent] iteration 4 — calling model...
  [tool call] read_image({"path": "/tmp/tab123.png"})
  [tool result] {"ok": true, "injected": true}

[agent] iteration 5 — calling model...
  [tool call] eval({"expression": "Array.from(document.querySelectorAll('.titleline > a')).slice(0, 5).map(a => a.innerText)", "tab_id": 123})
  [tool result] ["Darkbloom – Private inference on idle Macs", "Stop Using Ollama", "IPv6 traffic crosses the 50% mark", ...]

[agent] iteration 6 — calling model...
[agent] finished after 6 iteration(s)

FINAL ANSWER:
1. Darkbloom – Private inference on idle Macs
2. Stop Using Ollama
3. IPv6 traffic crosses the 50% mark
4. FSF trying to contact Google about spammer sending 10k+ mails from Gmail account
5. RedSun: System user access on Win 11/10 and Server with the April 2026 Update
```

The agent took a screenshot when JavaScript returned empty (page not yet rendered), used vision to understand the layout, then retried — all without human intervention.

---

## Python CLIs

```bash
# LLM agent over the proxy API (needs `requests` and `python-dotenv`)
cp cli/.env.example cli/.env   # set OPENROUTER_URL, OPENROUTER_API_KEY, OPENROUTER_MODEL
python3 cli/agent.py "Open Hacker News and return the top 5 story titles"

# YouTube upload and publish through Studio's web UI (standard library only)
python3 -m cli.youtube upload --video video.mp4 --title "Title" --mode draft

# A post on X with text, images or a video (standard library only)
python3 -m cli.twitter post --text "Hello" --image photo.jpg

# TikTok video posted immediately, saved as draft, or scheduled via TikTok Studio
python3 -m cli.tiktok post --video clip.mp4 --caption "Hello" --hashtag demo --draft
python3 -m cli.tiktok post --video clip.mp4 --caption "Hello" --schedule-at 2026-12-05T21:00:00+08:00
```

For most interactive use the extension's built-in chat is simpler than `agent.py`. Options, recovery model and exit codes are in each platform's README; to build a CLI for another site, start from [cli/common/README.md](cli/common/README.md).

## Skills

Browser Agent skill for your AI coding agent:

```bash
npx skills add zxcHolmes/browser-agent
```

## Documentation

- **[chrome-extension/README.md](chrome-extension/README.md)** — extension install, settings, agent tools, permissions
- **[API.md](API.md)** — proxy REST API reference, semantic actions, errors, runnable examples
- **[cli/youtube/README.md](cli/youtube/README.md)** — YouTube upload CLI
- **[cli/twitter/README.md](cli/twitter/README.md)** — X (Twitter) posting CLI
- **[cli/tiktok/README.md](cli/tiktok/README.md)** — TikTok posting, draft, and scheduling CLI
- **[cli/douyin/README.md](cli/douyin/README.md)** — Douyin upload and scheduling CLI
- **[cli/wechat_channels/README.md](cli/wechat_channels/README.md)** — WeChat Channels upload and scheduling CLI
- **[cli/medium/README.md](cli/medium/README.md)**, **[cli/linkedin/README.md](cli/linkedin/README.md)**, **[cli/facebook/README.md](cli/facebook/README.md)** — Medium, LinkedIn, and Facebook publishing CLIs
- **[cli/PUBLISHING.md](cli/PUBLISHING.md)** — multi-platform publication-plan runner (`cli.publish_plan`)
- **[cli/common/README.md](cli/common/README.md)** — shared modules for site CLIs and how to add a platform
- **[TESTING.md](TESTING.md)** — test suites and what they cover
- **[CLAUDE.md](CLAUDE.md)** — architecture and design notes (also linked as `AGENTS.md` for AI coding agents)

### Douyin (China) CLI

[`cli/douyin`](cli/douyin/README.md) supports video uploads, browser-local drafts, immediate or scheduled publication, content lists, and resumable jobs. The default proxy port is 12345; extension 2.1.6 (revision 10) is required. Run `python -m cli.douyin --help` for usage.

### WeChat Channels and publication plans

[`cli/wechat_channels`](cli/wechat_channels/README.md) supports uploads, publication, native scheduling, and content lists. [`cli.publish_plan`](cli/PUBLISHING.md) reads an explicitly supplied plan, reconciles complete platform lists, schedules episodes, and saves each confirmed result. It does not install background tasks.

### Medium, LinkedIn, and Facebook

Browser-only CLIs reuse your signed-in Chrome session without platform API keys or OAuth applications: [Medium](cli/medium/README.md) composes Markdown articles with interleaved local images; [LinkedIn](cli/linkedin/README.md) and [Facebook](cli/facebook/README.md) compose text/image posts. Commands include account checks, editor previews, verified drafts where supported, publication, bounded recent lists, task status, and recovery. Medium requires extension 2.1.7 (revision 11) for caret-aware text insertion. Runtime account data and job artifacts stay in private local state.
