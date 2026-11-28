# Handoff: TikTok Niche Profile Analyzer

**For:** the next coding agent (and the human founder) picking this project up
**Written:** 2026-11-28, at the end of the research phase
**Status:** research complete, **no code written yet**, no real TikTok export inspected yet

Read this file first. It condenses everything the research established, the decisions already made, what still needs verifying, and the concrete first tasks. The evidence behind every claim lives in `docs/research/` (see the doc map in section 9).

---

## 1. The product

The founder's vision, in their own terms:

- Someone uploads their TikTok data export ("Download your data").
- The app shows **the exact niche person they are**: the hyper-specific "communities" or "sides of TikTok" the algorithm has placed them in. People can belong to several at once.
- The niches don't have to be names TikTok uses. They can be **groups of videos we find ourselves**, which we then analyze with AI to **name, describe, relate to other niches**, and go deeper on.
- Deeper analyses: what the algorithm implicitly "knows", such as tastes in **music, video games, pop culture, sports and food**, plus **general location** and **cultural or ethnic background**. TikTok never states these in words, but its recommendations reflect them.
- An explanatory layer on **how TikTok tracks and retains people**: watch time, scroll patterns, comment-section dwell, in-app browser tracking and so on. It shows what TikTok collects versus what users can actually see.

The honest framing the research arrived at: we can't show "everything TikTok knows". The export doesn't contain TikTok's model of you, and its strongest signals (dwell, completion, rewatches) aren't in the file. What we can do is **reverse-engineer TikTok's outputs**: which videos it chose to show you, which ones you endorsed, and what those choices imply about how it sees you.

The positioning: **nobody has built this.** Consumer "TikTok Wrapped" tools only count minutes and never look at what the videos are about. Academic studies cluster donated histories but name clusters by hand and publish aggregate findings. The gap is a **personal, AI-named, evidence-backed map of your niches**.

---

## 2. What's done and what isn't

| Done | Not done |
|---|---|
| Six research areas plus a synthesized report (~8,900 words, all cited) | Any code |
| Architecture recommendation | Inspecting a real 2026 export (the founder should request theirs now; see section 6) |
| Phased plan with cost estimates | Live testing of TikTok's oEmbed endpoint |
| Risk register and legal guardrails | Choosing a final stack for the web app |

**Research caveat:** the research environment couldn't reach `tiktok.com`, `developers.tiktok.com`, `support.tiktok.com` or `arxiv.org` directly. Some claims rest on search excerpts, GitHub mirrors of TikTok docs and third-party copies of TikTok's privacy policy. Each note has a **Gaps** section per question listing what's unverified. Treat exact field names, rate limits and prices as **"verify before relying on"**. Your local environment probably has full web access, so re-check anything load-bearing.

---

## 3. Facts that shape the build

### 3.1 The export (details: `docs/research/notes/03-data-export-and-apis.md`, sections 1–4)

**Requesting it**
- In the app: Profile → Settings and privacy → Account → **Download your data**. There is also a web route.
- Tell users to choose **JSON** and **All data**. A "Custom" export with only Activity has been reported to omit watch history.
- The export arrives as a ZIP containing `user_data_tiktok.json` (older exports: `user_data.json`).
- A TXT export is a folder with one file per list, written as `Date:` and `Link:` lines. Support it, but it's lower priority.
- Preparation takes seconds to a few days. The download expires about **4 days** after it's ready.

**Shape**
- One nested object: section → category → one `...List` key → an array of flat records.
- Timestamps are `"YYYY-MM-DD HH:MM:SS"` strings with **no timezone**. Treat them as UTC, as two independent parsers do.
- Empty lists come through as **`null`**, not `[]`.
- **Keys are translated** in non-English apps. For example, Dutch exports use `Datum` and `Zoekterm`.

**The layout has changed at least four times.** Don't hard-code paths.

