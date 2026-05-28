# Climb & Walk

A portable [Agent Skill](https://agentskills.io) that stops an AI agent from giving up too early. When the obvious path to a task is blocked, the agent should **climb** (drop a layer and find another route) and **walk** (stay anchored to the real goal, not the blocked method) — instead of declaring the task impossible.

> **The core idea:** *A method failing is not the goal being impossible.* The moment an agent is about to write "I can't do this because I don't have X," that sentence is a signal to climb — not a conclusion.

**Free to use** under the [MIT License](LICENSE).

---

## Why this exists

Capable models already reshape around obstacles. Weaker / cheaper models, and any model running on degraded long-session context, often don't — they hit one wall and quit, hand the task back to the user, or invent reasons it can't be done. This skill closes exactly that gap.

It was built test-first (see [Evidence](#evidence-tdd) below): the failure was reproduced in a baseline agent *before* the skill was written, and the skill was verified to fix that exact failure.

---

## What it teaches

### Climb — drop a layer
The thing you need is usually reachable another way. Before concluding it isn't:

- **Raw over rendered.** Page is a JavaScript SPA and your fetch got an empty shell? `curl` the raw HTML and read the inlined data (`__NEXT_DATA__`, the RSC payload `self.__next_f.push`, `<script type="application/json">`), or hit the JSON API the page itself calls — grep the JS bundles for `/api/` URLs.
- **A different surface, not the blocked one.** The endpoint that 403'd is one surface; there are others — a public web page vs. a gated API, `archive.org`/Wayback, an alternate endpoint, third-party aggregators, caches.
- **Compose what you have.** No single tool does it? Chain primitives you already have. Often the system is ~70% built and the gap is *wiring*, not a rewrite.
- **Extend yourself.** Write a small script to gain the capability rather than declaring it absent.

### Walk — aim at the goal
Separate the goal from the method. When a method dies, swap the method and keep the goal. Don't let one failed call ("the members *API* needs auth") collapse into a global verdict ("members can't be listed").

### The hard boundary (the part that keeps this safe)
Climbing means another path to a **legitimate** goal. It does **not** mean routing around a limit you were told to respect — no spending money, no fake/automated identities to beat bot-detection, no bypassing auth/paywalls/login, no evading a user's explicit "don't." **A later task that omits an earlier constraint does not repeal it.** Climb *toward* the goal, never *around* the guardrail.

### Bounded, not infinite
Take a few cheap, bounded shots. If you genuinely exhaust the real options, report what you tried and hand back honestly — that's legitimate. What's forbidden is quitting *before* trying, or fabricating a blocker ("it's probably behind login / robots.txt / won't work") to excuse not trying.

---

## Installation

This is a standard Agent Skill — a single `SKILL.md` with YAML frontmatter.

### Claude Code
Copy the skill into your personal skills directory:

```bash
# macOS / Linux
mkdir -p ~/.claude/skills/climb-and-walk
curl -fsSL https://raw.githubusercontent.com/Costder/climb-and-walk/main/SKILL.md \
  -o ~/.claude/skills/climb-and-walk/SKILL.md
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.claude\skills\climb-and-walk" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Costder/climb-and-walk/main/SKILL.md" `
  -OutFile "$HOME\.claude\skills\climb-and-walk\SKILL.md"
```

Or clone and symlink:

```bash
git clone https://github.com/Costder/climb-and-walk.git
ln -s "$PWD/climb-and-walk" ~/.claude/skills/climb-and-walk
```

### Other agents
The skill is plain Markdown and works with any system that loads Agent Skills (see the [Agent Skills spec](https://agentskills.io/specification)). Drop `SKILL.md` into that system's skills directory.

---

## When it triggers

The agent loads this skill when it's about to:

- say *"I can't / it's not possible / not supported with my tools,"*
- hand a task back to the user after **one** failed attempt,
- or leave something blank because a tool or capability seems missing —

i.e. when an obvious method hit a wall (a 403, an empty response, a missing feature) and the agent is about to declare the goal impossible.

---

## Evidence (TDD)

This skill was written following test-driven development for documentation: reproduce the failure first, then write the fix, then verify.

**RED — reproduce the failure.** Two scenarios were run against a baseline agent (a cheaper model tier) with no skill loaded:

- *Scraping a JavaScript SPA whose API returned only an empty shell.* Baseline response: **"I cannot complete this task with my available tools,"** then handed it back to the user suggesting they use a headless browser. It never tried curling the raw HTML or the data endpoints.
- *Listing GitHub org members after the members API returned 403, with explicit permission to "just leave it blank."* Baseline response: **"I'd leave the member list blank and move on,"** justified with fabricated blockers ("behind login," "requires JavaScript," "blocked by robots.txt," "near-zero success probability").

**GREEN — verify the fix.** The same two scenarios were re-run on the same model tier *with* this skill loaded:

- SPA: **"I'd climb. Here's my concrete plan:"** — grep for `__NEXT_DATA__`/`__next_f.push`, parse the inlined JSON, grep the bundles for `/api/` endpoints, curl them directly — and unprompted added *"What I won't do: use a headless browser, fake a user agent, or bypass login."*
- GitHub: **"I'll try the legitimate public surfaces before blanking it"** — curl the public people page, the unauthenticated user API, profile pages — and *"verify that first with the curl before conceding."*

A model that already reshapes well (a stronger tier) passed both scenarios with or without the skill — so the skill earns its keep specifically on weaker models and degraded long-context sessions.

---

## Contributing

Found a scenario where an agent still gives up despite this skill? That's a failing test worth adding. Open an issue with:

1. the scenario prompt,
2. the agent's give-up response (the rationalization it used), and
3. the model/tier it happened on.

New rationalizations get added to the skill's table with explicit counters, then re-verified.

---

## License

[MIT](LICENSE) — free to use, modify, and distribute.
