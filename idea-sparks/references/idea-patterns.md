# Idea Patterns

Use these as **lenses**, not as a checklist. The output should feel native to the project, not like a list of startup features.

## Lenses

| Lens | Question to ask | Typical idea |
|---|---|---|
| Leverage what already exists | What already works, collects data, or represents real skill but is buried or underused? | Turn an existing dataset/service/README into a visible product surface |
| Close the loop | Which recurring manual step could become automatic, scheduled, or visibly accounted for? | Scheduled build/sync, public freshness timestamp, deploy hook |
| Let visitors act | Where is the archive currently read-only but could be tried, run, listened to, or compared? | Browser SQL practice, audio reader, interactive filters |
| Turn content into a tool | Which expertise already on hand could become a small tool or exercise? | SQL drill, checklist, converter, calculator, quiz |
| Surface hidden value | Which live demos, tools, flagship projects, or best work are hard to find? | `/projects/` page, live tool cards, case studies |
| Connect two audiences | What does a buyer, recruiter, or reader need next? Is there a path between them? | Note → trial → storefront; repo → try demo; article → related product |
| Add memory or progress | What could persist for a visitor without requiring an account? | Local bookshelf, "read" progress, draft saving |
| Fit into the pocket | What makes a return visit or offline moment better? | PWA/offline reading, service worker, installable manifest |
| Small rituals | What can create a reason to come back without spam? | Daily pick, weekly digest, rotating "today" card |
| Reduce maintenance risk | What will rot, get blocked, or fail silently? | Freshness labels, cache fallbacks, failure notices |
| Join existing features | Do any two working parts naturally make each other more useful? | Voice service + new content types; search + Q&A; CSDN + practice |
| Make the archive navigable | Where do readers have to do too much hunting? | Series prev/next, TOC, related items, better grouping |

## Ranking Heuristics

1. **Specificity**: Does it depend on this project's real assets? If it would work equally for any site, sharpen or discard.
2. **One-click discoverability**: Will the intended audience see it from a page they already use? A hidden gem is still hidden.
3. **Leverage**: How much existing work does it reuse (data, services, code, content, brand)?
4. **Time-to-value**: Can a useful version ship in hours/days instead of a quarter?
5. **Low maintenance**: Static-first, no-cron assumptions, graceful failure, no content treadmill.
6. **Goal fit**: Which user goal does it serve — portfolio, storefront, knowledge base, writing, learning, recruiting?
7. **Emotional payoff**: Does it make the site feel alive, personal, or memorable rather than only "complete"?
8. **Honest cost**: If it needs a new backend, paid API, moderation, or legal review, label it as a big bet, not a small delight.

## Anti-patterns

- Generic additions with no project hook: dark mode, comments, a chat widget, "AI-powered" anything.
- An AI chat that ignores the project's corpus; bolted-on AI is not a product idea.
- A new backend when localStorage, a static page, or the existing Worker/FC already covers the need.
- "Write more content" presented as a small task; sustained content is its own project.
- Fake metrics, invented user research, or "we'll get thousands of users".
- A high-maintenance feature hidden in the quick-wins bucket.
- Re-pitching a parked idea; reopening it without the user is disrespecting their priorities.
- A long menu of near-identical variants; choose the distinct ones.

## Choosing a Recommendation

Prefer one of these shapes:

- **Biggest differentiator**: uses the project's unique assets and would be hard for someone else to copy quickly.
- **Best first week**: combines two or three quick wins that visibly change the site.
- **Audience converter**: moves a visitor toward the user's primary goal (a sale, a demo, a hire, a subscription).

State both when useful: "If only one → X. If you want something in a week → Y + Z."

## Open Questions Worth Asking Only When Blocking

- Who is the primary visitor: buyer, recruiter, peer, or the author?
- Is there a hard constraint (no backend, no new spend, no maintenance burden)?
- What has already been tried or parked?

If the project itself answers these, do not ask.