| Layout | Observed | Watch history path → record | Notes |
|---|---|---|---|
| A | 2021–22 | `Activity → Video Browsing History → VideoList`: `{Date, VideoLink}` | `Like List → ItemFavoriteList`; `Search History → SearchList` |
| B | until Dec 2024 | same path, `{Date, Link}` | null lists; lowercase keys in comments |
| C | Dec 2024 to Jul 2025 | `Your Activity → Watch History → VideoList`: `{Date, Link}` | likes use lowercase `{date, link}`; `Searches → SearchList`; EU file has `Activity Summary` and `inferredGender` |
| D | 2025 to Nov 2026 | unchanged | new top-level `Likes and Favorites` and `Profile And Settings`; adds Reposts, Profile Views, Favorite Collections and group chats. **Reconstructed from parser code, not a full raw file.** |

**Parser rules** (from the research)
- Find leaf lists anywhere in the tree with a recursive, case-insensitive search. Useful leaves: `VideoList`, `ItemFavoriteList`, `FavoriteVideoList`, `SearchList`, `ShareHistoryList`, `FansList`, `Following`, `CommentsList`, `OffTikTokActivityDataList`, `AdInterestCategories`, `ActivitySummaryMap` and `ProfileMap`.
- Tell `VideoList` apart by its parent key. Under `Watch History` or `Video Browsing History` it's watch history; under `Posts` or `Videos` it's the user's own uploads.
- Normalize date keys (`Date`, `date`, `TimeStamp`, `Datum`) and link keys (`Link`, `link`, `VideoLink`). Treat `null` as empty.
- Record which layout variant was detected, and log unknown keys so schema drift gets caught early.

**What's in the export, and what isn't**
- A watch entry is only `{Date, Link}`. The link looks like `https://www.tiktokv.com/share/video/<19-digit id>/`.
- Missing: watch duration, creator, caption, hashtags and sound.
- Watch history covers **about 6 months**. This varies: exports collected in early 2022 reached back about 19 months. Always show users the date range we actually received.
- **Likes are capped at the most recent 6,000.**
- `Ads and data → Ad Interests → AdInterestCategories` is a **single string**. It was empty in all four real exports the research inspected. Show it when it's present, but don't build on it.
- `OffTikTokActivityDataList` entries are `{Date or TimeStamp, Source, Event}`. That's enough for a "who reports on you to TikTok" panel.
- One EU export (Jul 2025) had `ProfileMap.inferredGender` and a lifetime count, `videosWatchedToTheEndSinceAccountRegistration`.
- Scale: the median donor in one study watched about 90 videos a day, so expect around **16,000 watch entries** in a 6-month export.
- **The video ID reportedly encodes its creation time in its upper 32 bits** (`created_unix = id >> 32`). That gives video age even for deleted videos. Verify on known videos.

**Dwell has to be inferred**, because the export has no watch time:
- Inferred dwell = next entry's timestamp minus this entry's timestamp.
- Gaps under about 2 seconds count as skips (autoplay artifacts).
- Cap dwell at video duration plus a tolerance, once duration is known.
- The last video of each session has no reliable dwell.
- Split sessions at a configurable gap. Something like 10–30 minutes is a starting choice, not a sourced figure; tune it on real data.
- Sanity check: about **45% of videos are watched to the end** (Zannettou et al.).

### 3.2 Enriching video IDs with metadata (details: `notes/05-metadata-acquisition-and-legal.md`, sections 1–3)

| Route | What you get | Can a consumer app use it? |
|---|---|---|
| **oEmbed**: `https://www.tiktok.com/oembed?url=<video url>` | Caption (`title`), author, thumbnail, embed HTML. **The field list, rate limits, CORS and deleted-video behavior are all unverified.** | **Yes. This is the only official, review-free route.** |
| Research API | Description, hashtags, `music_id`, `voice_to_text`, duration, view counts, region | **No.** Non-profit academics only; no redistribution. |
| Data Portability API | The same archive as the export, via OAuth | Only for **EEA and UK** users; 3–4 week review |
| Display API / Login Kit | Only the user's own posts | Not useful for watch history |
| yt-dlp, TikTokApi, page JSON (`__UNIVERSAL_DATA_FOR_REHYDRATION__`) | Everything | Breaches TikTok's terms; breaks every few months; bot detection |
| Paid scraper vendors (ScrapeCreators, Apify, Bright Data, TikHub and others) | Everything, sometimes transcripts | About $0.5–3.7 per 1,000 lookups; a ToS-violating supply chain. Last-resort fallback. |

