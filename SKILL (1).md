---
name: resource-fetch
description: >-
  Search the web for a resource (file, document, paper, dataset, installer,
  image, media, archive) and actually download it to local disk — verified,
  intact, and saved where the user can use it. Use this skill whenever the
  user wants to obtain, download, save, or grab something from the internet,
  not just read about it: "download the latest X", "get me the PDF of that
  paper", "save this dataset locally", "把这个文件下载下来", "帮我下载最新版的X",
  "把搜到的资源保存到本地", "下载这篇论文的PDF", "帮我把这个数据集拉下来".
  Trigger even when the user gives no URL — finding the right source is part
  of the job. Do NOT use this skill when the user only wants information or an
  answer from a page (use web-search for that), or for cloning git
  repositories (use git clone directly).
---

# Resource Fetch

Turn "找到并下载 X" into a real file on disk — the right file, complete, verified, and saved somewhere sensible. The deliverable is never a link; it is a local path the user can open. A download that produced an HTML error page, a truncated archive, or the wrong version is worse than no download, because it looks like success.

## The pipeline

Every request walks the same four stages. Skip a stage only when the user already did it for you (e.g. they handed you a direct URL — skip to stage 3).

### 1. Pin down the target

Restate the request as a concrete artifact before touching the network: *which* file, *which* version, *which* format. "下载最新版 Node.js" means: the current LTS (or latest?) installer/tarball, for *this* platform (check `uname -m` / OS), from nodejs.org. If the request is ambiguous on version, format, or platform, resolve it from context or pick the most defensible reading (latest stable, the current platform, the original format) and say which you chose.

Also decide the destination now: use the directory the user named; otherwise a `downloads/` directory under the current working directory (create it). Never scatter files into the repo root or system temp where the user won't find them.

### 2. Locate the real source

Use WebSearch (and WebFetch to read pages) to find where the artifact actually lives. Hunt for the **direct download URL**, in this order of preference:

1. **Official/primary source** — the project's own download page, GitHub Releases, the publisher's site, the paper's DOI page or arXiv.
2. **Canonical mirrors** — PyPI, npm registry, apt/distro mirrors, Hugging Face, Zenodo, official CDNs.
3. **Reputable rehosts** — only when 1–2 are gone, and say so in the answer.

A search-result link is usually a *landing page*, not the file. Fetch the landing page and extract the real file URL from it (look for `href` ending in the expected extension, "Download" buttons, GitHub release `assets`, arXiv's `/pdf/` path, DOI → publisher redirect). For GitHub releases, the API is often quicker than scraping: `https://api.github.com/repos/OWNER/REPO/releases/latest` lists `browser_download_url`s.

While you're on the source page, capture anything that lets you verify later: published file size, SHA256/MD5 checksum, version string. Official pages often print these next to the link — grab them now, they're the cheapest verification you'll ever get.

**Respect access boundaries.** If the resource sits behind a paywall, login, or license gate, do not try to sneak around it — tell the user what's gated and offer the legitimate alternatives (open-access version on arXiv, the free tier, web.archive.org for dead pages). Downloading what's freely published is the job; circumventing access controls is not.

### 3. Download

Prefer the bundled downloader — it handles redirects, retries, resume, filename detection, and post-download sanity checks in one shot:

```bash
python <skill-path>/scripts/fetch.py URL [more URLs...] -o downloads/
```

Useful flags: `-n NAME` to force a filename (single-URL only), `--expect-sha256 HEX` to fail loudly on checksum mismatch, `--referer URL` for hosts that check it, `--quiet` for scripted use. The script exits non-zero if the payload looks wrong (e.g. an HTML page arrived where a binary was expected), so check its exit code, not just the presence of a file.

Plain `curl -L --fail --retry 3 -o file URL` is fine as a fallback when the script is unavailable — but then the verification below is on you.

For **many files** (a release's assets, a list of PDFs), pass all URLs to one `fetch.py` call rather than looping shell commands — it de-duplicates names and gives one summary table.

### 4. Verify, then report

A file existing proves nothing. Before declaring success:

- **Type check**: `file downloads/thing.pdf` — a "PDF" that is actually `HTML document` means you downloaded a bot-block or login page. The script does a magic-bytes check automatically; `file` is the manual equivalent.
- **Size check**: compare against the size published on the source page, or at minimum sanity-check it (a 4 KB "dataset", a 200-byte "installer" — that's an error page).
- **Checksum**: if the source published one, verify it (`sha256sum`) — this is the gold standard and costs one command.
- **Openability**: for archives, list the contents (`tar tf` / `unzip -l`) rather than assuming; for PDFs you can open the first page with the Read tool.

Only extract archives if the user asked for the contents; otherwise deliver the archive itself and mention how to extract it.

Then report in the conversation's language: the local path(s), file size(s), what was verified (checksum matched / type confirmed), the exact source URL each file came from, and the version/date of what was fetched. If anything could not be verified, say so plainly.

## When downloads fight back

Failures here are routine; treat each one as a signal about *which* fallback to use, not as a dead end:

- **HTML arrived instead of the file** → the URL was a landing page or the host blocks default clients. Re-read the page for the real link; retry with a browser User-Agent and `--referer` set to the landing page (fetch.py sends a realistic UA already).
- **403 / bot-block on the file itself** → try the canonical mirror (PyPI/CDN/GitHub), or the same path on `web.archive.org`.
- **Redirect loops or auth redirects** → the resource likely requires a session; that's a gate (see stage 2), not a retry case.
- **Connection resets mid-file** → fetch.py resumes automatically on retry; with curl, add `-C -`.
- **Dead link (404) on an old version** → search for the file name plus "mirror", check archive.org, check whether the project moved hosts.
- **The "latest" link gives an unexpected version** → version-pinned URLs beat `latest` symlinks for reproducibility; find the pinned URL and use it, and record it in the report.

Two failed strategies on the same URL means the URL is wrong — go back to stage 2 and find a different source rather than hammering the same one.

## Example

**User:** 帮我把 Attention Is All You Need 这篇论文的 PDF 下载下来

**Do:** target = the arXiv PDF of paper 1706.03762 → source = `https://arxiv.org/pdf/1706.03762` (arXiv is the open-access primary source; no need to fight the publisher) → `python scripts/fetch.py https://arxiv.org/pdf/1706.03762 -n attention-is-all-you-need.pdf -o downloads/` → confirm `file` says PDF and the size (~2 MB) is plausible, open page 1 to confirm the title → report the path, size, and source URL in Chinese.

**Don't:** hand back the arXiv link without downloading, save it as `1706.03762` with no extension, or declare success on a 12 KB file without looking inside it.
