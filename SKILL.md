---
name: web-search
description: >-
  Search the web to find current, factual information and deliver a verified,
  source-cited answer. Use this skill whenever the user wants to look something
  up online, research a topic, or find recent news, prices, releases, latest
  versions, official documentation, products, people, or events — and whenever
  they want to verify whether a claim, rumor, or piece of news is true
  (fact-checking). Trigger especially for anything time-sensitive or likely to
  have changed since the knowledge cutoff, even if the user never says the word
  "search". Chinese requests trigger equally: 帮我查一下X的最新版本、上网搜一下、
  现在X多少钱、最近关于X有什么新闻、这个消息是真的吗帮我核实/求证一下. Do NOT
  use this skill for searching local files, codebases, or project content
  (e.g. 查找文件里的字符串、在代码库里搜索函数) — use Grep/Glob for those.
---

# Web Search

Find things on the web and come back with a correct, current, well-sourced answer — not a pile of links, and never a guess dressed up as a fact. Answering from memory is exactly the failure mode this skill exists to prevent: if the question is about the live world (versions, prices, news, schedules, people, products), memory is stale by definition.

## Tools

- **WebSearch** — keyword search over the web; returns result titles, snippets, URLs, and often a synthesized summary of the results. Use it to *discover* sources. Treat the synthesized summary as just another snippet: it can be stale or wrong, so it never counts as verification.
- **WebFetch** — takes a URL *plus a prompt*; a smaller model reads the page (converted to markdown, possibly truncated) and returns its answer to your prompt. You get an extraction, not the raw page — so the prompt must ask for exactly what you need: the specific fact **verbatim**, the page's own published/updated date, and an explicit note if the page doesn't contain the fact (so the sub-model doesn't infer one).

In some environments these tools are deferred and must be loaded first (e.g. via ToolSearch) — load them before concluding they're unavailable. If they're genuinely unavailable or blocked, say so plainly and answer from knowledge only with an explicit staleness warning — do not silently substitute memory for search.

## Workflow

1. **Pin down what "found it" means.** Before searching, restate the target as a concrete, checkable fact: "the current LTS version number and its EOL date", "the price of X on the official store", "whether claim Y is true and who says so". If the request is ambiguous ("查一下那个新模型"), resolve ambiguity from conversation context, or pick the most likely reading and say which one you chose.

2. **Write 2–3 query variants.** Queries are keywords, not sentences. Vary the angle, not just the wording:
   - core keywords: `nodejs lts version schedule`
   - official-source angle: `site:nodejs.org release schedule`
   - freshness angle: add the current year, or words like "latest", "release date"

   Run the most promising variant first and keep the rest as fallbacks for when triage shows weak or off-target results — don't burn all three up front. Pick the query language by where the answer lives, not by the language of the conversation: technical/global topics → English queries; China-specific topics (国内政策、本地服务、中文产品) → Chinese queries. When genuinely unsure, run one of each.

3. **Triage before reading.** Scan titles and URLs first. Prefer, in order: the primary source (official site, original announcement, the paper, the repo, the filing) → established reference/news sites → everything else. Skip SEO listicles, content farms, and pages whose title over-promises ("Top 27 Best…"). A result's date matters as much as its rank — a #1 result from three years ago loses to a #5 result from last month for anything time-sensitive.

4. **Fetch and read 2–4 pages.** Read the primary source first. Write the fetch prompt to pull the exact fact and the page's own date (published/updated), which often differs from the search snippet's date.

5. **When a fetch fails, switch — don't stall.** Fetch failures are routine, not exceptional:
   - *Redirect notice* → WebFetch doesn't follow cross-host redirects automatically; re-issue the fetch against the URL it reports.
   - *Empty or boilerplate content* → the page is likely rendered client-side; move to another source (a different result, the site's docs or press-release page) instead of retrying the same URL.
   - *Paywall / 403 / bot-block* → try the original primary source, alternate reputable coverage, or the page on web.archive.org.
   - *PDF* → WebFetch may not parse it; download the file (e.g. `curl`) and open it with the Read tool, which handles PDFs page by page.

   A failed or empty fetch never counts as verification. If, after all fallbacks, only snippets support a fact, say so in the answer and lower your confidence accordingly.

6. **Cross-check anything that matters.** For a load-bearing fact — a number, a date, a "yes/no is it true" — confirm it in two independent sources, where "independent" means one is not just quoting the other. If sources disagree, do not average or pick silently: report the disagreement, which source says what, and which is more likely correct and why (recency, primacy, authority). One caveat: when every account traces back to a single primary source (a company announcing its own change), reading that primary source carefully beats collecting second-hand echoes — cross-checking earns its keep on contested or numeric claims.

7. **Iterate on misses.** If the results are off-target, diagnose before re-querying: too broad → add a distinguishing keyword or quoted phrase; polluted by a dominant homonym → exclude it (see operators below) or restrict the domain; nothing at all → the term may be wrong, so search for the concept's more common name first. Two or three rounds of refinement is normal; ten near-identical queries is a sign to change angle instead.

8. **Answer.** Lead with the answer in the conversation's language. Then sources and caveats (see format below).

## Narrowing results

For domain restriction or exclusion, prefer WebSearch's `allowed_domains` / `blocked_domains` parameters when available — the tool enforces them. Query-string operators are passed to the search backend and *may be silently ignored*, so treat them as query-shaping hints, not guaranteed filters:

| Operator | Effect | Example |
|---|---|---|
| `"..."` | exact phrase | `"context window" pricing` |
| `site:` | one domain only | `site:github.com playwright chromium path` |
| `-term` | exclude | `python packaging -conda` |
| `filetype:pdf` | documents (then fetch via curl + Read, see step 5) | `annual report 2025 filetype:pdf` |

Use sparingly — one operator per query usually beats three.

## Freshness discipline

- Take today's date from the session context; if it isn't provided, run `date` rather than assuming the year from memory — a guessed year is the exact staleness failure this skill exists to prevent. Include the current year in freshness-sensitive queries.
- Every dated claim in the answer carries its date: "as of the July 2026 release notes…".
- A page with no visible date is a weak source for a time-sensitive fact — keep looking, or flag it.

## Answer format

Lead with the direct answer — the fact the user asked for, stated plainly, with its as-of date if time-sensitive. Follow with supporting detail only where it changes what the user would do. End with a sources list labeled in the conversation's language ("Sources:" / "来源:"), one line per source, naming the site rather than pasting a bare URL — this shape, as plain text, not a code block:

```
来源:
- Node.js Release Schedule (nodejs.org) — https://nodejs.org/en/about/previous-releases
- endoflife.date — https://endoflife.date/nodejs
```

If something could not be verified, or sources conflicted, say so in the answer itself — an honest "unconfirmed" is worth more than a confident wrong number.

## Example

**User:** 帮我查一下 Node.js 现在的 LTS 版本是多少

**Do:** define target (current Active LTS version number, as of today) → query `site:nodejs.org release schedule`, holding `nodejs current lts version <year>` in reserve → fetch the official release page with a prompt asking for the version table verbatim and the page's date → cross-check on endoflife.date → answer in Chinese: version number, as-of date, two sources.

**Don't:** answer "22" from memory, trust the search summary without fetching, or paste five result links and ask the user to pick.