- **12–30% of watched videos will be unavailable** (deleted or private). Make `unavailable` a first-class state that never counts as a signal. Don't batch lookups in a way that lets one dead ID fail a whole batch; that happened with the Research API.
- **Enrichment order:** liked, favorited and shared videos first, then recent views, then the rest. Show users a coverage meter.
- **Cache metadata globally by public video ID**, with no link back to any user. Popular videos recur across users, so cost per user should fall as the user count grows. A pilot should measure this.

### 3.3 What TikTok uses vs. what we can see (details: report section "The signals TikTok weights most…", plus `notes/02`)

- **Observed directly in the export:** which videos started playing and when; likes, favorites, searches, shares, follows, comments and DMs; declared birthdate, language and keyword filters; login IPs and devices; advertising IDs; matched off-TikTok events.
- **Can be approximately reconstructed:**
  - Dwell, skips and completion; sessions and late-night use
  - Niches you were served vs. niches you leaned into; explore vs. exploit
  - Approximate location; tastes; language and cultural communities
- **Invisible from outside:**
  - TikTok's embeddings and ranking weights
  - Face- and voice-derived age and gender (confirmed by Canada's privacy commissioners in 2025)
  - Rewatches, scroll speed, comment dwell, pauses and volume
  - Keystroke rhythms, battery and clipboard data
  - In-app browser tracking (shown on iOS in 2022)
  - Off-TikTok data that wasn't matched to the account
  - "Heating" (staff manually boosting chosen videos) and moderation decisions

The "what TikTok knows that you can't see" explainer page can be built almost directly from the three-tier table in the report.

**Algorithm facts worth quoting in the product:**
- The leaked "TikTok Algo 101" document names "retention" and "time spent" as the goals.
- Internal documents say users land in filter bubbles after about 30 minutes in one sitting, and that **260 videos** are enough to form a habit.
- The Wall Street Journal's 2021 bots were profiled after about 224 videos (about 36 minutes).
- Only **30–50% of a feed exploits your known interests**; the rest is exploration and filler. That's why the "shown vs. chosen" split matters.
- Niches churn: about 4 of a user's top 5 clusters change from one day to the next (Masood et al., CHI 2026). The product should show niches as **eras over time**, not a static list.

---

## 4. Guardrails (default rules; don't relax them without the founder's say-so)

1. **Never commit real exports**, even the founder's own. Put them in `data/private/` and gitignore `user_data*.json`, `*.zip` and `data/private/`. Tests use **synthetic fixtures only**.
2. **Local-first:** in the product, the raw export never leaves the user's device by default. (A local prototype running on the founder's own machine is fine.)
3. Only **public video IDs** cross the network for enrichment. The cache has no user linkage.
4. **Sensitive lenses are opt-in per category**, computed on the device only, never stored or shared, and off for users under 18. These cover ethnicity or cultural background, religion, sexual orientation, politics and health, including health-adjacent niches like eating disorders or chronic illness.
   - Legal basis: EU GDPR Article 9 explicitly covers *inferred* sensitive data, and Washington's My Health My Data Act lets individuals sue over inferred health data.
