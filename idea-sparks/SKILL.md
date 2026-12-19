---
name: idea-sparks
description: Turn a real project's assets, content, constraints, and goals into concrete, prioritized next-step ideas. Use when the user asks "你还有什么想法吗", "还有什么可以加的", "下一阶段做什么", "给这个项目想点创意", "what else could we build", or wants suggestions or a roadmap for a website, app, repo, product, or personal project. Produces quick wins, bigger bets, and small easter eggs with one recommended pick. Not for implementing features, fixing bugs, code review, or generic brainstorming without project grounding.
---

# Idea Sparks

## Goal

Answer "what else?" with ideas that could only have been proposed after looking at **this** project. Ground every idea in real assets, constraints, and the user's current goals; make the list short, ordered by leverage, and easy for a busy person to choose from.

## Workflow

1. **Ground before generating.** Read the project's actual state before proposing anything:
   - pages/routes, recent changes, data files, README/docs, package scripts, deployment constraints;
   - already-working integrations, data sources, and unique assets the user has built (services, datasets, annotated repos, workflows, audience).
   Identify the user's goal (portfolio, storefront, learning, writing, community, internal tool) and any explicit boundaries.
2. **Build a leverage sheet.** List underused assets and visible gaps. Prefer things that already work but are hidden, manual loops that repeat, content that never leaves its silo, and unique skills the user can demonstrate.
3. **Generate through several lenses.** Use `references/idea-patterns.md`. Create 8–12 candidates quickly, then cut to 5–8 strongest. Each survivor needs: a real asset, a real user desire or pain, a concrete change, and "why this project".
4. **Classify and rank.**
   - Quick wins: days, low maintenance, visible value.
   - Big bets: a phase, larger payoff, needs design/content/ops.
   - Easter eggs: small delight or habit-forming touches.
   State effort/risk only when it changes the decision. Remove ideas that violate the project's constraints or the user's stated priorities.
5. **Write for a busy, capable user.** Lead with one thesis sentence, group ideas, make each idea self-contained, and end with one recommended pick plus a shorter first step if the user has limited time.
6. **Validate.** Re-read the list against the quality bar below; remove anything generic, duplicated, already implemented, or built on invented facts.

## Decision Tree

- **Open "what else" request** → produce the whole menu in `references/idea-patterns.md` style; include quick wins, bigger bets, and easter eggs.
- **Area-specific request** (e.g. "语音", "移动端", "内容", "变现") → keep 3–5 ideas in that area, still grounded; skip unrelated buckets.
- **User is clearly time-poor** → fewer ideas, clear order, one recommended first move; avoid follow-up questions.
- **User has previously parked an idea** → keep it parked unless they reopen it; do not re-pitch it as new. Record it in the project's roadmap when asked.
- **Project context is missing** → ask for the repo/link or a short brief; do not substitute a generic list. If only a small gap remains, state the assumption and continue.
- **User asks to implement** → stop ideating; follow the user's selected order and implement. This skill produces the menu, not the patch.

## Output Shape

- One-sentence thesis (what kind of next step the project needs now).
- 2–3 named groups, e.g. "短期小件", "值得一个阶段的大件", "小彩蛋".
- Per idea: bold name + 1–2 sentences on what it is and why this project. Add a concrete asset or real example. No implementation spec unless asked.
- Finish with "如果只选一个…" and, when useful, "一周内能落地的…".
- Keep it concise: usually 5–8 ideas. No filler, no flattery, no restating the whole project.

## Constraints

- Every idea must reference something real and specific; if you can't ground an idea, drop it.
- Do not invent traction, users, research findings, performance numbers, or content.
- Do not propose generic additions ("dark mode", "comments", "an AI chatbot") unless you tie them to this project's actual content, users, and constraints; prefer borrowing from patterns but adapting hard.
- Preserve the project's architecture and operating model. If an idea requires a new backend, cost, or ongoing dependency, say so plainly; it is not a quick win.
- Respect the user's goals and order. One-person projects cannot absorb high-maintenance proposals disguised as small features.
- Do not repeat already-implemented features. Check routes, data, and recent work first.
- When the user parks an idea for later, record it and leave it alone.

## Validation

- [ ] Each idea names a real project asset, data source, or existing capability.
- [ ] No idea duplicates a shipped feature.
- [ ] Each idea has a visible benefit for a specific audience (visitor, buyer, recruiter, the author).
- [ ] Effort labels are honest; quick wins really are small.
- [ ] Constraints and parked decisions are respected.
- [ ] One recommended pick is clearly stated and a short staged path is possible.
- [ ] No generic filler remains.

## Resources

- `references/idea-patterns.md` — leverage lenses, ranking heuristics, and anti-patterns; read for every ideation pass.
- `references/worked-example.md` — the full "Weather blog after CSDN integration" example and why it worked; read when calibrating tone, grouping, or specificity.
