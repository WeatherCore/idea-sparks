# Worked Example — The Weather Blog After CSDN Integration

## Context

The project was an Astro static personal site with 30 Xianyu note previews, 42 GitHub repo pages, 9 long-form articles, and 19 CSDN problem mirrors, plus a search index, timeline, a working TTS service, an existing Cloudflare Worker, and a strong static-first constraint. The owner had two goals:

- **A**: help the Xianyu storefront
- **B**: build a portfolio (primary)

The question was simply: **"你还有什么想法吗"**.

## Answer that worked

The response was structured as "short-term small items → big bets → easter eggs", with a short list per bucket and one explicit recommendation.

| Bucket | Ideas |
|---|---|
| 短期小件 | 1. Scheduled auto-sync + visible data freshness. 2. CSDN mirror polish: TOC, syntax highlighting, series prev/next. 3. Voice coverage: add "朗读本文" to CSDN posts and note previews using the existing TTS service, with chunking. |
| 值得一个阶段的大件 | 4. "问湖": a site-wide grounded Q&A/RAG with citations over the 100+ existing items. 5. Tools & projects entry: surface live tools and write case studies for flagship repos. 6. SQL practice room: use `sql.js` so visitors can run SQL and self-check. |
| 小彩蛋 | 7. Daily pick from CSDN/notes. 8. Local bookshelf/read progress in `localStorage`. 9. PWA/offline reading. |

The answer ended with: "If I had to pick one, 问湖. If you want something visible within a week, do the tools/projects entry + CSDN reading polish + scheduled sync."

## Why it worked

- **Grounded in the real project**: every idea named an existing asset (the TTS service, the Workers, 100 indexed items, 42 READMEs, 19 CSDN mirrors, the static-first architecture).
- **Respected the goals**: the portfolio goal drove tools/case studies, RAG as a showcase, and SQL practice; the storefront goal stayed visible through the existing note/preview path.
- **Honest effort ladder**: no quick-win idea required a new backend; the RAG idea was explicitly a big bet.
- **Reused integrations**: TTS extended to new content types; the CSDN mirror extended into interactive practice; the search corpus extended into RAG.
- **An explicit recommendation and a fallback**: the user could choose by ambition and available time.
- **No generic filler**: no "add dark mode", no "add comments", no "write more content".
- **Concise and scannable**: the same ideas with long implementation specs would have buried the decision.

## Reusable takeaway

For every ideation pass:

1. Find the **existing assets** the owner underestimated.
2. Bridge them to a **goal/audience** the owner cares about.
3. Put ideas on an **effort ladder** and name the one you would pick.
4. Leave the user with a **clear first move**, not a homework assignment.
