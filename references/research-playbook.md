# Research playbook

Run all five tracks. Record every source as you go: URL, title, date, and the one fact you took from it. Prefer the last 18 months.

Before searching, write down 5–10 **keyword sets** describing the problem in the words *customers* would use (not the founder's jargon). Example for an econ revision app: "economics revision hard", "IB econ diagrams", "IGCSE economics notes", "how to study economics", "econ tutor expensive".

---

## Track 1 — Demand evidence

**Goal:** prove or disprove that real people have this problem, care about it, and would pay.

**Where to search** (use `site:` queries through web search):
- Reddit: `site:reddit.com <problem keywords>`, plus the niche subreddits you discover
- Quora: `site:quora.com <problem keywords>`
- Hacker News: `site:news.ycombinator.com <keywords>` (especially "Ask HN")
- X/Twitter: `site:x.com <keywords>` (often thin; note it if so)
- YouTube comments and video titles on the topic
- App store reviews of competitors (Google Play, App Store), G2, Capterra, Trustpilot, Product Hunt comments
- Niche forums, Discord/Slack communities if public, Facebook groups if indexed
- Google autocomplete-style phrasing: "how to <problem>", "best tool for <problem>", "<competitor> alternative"

**Known limits — handle honestly:**
- Quora and some forums often block full-page reads. Use search snippets, and note "snippet only" next to the quote.
- If a site can't be reached, say so in the report's methodology section. Don't silently skip it.

**Tag each piece of evidence:**
- `PAIN` — complaining about the problem
- `WORKAROUND` — describing a hacky current solution (strong signal)
- `WISH` — "I wish there was…"
- `PAY` — explicitly paying for or offering to pay for a solution (strongest signal)
- `MEH` — the problem exists but people shrug it off (negative signal)

**Collect 10–20 pieces of evidence.** Then rate demand:
- **Strong** — many recent PAIN/WORKAROUND posts and some PAY evidence
- **Moderate** — consistent PAIN, little PAY
- **Weak** — scattered, old, or mostly MEH
- **None found** — say what you searched

---

## Track 2 — Competitors (three tiers)

**Goal:** find everyone the customer could use instead, at every scale.

**Tier A — Giants / incumbents.** Big companies, or a feature inside a big product that already does this (e.g. "ChatGPT already does this for free", "Notion templates cover it"). Ask: could they ship this in one sprint?

**Tier B — Established players.** Funded or clearly profitable products in the niche. Search: "<category> software", "<problem> app", "best <category> tools <year>", "<competitor> alternatives", G2/Capterra category pages, Crunchbase mentions.

**Tier C — Recent launches (last ~12 months).** Founders at the same stage. Search:
- `site:producthunt.com <keywords>`
- `site:news.ycombinator.com "Show HN" <keywords>`
- `site:indiehackers.com <keywords>`
- `site:reddit.com/r/SideProject <keywords>`, r/startups, r/SaaS, r/indiehackers
- X/LinkedIn "just launched" posts

**For each competitor record:** name, link, tier, one-line positioning, pricing (see Track 3), any public traction signal (reviews count, ratings, followers, revenue posts, funding), and their **top 2–3 user complaints** from reviews. The complaints are where the founder's opening is.

Aim for at least 3 in each tier where they exist. If a tier is empty, say so; an empty Tier C can mean an open niche *or* a dead one, so cross-check with the graveyard.

---

## Track 3 — Pricing landscape

For every competitor found, record: model (free/freemium/subscription/one-time/usage), the entry price, the most popular tier, and currency. Note regional pricing if it exists (many tools charge less in India).

Then answer:
- Where does the founder's price sit: bottom, middle, top?
- Is there a free option good enough that most customers won't pay?
- Does the founder's price leave enough room to hit their revenue goal (see benchmarks)?

---

## Track 4 — Graveyard

**Goal:** find products in this niche that launched and shut down, and why.

**Search:**
- `<category> startup shut down`, `<category> startup failed`, `why we shut down <category>`
- `site:failory.com <keywords>` (Failory has a large startup-failure database and interviews)
- `site:indiehackers.com shut down <keywords>`, `site:reddit.com "shutting down" <keywords>`
- `site:news.ycombinator.com "shutting down" <keywords>` and post-mortem blog posts
- Product Hunt launches in the niche whose websites are now dead or parked (check the link)
- "<competitor> discontinued", "<competitor> acquired and shut down"

**For each failure record:** name, years active, what they tried, and the cause of death, classified as one or more of:
- `NO DEMAND` — people didn't want it enough
- `NO DISTRIBUTION` — couldn't reach customers affordably
- `MONETISATION` — users came but wouldn't pay enough
- `INCUMBENT` — a bigger player shipped it
- `RAN OUT OF MONEY/TIME` — founder burnout or runway
- `EXECUTION` — product or team issues
- `UNKNOWN` — shut down, reason not public

Only list failures you found a source for. If you find none, write: "No documented failures found in this niche. Searched: <queries>." Do not pad this section.

Finally, for each cause of death, ask: **what is this founder doing differently?** If the answer is "nothing", that's a major risk.

---

## Track 5 — Distribution reality

Take the founder's answer to question 10 (first 100 users) and check it:
- Does this channel actually reach the target customer? Find evidence (communities exist, sizes, engagement).
- Are competitors using it? How well?
- Is it saturated (e.g. every competitor running ads on the same keywords)?
- What does it realistically cost in time or money per user? Use the benchmarks file.

If the founder's channel looks weak, name 1–2 better channels that evidence supports.
