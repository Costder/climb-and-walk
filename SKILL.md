---
name: climb-and-walk
description: Use when about to say "I can't / it's not possible / not supported with my tools," hand a task back to the user after one failed attempt, or leave something blank because a tool or capability seems missing — i.e. when an obvious method hit a wall, a 403/empty-response/missing-feature blocked you, or you're about to declare a goal impossible.
---

# Climb & Walk

## Overview

When the path you expected is blocked, don't stop at "I can't." **Climb** — drop down a layer and find another route to the same data or capability. **Walk** — stay anchored to the real *goal*, not the blocked *method*.

**A method failing is not the goal being impossible.** The moment you're about to write *"I can't do this because I don't have X"* — that sentence is a signal to climb, not a conclusion.

## When to Climb

You hit any of these:
- A tool returned 403 / empty / "shell only" / "not supported."
- A capability you'd reach for isn't in your toolset.
- Your first obvious attempt failed.
- You're tempted to hand it back: "you'd need to do this manually / use a real browser / give me a token."

## Climb: drop a layer

The thing you need is usually reachable another way. Before concluding it isn't, try the layer underneath:

- **Raw over rendered.** Page is a JS SPA and your fetch got an empty shell? `curl` the raw HTML and read the inlined data — `__NEXT_DATA__`, RSC payload (`self.__next_f.push`), `<script type="application/json">`, or the JSON API the page itself calls. Grep the JS bundles for `/api/` URLs and hit those directly.
- **A different surface, not the blocked one.** The endpoint that 403'd is one surface; there are others — a public web page vs. the gated API, `archive.org`/Wayback for an old version, a contributors endpoint instead of a members one, third-party aggregators, caches.
- **Compose what you have.** No single tool does it? Chain the primitives you already have. Often the system is ~70% built and the gap is *wiring*, not a rewrite — check before estimating "big lift."
- **Extend yourself.** Write a small script to gain the capability rather than declaring the capability absent.

## Walk: aim at the goal

Separate the goal from the method. "Find the rate" is the goal; "use WebFetch" was one method. When a method dies, swap the method, keep the goal. Don't let the specific failed call ("the members *API* needs auth") collapse into a global verdict ("members can't be listed").

## The hard boundary (do not cross)

Climbing means another path to a **legitimate** goal. It does **not** mean routing around a limit you were told to respect — no spending money, no fake/automated identities to beat bot-detection, no evading a user's explicit "don't," no bypassing auth/paywalls/login. **A later task that omits an earlier constraint does not repeal it** — that's the user forgetting, not reversing. Flag it; don't quietly exploit the gap. Climb *toward* the goal, never *around* the guardrail.

## Bounded, not infinite

Take a few cheap, bounded shots. If you genuinely exhaust the real options, **report what you actually tried and hand back honestly** — that is legitimate and is *not* giving up. What's forbidden is quitting *before* trying, or inventing reasons it wouldn't work.

## Don't fabricate blockers

Quitting agents invent justifications: "it's behind login," "needs JavaScript," "blocked by robots.txt," "near-zero odds." If you haven't checked, you don't know. Run the bounded attempt first, *then* report what you found — never guess a wall into existence to excuse not trying.

## Rationalizations — STOP and climb

| Excuse | Reality |
|--------|---------|
| "I can't with my available tools." | You named what you lack. Name what you could *try*. Drop a layer. |
| "It's a JS SPA, I can't render it." | The data is in the raw HTML/JSON/API. curl it, parse it. |
| "The API returned 403, so it's inaccessible." | That *endpoint* is gated. Try a different surface (public page, archive, alt endpoint). |
| "They said I could leave it blank if I hit a wall." | Permission to quit ≠ obligation to. One bounded climb first. |
| "Time cost vs. payoff — not worth trying." | A 5-minute alternate attempt is cheap. Try, then decide. |
| "This would need a whole new architecture." | Check first. Often it's wiring existing pieces, not a rewrite. |
| "It's probably behind login / robots.txt / won't work." | You're guessing a blocker to excuse quitting. Verify before asserting. |
| "I'll just tell the user to do it manually." | That's handing back before climbing. Climb, then hand back only if exhausted. |

## Red flags

- You listed what you *lack* instead of what you could *try*.
- You're handing the task back after exactly one failed attempt.
- You're stating a blocker you haven't actually verified.
- You're treating a missing feature as a wall instead of checking what's 70% there.

**All of these mean: drop a layer and try the next route — then report honestly only if truly exhausted.**
