# 🔪 founder-gut-check

**Find out if your startup idea is worth building, before you waste 6 months building it.**

A free Claude skill. Describe your idea, answer 11 questions, and Claude digs through Reddit, Quora, Hacker News, app reviews and startup graveyards to tell you the truth.

No fake personas. No "73% of AI users would pay 🚀". Real evidence, with a link for every claim.

---

## ⚡ How it works

```
You:     "Gut check my idea: an app that turns IB economics notes into 30-second reels"

Claude:  Asks you 11 sharp questions
         (price, revenue goal, build time, hours/week, where your first 100 users come from...)

         Then goes digging 🔍
         ├── 💬 Is anyone actually asking for this?     → Reddit, Quora, HN, X, app reviews
         ├── 🥊 Who are you up against?                 → giants, established players, last-12-month launches
         ├── 💰 What do they charge?                    → full pricing table
         ├── 🪦 Who tried this and died?                → failed startups + why they shut down
         ├── 📣 Will your launch channel even work?     → checks it against reality
         └── 🧮 Can you actually hit your revenue goal? → shows the math

You get: A report that opens with the verdict  →  BUILD ✅  /  PIVOT 🔄  /  KILL ❌
```

## 👀 See a real report

**[Example: an animated econ-explainer app for IGCSE & IB students →](examples/econ-reels-app.md)**
Verdict: **PIVOT 🔄**, 31/70. The graveyard turned up 4 study apps that students loved but wouldn't pay for.

## 📄 What's in the report

**At the top, a one-minute read:**
- The verdict and the #1 reason behind it
- A gut-check score out of 70
- 5 things to do next
- A 7-day real-world test with a pass mark decided in advance
- The one pivot that would most improve your odds

**Below that, the deep dive:**
- Real quotes from real people, tagged 😤 pain · 🩹 workaround · 🙏 wish · 💸 would pay
- Competitors in 3 tiers, with their pricing and what their users complain about
- 🪦 **The Graveyard**: startups in your niche that died, and whether you're repeating their mistake
- 🧮 **The Math**: your goal ÷ your price → customers → signups → visitors, with churn
- A timeline check: build time vs your hours vs your deadline
- Every source, linked and dated

## 🛠 Install

**Claude Code**
```bash
git clone https://github.com/kushalict2022-collab/founder-gut-check ~/.claude/skills/founder-gut-check
```
Then type `/founder-gut-check` or just say *"gut check my idea: ..."*

**Claude app (web / desktop)**
1. Download this repo as a ZIP (green **Code** button → **Download ZIP**)
2. Upload the ZIP in Claude's skills settings
3. Turn on web search and say *"gut check my idea: ..."*

> In Claude Code it runs the research in parallel, so it's faster.

## 🧠 Why it hits different

| Other validators | founder-gut-check |
|---|---|
| Simulate fake customers | Uses only real public evidence |
| "Your TAM is $4.2B!" | "You need 412 paying users. Here's whether you can get them." |
| Lists the big competitors | Also finds who launched *last month* |
| Ignores failures | Digs up the graveyard 🪦 |
| Makes stuff up when it finds nothing | Says "nothing found" and shows what it searched |

## ⚠️ Honest limits

- It only knows what's public. Stealth competitors and quiet shutdowns won't show up.
- Some sites (Quora, X) block automated reading, so the report flags when it only saw snippets.
- The conversion benchmarks are rules of thumb. **The 7-day test is what actually validates your idea.**

## 🤝 Contribute

Found a better benchmark, a great graveyard source, or a bug? PRs welcome.

## 📜 License

MIT. Use it, fork it, ship it.

---

Built by [Kushal Rathi](https://www.linkedin.com/in/kushalrathi1) · If it saved you from a bad idea, drop a ⭐