5. **No face or voice analysis of video frames** (Illinois's biometric privacy law, BIPA; EU AI Act Article 5(1)(g)).
6. **No scraping through the user's logged-in session or cookies**, and no scraping with developer credentials.
7. **LLM calls get niche-level aggregates only**: exemplar captions plus computed stats. Never send the timestamped history or a user ID.
8. **Every number in a "why you're here" line is computed in code** and passed into the prompt. The LLM never invents statistics.
9. Present traits as **"what the algorithm *could* associate you with"**, with evidence, confidence bands and a "this is wrong" button.
10. Ship a **deletion flow** in the first release. Get legal counsel before any public launch that includes sensitive lenses. The research is not legal advice.

---

## 5. Recommended architecture

**Check the existing repo first.** If it already has a stack, adapt these defaults to it.

### Product architecture (target)

```
Browser (Web Worker)
  ZIP/JSON/TXT → tolerant parser → events(video_id, type, ts) + session/dwell model
        │                                   ▲
        │ public video IDs only             │ caption, creator, sound, thumbnail
        ▼                                   │
  Enrichment proxy ── global cache keyed by video_id (no user linkage)
        └─ oEmbed first → vendor fallback for gaps → mark unavailable
  Embeddings (WebGPU small model, or cloud text-embedding API)
        → kNN graph + creator/sound/rare-hashtag edges → Leiden at 3 resolutions → soft memberships
  Niche aggregates (exemplars + stats) ──opt-in──► LLM naming + deep-profile pass
  Local store (DuckDB-WASM / IndexedDB) → niche cards, galaxy map, sunburst, eras streamgraph, shown-vs-chosen quadrant
```

### Pipeline defaults (details: `notes/06-ml-pipeline-design.md`)

- **Represent each video as text.** Build one fused document per video:
  - caption, minus generic tags
  - hashtags, minus a stoplist (#fyp, #foryou, #viral and similar)
  - creator
  - sound title
  - optionally, the first 60 or so words of a transcript
- **Optional facet upgrade (Clio-style):** have an LLM write a one-line facet per video, then embed the facet instead. Example: "comedic skit about corporate meeting culture from a Gen-Z office-worker POV". About $1 per 20,000 videos on Haiku.
- **Embedding models:**
  - Cloud: about $0.01–0.06 per 10,000 videos with a small text model.
  - Local and browser: Qwen3-Embedding 0.6B, or Microsoft Harrier-OSS v1 270M/0.6B. Verify the current MTEB leaders.
  - Thumbnails (SigLIP 2) only for aesthetic or captionless niches.
  - Transcripts only for speech-heavy videos with thin captions.
  - Full video embeddings are too expensive per user.
- **Graph:** cosine kNN with k of about 15–30. Add edges for same creator, same non-generic sound and shared rare hashtags (weighted by rarity).
- **Clustering:** Leiden at 3 resolutions:
  - about 50–200 micro-niches
  - about 15–40 niches
  - about 5–10 "worlds"

  Give each video soft membership in up to 2–3 niches. Keep only clusters that are stable across random seeds.
- **Small-data guard:** a group needs at least one like or favorite, or several distinct creators, before it counts as a niche. One creator's binge isn't an identity.
- **Engagement weights** (untuned starting values): view 1, like 4, favorite 6, share 8, matching search 5. Use a 60–90 day half-life for "current you" and no decay for "all-time you".
- **Shown vs. chosen quadrant:** high view share with a low like rate means TikTok pushes it (or it's a guilty pleasure). A high like or favorite rate means core identity. Search-matched niches mean active curiosity.
- **Labeling:** a contrastive, evidence-grounded JSON prompt per niche (template in `notes/06`, section Q5 "Inferences"):
  - About 25 exemplars: 10 nearest the centroid, 10 picked for diversity, 5 most engaged.
  - Top terms, creators and sounds.
  - The 3–5 sibling niches, so the model names what makes this one distinct.
  - Computed stats.

  Return name, alternative names, one-liner, description, inclusion criteria, exemplars, related niches, why_youre_here, parent world, sensitivity flags and confidence. A second pass dedupes the full list and builds the hierarchy (TnT-LLM pattern).
- **Deep taste profile** (music, games, sports, food, humor, aesthetic, life stage, locale): a second LLM pass over the niche cards plus top creators, sounds and searches. Every claim must cite evidence niches.
- **LLMs:** Claude API.
  - `claude-haiku-5-5` for facets and first-pass names.
  - `claude-sonnet-5-5` or `claude-opus-5-5` for the user-facing refinement and the deep profile.
  - The Batch API halves cost.
  - Research-time list prices per million tokens in / out: Haiku 5.5 $0.10 / $0.50; Sonnet 5.5 $2 / $10; Opus 5.5 $4 / $20. Re-check current model IDs and prices in the Anthropic docs before coding.
- **Cost per 20,000-video user:** about $0.10–0.30 for a text-only pass, or about $0.25–3 with facets and frontier refinement. Paid-vendor enrichment of a full history adds $10–40, which is why the global cache and sampling matter.

### Suggested build approach

1. **Prototype first (Phase 0): Python** (uv, pandas or polars, sentence-transformers, python-igraph + leidenalg, anthropic SDK, SQLite cache). It runs on the founder's own export and outputs a static HTML report. This de-risks the core question fastest: *does it actually find my niches?*
2. **Then the product (Phase 1): TypeScript web app**, for example Vite + React or Next.js.
   - Port the parser to TS and run it in a Web Worker.
   - Run embeddings with Transformers.js on WebGPU.
   - Put the oEmbed proxy and video-ID cache in a small serverless function (Cloudflare Worker + KV/D1, or Vercel). A proxy is likely needed anyway, because oEmbed's CORS support is unknown.
   - For in-browser clustering, check which JS community-detection libraries exist (graphology has Louvain), or run the Python clustering through Pyodide. **Verify; this wasn't researched.**
   - Keep the parser's normalized output schema identical across Python and TS, and share the fixtures.

### Proposed data model

```
events(event_id, type, video_id?, ts_utc, raw_link?, query?, extra_json, source_layout)
   type ∈ watch | like | favorite | share | search | comment | follow | off_tiktok | login
videos(video_id PK, created_at_from_id, status[ok|unavailable|pending], caption, hashtags[],
       author_handle, author_name, sound_title?, duration_s?, thumbnail_url?, enriched_via, enriched_at)
sessions(session_id, start_ts, end_ts, n_videos, late_night bool)
watch_derived(event_id, session_id, inferred_dwell_s, is_skip, inferred_completion?)
niches(niche_id, level[micro|niche|world], parent_id, name, one_liner, description, confidence,
       sensitivity_flags[], label_model, label_version)
niche_membership(video_id, niche_id, weight)
niche_stats(niche_id, period, view_share, like_rate, fav_rate, share_rate, search_hits, trend)
```

---

## 6. Roadmap and first tasks

### Step 0: for the founder, today

**Request your own TikTok export now** (JSON, "All data"). It's the critical path: it can take days, and it expires about 4 days after it's ready. Put it in `data/private/` when it arrives. If friends are willing, collecting 5–20 exports from different people, regions and app languages would help validate the parser.

### Phase 0: validation spike (planning estimate: 2–3 weeks)

Do these roughly in order. T1–T2 can start before the real export arrives.

| # | Task | Done when |
|---|---|---|
| T1 | **Scaffold**: repo layout, `.gitignore` for private data, lint and test setup, a `docs/findings/` folder for results | Tests run in CI or locally; no way to accidentally commit `data/private/` |
| T2 | **Synthetic fixtures + tolerant parser** → normalized `events`. Write fixtures for layouts A–D, null lists, lowercase keys, Dutch keys and a TXT export, using the key trees in `notes/03` section 2. Detect the layout variant and log unknown keys. | All fixtures parse to the same normalized shape; unknown keys reported |
| T3 | **Zero-network stats** on the real export: date range covered, counts by type, sessions, inferred dwell and skips, late-night use, videos per session, progress past the 260-video habit mark, daily rhythm, off-TikTok sources, the ad-interest string | A readable stats report on the founder's export. The parser holds up on real data, and section 7 questions about the export are answered. |
| T4 | **oEmbed probe**: a small, polite sample (about 200 IDs, low concurrency, backoff). Record the fields returned, success rate by video age, latency, rate-limit behavior and the response for deleted or private videos. Find which URL forms work: the `tiktokv.com/share/video/<id>/` link as given, versus rewriting to `https://www.tiktok.com/@<handle>/video/<id>` or a handle-less form (unknown). Check whether it can be called from a browser (CORS). | `docs/findings/oembed-probe.md` with numbers. Decision: is oEmbed enough for the MVP? |
| T5 | **Enrichment with cache**: a SQLite cache keyed by video ID, the priority order from section 3.2, status states and a coverage meter. Fallback hooks for a paid vendor stay **disabled by default**. | 70%+ coverage of the most recent 90 days, or a clear explanation of why not |
| T6 | **Representation and clustering**: fused text docs → embeddings → kNN graph + creator/sound edges → Leiden at 3 resolutions → soft membership. Include the seed-stability and small-data guards. | A stable niche tree on the founder's export |
| T7 | **LLM labeling**: the per-niche JSON prompt, a second refinement and hierarchy pass, stats computed in code, and a deep taste-profile pass with evidence citations | Every niche has a name, description, related niches and why_youre_here, with no invented numbers |
| T8 | **Static HTML report**: niche cards (name, description, 3 exemplar thumbnails or links, top creators and sounds, stats, related niches, confidence), a world → niche → micro sunburst, a weekly eras streamgraph and the shown-vs-chosen quadrant | The founder opens it and recognizes themselves, or says exactly what's wrong |
| T9 | **Evaluation harness**: item-intrusion tests (5 videos from a niche plus 1 from a sibling; target ≥80% detection, judged by an LLM and spot-checked by a human), label-matching tests, and the founder's own thumbs up/down and rename per niche | Baseline scores recorded in `docs/findings/eval-baseline.md` |

**Phase 0 exit criteria** (from the report):
- The parser handles every variant seen.
- Roughly 70%+ enrichment coverage on the latest 90 days.
- LLM names beat hand labels in a blind comparison on about 5 hand-labeled histories.
- Variable cost under $50 in total.

### Phase 1: MVP web app (planning estimate: 6–10 weeks)

- Parsing in the browser, plus an oEmbed proxy with an ID cache.
- Enrich recent, liked and favorited videos first.
- Text embeddings, Leiden clustering, Haiku names with Sonnet refinement.
- Niche cards, eras view and shown-vs-chosen quadrant.
- Tier-1 tastes; shareable cards in a Spotify Daylist / Instagram "Your Algorithm" style.
- A neutral age gate, a deletion flow, and **no sensitive lenses**.
- Upload UX that coaches users through requesting JSON with "All data", and accepts ZIP, JSON and TXT.
- Exit criteria: item intrusion ≥80%, high thumbs-up and low rename rates, a working deletion flow.

### Phase 2: depth and compliance (planning estimate: 2–3 months)

- Paid-vendor fallback for gaps, selective transcripts, SigLIP thumbnails.
- The deep taste profile and the "what TikTok can't show you" explainer.
- An opt-in, on-device "what the algorithm might infer" panel.
- An accuracy survey (age band, country, self-described communities), reported as AUC with calibration per attribute and error rates broken out by group.
- A data protection impact assessment (DPIA) and legal counsel review.
- An EEA/UK Data Portability "connect" flow (3–4 week TikTok review).

### Phase 3: network effects (ongoing)

- An opt-in **global atlas** of TikTok communities (SimClusters-style): labeled once and versioned, shipped to clients as centroids, with each user placed on it locally.
- Privacy rules for the atlas: label a community only once it has 50–100+ contributors, add noise to published stats, cap each user's contribution, and keep sensitive-proxy communities out of social features.
- "People with your exact niche mix", by mutual opt-in only.
- Suggestions mapped to TikTok's own Manage Topics sliders and keyword filters.
- Later: Instagram and YouTube exports, so the app works across platforms. Instagram's "Your Algorithm" (Dec 2025) shows the platforms may ship coarse versions themselves; cross-platform depth and independence are the defensible position.

### Biggest risks (details: the report's final sections)

1. **Enrichment dependency.** oEmbed's limits are undocumented, every richer route breaches TikTok's terms, and losing developer access would also cost the EEA/UK Data Portability route. The MVP has to work on captions and creators alone.
2. **Accuracy and trust.** The export records what was shown, not what was intended; it has no dwell data; half of it may be exploration; and niches churn daily. A confidently wrong sensitive label is the screenshot that sinks the product.
3. **Legal exposure from sensitive inference.** This outweighs any risk of TikTok suing.
4. **Funnel friction.** Exports take days to arrive, expire, and are easy to request in the wrong format.
5. **Schema drift.** Four layouts in about four years, plus localized keys.

---

## 7. Open questions (verify first, mostly in T3 and T4)

- [ ] oEmbed: exact fields, CORS, rate limits, deleted and private behavior, and which URL forms work for IDs from the export.
- [ ] Does a **fresh 2026 export include watch duration?** One CHI 2026 paper (Masood et al.) mentions "watch duration". Every real file inspected had only Date and Link. Default assumption: no duration.
- [ ] How far back the watch history actually goes in a fresh export.
- [ ] Do repeat views create duplicate watch entries? If so, rewatches are partly detectable.
- [ ] The real format of `AdInterestCategories` when it isn't empty.
- [ ] Does `id >> 32` give the creation time? Check against videos with known post dates.
- [ ] Layout D's exact keys, and any US vs. EU structural differences.
- [ ] Text-only vs. text + thumbnail embeddings for separating niches. No benchmark exists, so measure with the intrusion tests.
- [ ] Current Claude model IDs and prices, and current embedding-model leaders.
- [ ] Before any public launch: legal applicability thresholds (CCPA, Washington MHMDA, Maryland MODPA).

---

## 8. Product ideas backlog

These come from the prior-art gap analysis (`notes/04`, section 6) plus the report:

- **Eras timeline**: niches rising and fading week by week (the "your TikTok era" hook).
- **Shown vs. chosen**: what TikTok pushes on you vs. what you lean into.
- **"Is this you?"** ratings on every niche. No study has measured how accurate people find interest clusters built from their own export, so this data would be new research in its own right.
- **Daylist-style share cards** with hyper-specific niche names. Spotify's Daylist micro-genre names drove a 20,000% jump in searches.
- **"Who reports on you"**, built from off-TikTok activity.
- **Habit and retention dashboard**: sessions, late-night use, the 260-video mark, 20–30 minute "bubble formation" windows.
- **"What TikTok knows that you can't see"** explainer, built from the three-tier table.
- **Hide, rename and dispute controls**, especially for identity-adjacent niches.
- **Global atlas** and "people like you" (Phase 3).
- **Topic-control coach**: "to see less of X, set these Manage Topics sliders and keyword filters".

---

## 9. Doc map

| File | What it covers | Read it when |
|---|---|---|
| `docs/research/report.md` | The synthesized report: what TikTok knows, the export, prior art, enrichment, ML pipeline, latent traits, law, architecture, plan, risks | Once, end to end, before building |
| `docs/research/notes/01-recommender-internals.md` | ByteDance papers (Monolith, Trinity, long-sequence rankers), the Algo 101 leak, official explanations, implicit demographic inference, learning speed, the 2026 US joint venture | Writing the explainer, or thinking about how TikTok groups content |
| `docs/research/notes/02-retention-tracking-signals.md` | Every signal TikTok collects (engagement, device, biometric, in-app browser, Pixel), internal retention documents, regulators' findings, and which signals appear in the export | Building the "what TikTok can't show you" page or the retention dashboard |
| `docs/research/notes/03-data-export-and-apis.md` | **Export key trees by version** (section 2), watch history limits, ad interests, GDPR requests, Data Portability, Display and Research APIs | **Writing the parser** (T2) and the upload UX |
| `docs/research/notes/04-prior-art.md` | Data-donation studies, the Washington Post map, consumer tools, analogous products, gap analysis | Positioning, feature ideas, borrowing methods |
| `docs/research/notes/05-metadata-acquisition-and-legal.md` | oEmbed, the APIs, scrapers and vendors with prices, unavailable rates, terms of service and case law, GDPR, US state law, BIPA, COPPA, LLM data retention | **Enrichment** (T4, T5) and anything touching sensitive data |
| `docs/research/notes/06-ml-pipeline-design.md` | Embeddings, clustering, engagement weighting, global atlas privacy, **the labeling prompt template** (Q5), latent-attribute accuracy, architecture and costs | **Building T6–T9** |

Every note has the same structure: per question, a Takeaway, Cited Findings with URLs, Inferences and **Gaps**.

---

## 10. Conventions for whoever continues

- Write results of experiments and probes to `docs/findings/<topic>.md`, with dates and numbers.
- When a milestone finishes, update section 2 ("What's done and what isn't") and the checkboxes in section 7 of this file.
- When a verified fact contradicts the research, correct this file and note the contradiction in `docs/findings/`. The research notes stay as historical evidence; don't edit them.
