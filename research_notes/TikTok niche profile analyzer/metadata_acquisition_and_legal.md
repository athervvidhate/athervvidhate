# Metadata Acquisition for TikTok Export URLs, and the Legal / ToS / Privacy Constraints on Building the App

Research date: 2026-11-28. This is research, not legal advice. Every price, quota and legal status below can change; dates are given wherever the source gave one.

Note on how this was researched: developers.tiktok.com, tiktok.com and arxiv.org could not be fetched directly in this session (the network blocked them, and the Firecrawl scraper does not support TikTok domains). TikTok's own documentation is therefore cited through search-engine excerpts of the official pages and through secondary sources. Firecrawl credits also ran out partway through, so later findings come from a general web search tool that returned summaries rather than full pages. Confidence is lower wherever a finding rests on a summary.

---

## 1. Official TikTok methods: oEmbed, Research API, Display API / Login Kit, Data Portability API

### Takeaway
Only oEmbed is open to a consumer app with no review. It gives a caption ("title"), the creator and a thumbnail for public videos, and nothing more: no hashtags list, sound, duration, view counts or transcript. The Research API has the richest fields (description, hashtags, music_id, voice_to_text, view counts, duration), but it is limited to non-profit academic researchers in approved regions. Its terms (refresh or delete data every 15 days, no redistribution) rule it out for a consumer product. The Display API covers only videos the logged-in user posted. The Data Portability API returns the user's own watch history, but only for users in the EEA and UK, after an app review.

### Cited Findings

**oEmbed (`https://www.tiktok.com/oembed?url=...`)**
- TikTok's documented example request is `https://www.tiktok.com/oembed?url=https://www.tiktok.com/@scout2015/video/6718335390845095173`. The response example includes `version`, `type: "video"`, `width`, `height`, `html` (an iframe pointing at `https://www.tiktok.com/player/v1/<id>?embed_from=oembed&music_info=1&description=1...`), `provider_url`, `provider_name`, `embed_product_id` (the video ID) and `embed_type: "video"` — [TikTok for Developers: Embed Videos (search excerpt)](https://developers.tiktok.com/doc/embed-videos/)
- TikTok's oEmbed response follows the oembed.com specification. Under that specification, `title`, `author_name`, `author_url` and `thumbnail_url`/`thumbnail_width`/`thumbnail_height` are optional response fields — [oEmbed spec](https://oembed.com/); [search summary of TikTok embed docs](https://developers.tiktok.com/docs/en/embed-videos)
- The search did not find any official TikTok statement of oEmbed rate limits or of the error format for deleted or private videos. A search for this returned only general TikTok API v2 error docs: HTTP 429 with `rate_limit_exceeded` for throttling, and 400 for invalid fields — [TikTok API v2 rate limit](https://developers.tiktok.com/doc/tiktok-api-v2-rate-limit); [TikTok API v2 error handling](https://developers.tiktok.com/doc/tiktok-api-v2-error-handling)
- Whether the endpoint sends CORS headers (which a browser needs to call it directly) was not documented in anything found. By analogy, Spotify's oEmbed once lacked CORS headers and could not be called from client-side JavaScript, while YouTube, SoundCloud and Vimeo oEmbed endpoints are CORS-enabled — [Spotify Community thread](https://community.spotify.com/t5/Spotify-for-Developers/OEmbed-API-missing-CORS-headers/m-p/5225343); [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- TikTok also offers an embeddable iframe player (`/player/v1/<id>`) with options for controls and music/description display — [TikTok Embed Player docs (search excerpt)](https://developers.tiktok.com/doc/embed-player?enter_method=left_navigation)

**Research API**
- Daily limit (official FAQ): "the daily limit is set at 1000 requests per day, allowing you to obtain up to 100,000 records per day across our APIs" — [TikTok Research API FAQ (search excerpt)](https://developers.tiktok.com/docs/en/research-api-faq)
- Secondary sources add a separate followers/following quota of 20,000 requests a day (up to 2 million records), a quota reset at 12 AM UTC, and "no exceptions" — [Apidojo, 2026](https://apidojo.io/blog/tiktok-api/research-api/); [SocialFetch, 2026](https://www.socialfetch.dev/blog/tiktok-api-pricing); [Blotato, 2026](https://www.blotato.com/blog/tiktok-api-pricing)
- Up to 100 records per request (`max_count: 100`) — [Communalytic docs](https://communalytic.org/docs/tiktok-video-comments-data-collector/); [Medium guide (Taboada-Villamarín)](https://medium.com/@albatabo81/a-guide-to-collecting-data-from-the-tiktok-research-api-for-academics-using-python-19223328f55e)
- Video query fields named in the official spec excerpt: `id, video_description, create_time, region_code, share_count, view_count, like_count, comment_count, music_id, hashtag_names, username, effect_ids, playlist_id, voice_to_text, is_stem_verified, favourites_count, video_duration, hashtag_info_list...` — [TikTok Research API: Query Videos (search excerpt)](https://developers.tiktok.com/doc/research-api-specs-query-videos/). The traktok R package shows `voice_to_text` (a speech transcript) and `hashtag_names` returned in practice — [traktok Research API vignette](https://jbgruber.github.io/traktok/articles/research-api.html)
- The endpoint is `POST https://open.tiktokapis.com/v2/research/video/query/` — [Medium guide](https://medium.com/@albatabo81/a-guide-to-collecting-data-from-the-tiktok-research-api-for-academics-using-python-19223328f55e)
- Eligibility: non-profit academic institutions in the US (expanded February 2023) and Europe (August 2023) — [TechCrunch, 2023-02-21](https://techcrunch.com/2023/02/21/tiktok-expands-its-research-api-to-nonprofit-academic-institutions-in-the-u-s); [TikTok changelog](https://developers.tiktok.com/docs/en/changelog). TikTok's About page describes the API as being for researchers "on a non-for-profit basis" — [About Research API](https://developers.tiktok.com/doc/about-research-api/)
- Sources conflict on which regions are eligible. A 2026 vendor blog lists the US, Europe, Canada and Brazil — [Blotato](https://www.blotato.com/blog/tiktok-api-pricing). An academic audit says Brazil is excluded by geographic eligibility rules — [NetLab UFRJ](https://netlab-eco-ufrj.github.io/data_not_found/chapters/appendices/tiktok.html)
- A developer account is not enough. Access requires meeting eligibility rules and approval for a specific research project — [TikTok Research FAQ](https://developers.tiktok.com/doc/research-api-faq)
- Research Tools ToS: "You may not distribute TikTok User Content unless you obtain all necessary rights, consents, and licenses" — [TikTok Research Tools Terms of Service](https://www.tiktok.com/legal/page/global/terms-of-service-research-api/en)
- Researchers must "regularly refresh TikTok Research API Data at least every fifteen (15) days, and delete data that is not [available]" — [Technomoral](https://technomoral.substack.com/p/researcher-beware-four-red-flags); [Tech Policy Press](https://www.techpolicy.press/tiktoks-api-guidelines-are-a-minefield-for-researchers/). A 2026 DSA audit paper cites a 30-day refresh instead, so the term may have changed — [arXiv 2601.12390](https://arxiv.org/html/2601.12390v1)
- Reliability: the Research API gives no informative error codes when metadata is missing, and batches that contain non-public IDs can "corrupt" the whole request — [arXiv 2506.09746 / AI Forensics summary](https://aiforensics.org/work/tk-api)
- Developer Terms were updated on 2025-12-26 to add Commercial Content Library access and to clarify research purposes. Open Terms Archive judged that the update does not broaden developer permissions — [Open Terms Archive memo](https://opentermsarchive.org/en/memos/tiktok-updates-its-developer-terms-to-introduce-commercial-content-library-access-clarify-research-purposes-and-reorganize-core-definitions/)

**Display API / Login Kit**
- The Display API returns the authorized user's recent videos, or videos the user picked by ID, through `POST https://open.tiktokapis.com/v2/video/query/` with fields such as `id, title, video_description, duration, cover_image_url, share_url, embed_link` — [TikTok Display API Get Started (search excerpt)](https://developers.tiktok.com/doc/display-api-get-started/)
- Rate limit is about 600 requests per minute per endpoint. Production access requires an audit — [Blotato, 2026 (secondary)](https://www.blotato.com/blog/tiktok-api-pricing)

**Data Portability API**
- Available to qualified applicants globally, but it "currently only covers data for TikTok users in the EEA and UK" — [TikTok Data Portability API product page](https://developers.tiktok.com/products/data-portability-api/). The 2024 launch post mentioned only the EEA — [TikTok developer blog, 2024](https://developers.tiktok.com/blog/2024-introducing-tiktok-data-portability-api)
- Scopes come in `.single` and `.ongoing` variants, for example `portability.activity.single` and `portability.activity.ongoing`. A July 2026 summary counts 8 scopes across 4 data categories — [TikTok API scopes](https://developers.tiktok.com/docs/en/tiktok-api-scopes); [Phyllo, July 2026](https://www.getphyllo.com/post/tiktok-api-scopes)
- Watch History falls under the activity category. Its fields are described as date, video landing page link and post title (the field details need checking against the live page) — [Data Portability Data Types](https://developers.tiktok.com/docs/en/data-portability-data-types)
- Two separate approvals are required: the Data Portability application (with its scopes) and Login Kit. The application guidelines were last updated 2026-08-20 and ask whether the service supports deleting TikTok-sourced data on request — [Get started](https://developers.tiktok.com/docs/en/data-portability-api-get-started); [Application guidelines](https://developers.tiktok.com/docs/en/data-portability-api-application-guidelines)
- Every official TikTok API is free in dollar terms. The cost is the eligibility and review gates — [Blotato, 2026](https://www.blotato.com/blog/tiktok-api-pricing); [xpoz, 2026](https://www.xpoz.ai/blog/guides/tiktok-api-pricing-2026/)

### Inferences
- oEmbed is the only official, review-free way to enrich arbitrary third-party video URLs from a consumer app. Developers commonly report it returning `title` (the caption, which carries the hashtags as text), `author_name`, `author_unique_id`, `author_url` and `thumbnail_url`. This session only saw the truncated official example (see Gaps), so verify these with a live call. The app can parse hashtags out of the caption, but it will not get the sound, duration, counts or transcript from oEmbed.
- The Research API is ruled out for this product on three counts: it requires a non-profit academic, it requires a project-specific approval, and its terms bar redistribution. Even an academic could not lawfully run it behind a public consumer app.
- The Data Portability API with Login Kit is the most "blessed" way to get the history itself for EEA/UK users. It does not supply rich per-video metadata (fields beyond link, date and possibly title are unconfirmed), so it does not solve enrichment.
- The Display API is irrelevant for enriching watch history, because it only returns the user's own uploads.

### Gaps
- The full official oEmbed field list (`title`, `author_name`, `author_unique_id`, `thumbnail_url` and so on) could not be verified, because the docs page could not be fetched and the excerpt was truncated. Verify with a live `curl` of the endpoint.
- No official oEmbed rate limit or error behavior for deleted/private videos was found. Test empirically.
- Whether oEmbed returns `Access-Control-Allow-Origin` (needed for calls from the user's browser) is unknown. Test with `curl -I`.
- Current (late 2026) Research API eligible regions are not confirmed. Sources conflict on UK, Canada and Brazil.
- Whether the Research API refresh window is now 15 or 30 days is unresolved.
- Exact Data Portability Watch History fields, and whether deleted videos are flagged, are unverified.

---

## 2. Unofficial and third-party methods (yt-dlp, TikTokApi, embedded page JSON, paid APIs) and client-side approaches

### Takeaway
Full metadata (caption, hashtags, author, music, duration, stats, cover, playable video URL) is available today only by reading TikTok's web page or app API without permission. You can do that yourself (yt-dlp, TikTokApi, parsing `__UNIVERSAL_DATA_FOR_REHYDRATION__`) or buy it from paid scrapers at about $1–$4 per 1,000 lookups (late 2026). Self-hosted scraping breaks often (JS challenges, IP/geo blocks, bot detection) and needs residential proxies at scale. Every one of these routes breaches TikTok's ToS ban on automated extraction; section 4 covers the legal exposure. Fetching from the user's own browser lowers IP-blocking problems but does not remove the ToS issue.

### Cited Findings

**yt-dlp (TikTok extractor)**
- The extractor first tries the app API (`_extract_aweme_app`) and falls back to the webpage. Status codes: `10216` private post, `10222` private account (login required), `10204` "Your IP address is blocked from accessing this post", and any other code gives "Video not available" — [yt-dlp tiktok.py](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/tiktok.py)
- A maintainer explains that TikTok "doesn't send a 404 response. It sends a 200 status and a webpage that contains no video data" with an internal error code, typically meaning region blocking. Invalid URLs can also produce the "IP blocked" message (issue from yt-dlp 2026.03.17) — [yt-dlp issue #16605](https://github.com/yt-dlp/yt-dlp/issues/16605)
- Recurring breakage: "Unable to extract webpage video data" (#12959, spring 2025; #14508, yt-dlp 2025.09.26). A JS-challenge issue needed a patch: PR #15672 added a "Solving JS challenge using native Python implementation" step in early 2026. "Unexpected response from webpage request" was reported around July 2026 (#17403) — [#12959](https://github.com/yt-dlp/yt-dlp/issues/12959); [#14508](https://github.com/yt-dlp/yt-dlp/issues/14508); [#15418](https://github.com/yt-dlp/yt-dlp/issues/15418); [#17403](https://github.com/yt-dlp/yt-dlp/issues/17403)
- yt-dlp recommends `curl_cffi` browser impersonation, because some sites use TLS fingerprinting — [yt-dlp README](https://github.com/yt-dlp/yt-dlp)

**TikTokApi (davidteather)**
- It uses Playwright browser sessions and needs an `ms_token` from tiktok.com cookies. `EmptyResponseException` "means TikTok is blocking the request and detects you're a bot". The author recommends proxies and has had success with residential proxies — [TikTok-Api README](https://github.com/davidteather/tiktok-api); [tiktok.py source](https://github.com/davidteather/TikTok-Api/blob/master/TikTokApi/tiktok.py)
- Docs are at v7.3.5. `video.info()` "is HTML request, so avoid using this too much". The project page was updated 2026-11-20 — [TikTokApi docs](https://davidteather.github.io/TikTok-Api/TikTokApi.html); [video example](https://github.com/davidteather/tiktok-api/blob/c5600f9ca8a411e93638e984407d41cca4209cb4/examples/video_example.py); [dteather.com](https://dteather.com/projects/tiktok-api/)

**Embedded page JSON**
- Video pages embed JSON in a `<script id="__UNIVERSAL_DATA_FOR_REHYDRATION__">` tag. Video data sits at `webapp.video-detail > itemInfo > itemStruct`, and the older `SIGI_STATE` format is a fallback. The structure "isn't stable" — [DEV Community post](https://dev.to/yifanyifan897645/how-i-built-a-tiktok-analytics-tool-without-their-api-4f28); [yt-dlp commit](https://gitea.smoothnet.org/nhyatt/yt-dlp/commit/d9b4154cbcb979d7e30af3a73b1bee422aae5aa3)
- Playback URLs in that data expire quickly, and some counts come back as strings — [Smithery skill notes](https://smithery.ai/skills/service/tiktok-video-detail)
- Paid "post detail" scrapers return the raw `itemStruct` — [Apify xtracto actor](https://apify.com/xtracto/tiktok-post-detail-scraper)

**Third-party paid APIs: pricing as of July–November 2026 (from vendor and competitor blogs; check each vendor's own page before relying on it)**
- **ScrapeCreators**: 100 free credits. $47 for 25,000 credits (about $1.88 per 1,000) and $497 for 500,000 (about $0.99 per 1,000). Credits never expire, most endpoints cost 1 credit, and the service has no rate limits. It has 21 TikTok endpoints, including a transcript endpoint, and cache hits are free — [SocialCrawl, verified July 2026](https://www.socialcrawl.dev/blog/best-tiktok-data-apis-2026); [InsightSocial, checked 2026-11-07](https://www.insightsocial.app/blog/best-tiktok-data-apis-2026); [ScrapeCreators, 2026-08-31](https://scrapecreators.com/blog/best-social-media-scraping-apis). Its `/v2/tiktok/video?url=` endpoint returns `aweme_detail`, including `download_no_watermark_addr` — [ScrapeCreators blog](https://scrapecreators.com/blog/tiktok-video-downloader-apis)
- **EnsembleData**: 50 free units a day. Wood plan $100/month for 1,500 units a day, up to Platinum at $1,400/month for 50,000 units a day. Post info costs 2 units — [xpoz, 2026](https://www.xpoz.ai/blog/guides/tiktok-api-pricing-2026/); [Blotato](https://www.blotato.com/blog/tiktok-api-pricing)
- **TikAPI**: Starter $29/month (300 requests a day), Pro $79/month (2,000 a day), Business $189/month (10,000 a day), after a 5-day trial — [SocialCrawl, July 2026](https://www.socialcrawl.dev/blog/best-tiktok-data-apis-2026)
- **Apify (clockworks TikTok Scraper)**: $3.70 per 1,000 results on the free plan, $3.00 on Starter ($19/month), $1.70 on Business ($999/month), plus $0.001 per run — [InsightSocial, Nov 2026](https://www.insightsocial.app/blog/best-tiktok-data-apis-2026)
- **Bright Data**: $1.50 per 1,000 records pay-as-you-go, 5,000 free records a month — [SocialCrawl](https://www.socialcrawl.dev/blog/best-tiktok-data-apis-2026)
- **TikHub**: about $0.001 per request, falling to $0.0005 above 30,000 requests — [xpoz](https://www.xpoz.ai/blog/guides/tiktok-api-pricing-2026/)
- All of these vendors are unofficial. Blotato describes TikAPI as carrying "scraping ToS risk" with no SLA — [Blotato](https://www.blotato.com/blog/tiktok-api-pricing)

### Inferences

**Comparison (synthesized from the findings above; "ToS risk" is the risk of breaching TikTok's terms, not a legal conclusion):**

| Method | Fields obtainable | Reliability | Limits | Cost (late 2026) | ToS / legal risk | Scales to many users? |
|---|---|---|---|---|---|---|
| oEmbed (server-side) | caption/title, author, thumbnail, embed HTML (per common reports; verify) | Good for public videos; unknown error behavior | Undocumented; IP throttling likely | Free | Low. It is a published public endpoint, but bulk caching may still conflict with terms | Yes, with caching and backoff |
| oEmbed or embed iframe in the user's browser | Same | Depends on CORS (unknown) | Spread across users' IPs | Free | Lowest | Yes |
| Research API | Richest: description, hashtags, music_id, voice_to_text, counts, duration, region | Fails for about 1 in 8 donated URLs; batch corruption | 1,000 requests and 100k records a day | Free | Not available to consumer apps; contract breach if misused | No |
| Display API | Only the user's own posts | Good | ~600/min | Free | Low | N/A for watch history |
| Data Portability API | The history itself (link, date, maybe title); EEA/UK only | Good | Review-gated | Free | Low | EEA/UK only |
| yt-dlp / TikTokApi / page JSON (self-hosted) | Everything, including music, duration, stats, video file, frames | Brittle; breaks every few months; IP/geo blocks | Bot detection; needs residential proxies | Proxy costs | High (express ToS breach) | Hard |
| Paid scraper APIs | Everything; some offer transcripts | Vendor-managed | Plan caps | ~$0.5–$3.7 per 1k | High (vendor scrapes; you are the downstream user) | Yes |
| Browser extension in the user's logged-in session | Everything the user can see | Moderate | The user's own rate | Free | Still automated extraction under the ToS, and it ties the user's account to it (account risk); see section 4 | Yes, distributed |

- Cost estimate for a heavy user with a 10,000-video history: about $10–$19 at ScrapeCreators or Apify Business rates, and about $5–$10 at TikHub rates. This makes per-user server-side enrichment of full histories costly for a free consumer app. Enriching a sample (for example the most recent 500 videos, or a stratified sample) cuts cost by 10–20x.
- Enriching only a sample, plus clustering on caption text from oEmbed, is likely enough for "niche profile" inference. Only use transcripts, frames and audio where they are needed.
- A client-side approach (the user's browser calls oEmbed, or renders the official embed player) spreads requests across residential IPs and stays inside TikTok's published embed surface. A browser extension that reads page JSON from the user's own session is still "automated extraction" under the ToS, so it moves risk onto the user's account rather than removing it.

### Gaps
- No independent benchmark of success rates or latency for each paid vendor was found.
- No documented rate limit for oEmbed was found, and none for unauthenticated web-page fetches.
- Whether any paid vendor offers a transcript field equivalent to `voice_to_text` was not verified beyond ScrapeCreators listing a "transcript" endpoint.

---

## 3. What fraction of videos in a typical watch history are deleted or unavailable?

### Takeaway
No source gives a clean "deleted share of a watch history" figure. The best available proxy: across about 260,000 URLs from data donations, about 27% failed on the first Research API pass. After retries, about 7% (18,961 videos, roughly 1 in 8 of those analyzed) stayed unretrievable even though they were public. The share that is truly deleted or private sits on top of that and grows with the age of the history. Plan for roughly 10–30% of URLs failing enrichment.

### Cited Findings
- AI Forensics and co-authors (Entrena-Serrano, Degeling, Romano, Çetin; arXiv 2506.09746, 2025-06-11) started from about 260,000 donated TikTok URLs. They could not retrieve metadata for 70,239 at first. Batches of 100 IDs that included non-public (deleted or private) videos "corrupted" the request. After individual queries, 18,961 still failed. That is roughly "one in eight videos from data donations" that were public but could not be retrieved, including official TikTok videos, ads, videos from China and specific accounts — [arXiv 2506.09746](https://arxiv.org/abs/2506.09746); [AI Forensics](https://aiforensics.org/work/tk-api); [AI Forensics: Broken by Design](https://www.aiforensics.org/work/tiktok-research-api)
- A 2023 data-donation study collected 347 users' GDPR exports: 4.9M unique videos viewed 9.2M times. Its metadata collection skipped videos that were deleted or not publicly available — [Zannettou et al., arXiv 2301.04945 (ar5iv)](https://ar5iv.labs.arxiv.org/html/2301.04945)
- Another study reports that the Research API returned at most 65% of 72k requested videos, partly because of private or deleted videos — a search summary; the source paper was not pinned down (see Gaps)
- TikTok's Data Portability docs say missing data yields empty or absent sections. They do not say whether deleted videos are flagged in Watch History — [Data Portability Data Types](https://developers.tiktok.com/docs/en/data-portability-data-types)

### Inferences
- Unavailable videos make up a meaningful share, and the share probably rises with history age as creators delete posts and accounts. The app should treat "unavailable" as a first-class state and never count it as a signal.
- Do not batch IDs in a way that lets one dead ID poison the batch, as happened with the Research API.

### Gaps
- No measured deleted/private rate for the URL lists in TikTok exports was found. The 65%-of-72k figure could not be tied to a specific paper. A pilot on real exports (for example, oEmbed success rate by video age) is the way to get a number.

---

## 4. TikTok ToS / Developer Terms on scraping and caching; US scraping case law; TikTok enforcement history

### Takeaway
TikTok's US Terms expressly forbid extracting "any data or content in any form, for any purpose, from the Platform using any automated system or software". The US entity has been the TikTok USDS Joint Venture since January 2026. US case law is mixed. The CFAA is a weak weapon against scraping of logged-out public data (hiQ, after *Van Buren*). Courts have held that logged-out scrapers may not be bound by the terms (Meta v. Bright Data, 2024). One court held that platforms' anti-scraping contract claims over user content can be preempted by copyright law (X Corp v. Bright Data, 2024). Even so, hiQ ultimately lost on breach of contract (it had logged-in, fake accounts) and paid a $500k consent judgment. Using a logged-in account or a TikTok developer account to scrape carries the most contract risk. This search found no lawsuit by TikTok/ByteDance against a scraper.

### Cited Findings

**TikTok terms**
- US Terms of Service: users may not "scrape, crawl, export or otherwise extract any data or content in any form, for any purpose, from the Platform using any automated system or software..." — [TikTok US Terms of Service (search excerpt)](https://www.tiktok.com/legal/page/us/terms-of-service/en)
- A third-party terms tracker summarizes the current clause as barring automated extraction, scraping or export without written approval from TikTok USDS Joint Venture — [ConductAtlas](https://conductatlas.com/platform/tiktok/tiktok-terms-of-service/prohibition-on-scraping-and-data-extraction/)
- The TikTok USDS Joint Venture was formed 2026-01-22. On 2026-01-23 TikTok revised its US terms and policies to name the new operator. The privacy policy adds precise location (depending on settings) and collection of AI-interaction data — [Open Terms Archive](https://opentermsarchive.org/en/memos/tiktok-rewrites-all-terms-following-usa-operations-transfer/); [The Hacker News, Jan 2026](https://thehackernews.com/2026/01/tiktok-forms-us-joint-venture-to.html); [TechCrunch, 2026-01-23](https://techcrunch.com/2026/01/23/tiktok-users-freak-out-over-apps-immigration-status-collection-heres-what-it-means/)
- Developer Terms (updated 2025-12-26) state that users who do not agree "are not permitted to access or use" the developer services — [Open Terms Archive](https://opentermsarchive.org/en/memos/tiktok-updates-its-developer-terms-to-introduce-commercial-content-library-access-clarify-research-purposes-and-reorganize-core-definitions/)

**US case law**
- *hiQ v. LinkedIn*: on 2022-11-04 the N.D. Cal. found that hiQ breached LinkedIn's User Agreement. LinkedIn won summary judgment on contract and unfair competition. hiQ had prevailed on the CFAA question for public data, and the Supreme Court had earlier vacated the Ninth Circuit's ruling in light of *Van Buren*. In the 2022-12-06 settlement, hiQ accepted a $500,000 judgment, stipulated to liability under California's CFAA counterpart for its fake accounts, and agreed to a permanent injunction plus deletion of scraped data and code — [ZwillGen](https://www.zwillgen.com/alternative-data/hiq-v-linkedin-wrapped-up-web-scraping-lessons-learned/); [Proskauer, 2022-12-08](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/); [Morgan Lewis](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraPing-suit-provides-guidance-to-data-scrapers-and-web-operators)
- *Meta v. Bright Data* (N.D. Cal., Judge Chen, January 2024): Meta's terms "only prohibit logged-in scraping, and not logged-off scraping", so Bright Data won summary judgment on breach of contract. Meta dropped the case in February 2024 — [TechCrunch, 2024-01-24](https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued); [Farella Braun + Martel](https://www.fbm.com/technology/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/); [TechCrunch, 2024-02-26](https://techcrunch.com/2024/02/26/meta-drops-lawsuit-against-web-scraping-firm-bright-data-that-sold-millions-of-instagram-records/)
- *X Corp v. Bright Data* (N.D. Cal., Judge Alsup, 2024-05-09): the Copyright Act preempted X's breach-of-contract and related state claims over scraping public content, since X does not own users' copyrights. Alsup noted that state claims protecting users' *privacy* would not be preempted. In a 2024-11-26 order the scraping and resale claims were again preempted, but a trespass-to-chattels claim was allowed — [Skadden](https://skadden.com/insights/publications/2024/05/district-court-adopts-broad-view); [CNBC](https://www.cnbc.com/2024/05/10/elon-musks-x-loses-lawsuit-against-bright-data-over-data-scraping.html); [Eric Goldman blog](https://blog.ericgoldman.org/archives/2024/05/x-corp-v-bright-data-is-the-decision-weve-been-waiting-for-guest-blog-post.htm); [Harvard TagTeam excerpt](https://tagteam.harvard.edu/hub_feeds/3624/feed_items/12701108/content)
- Commentary disagrees on how far these rulings reach: "it's not yet clear whether Chen's ruling is 'just a one-off opinion'" — [MediaPost](https://www.mediapost.com/publications/article/392920/judge-sides-against-meta-in-battle-over-scraping-p.html)

**TikTok enforcement**
- The search found no case of TikTok or ByteDance suing a scraper. ByteDance has instead been a *defendant* in scraping-related suits, including YouTube creators' DMCA anti-circumvention claims, where a motion to dismiss was reportedly denied — [MediaPost: ByteDance Must Face Suit Over Scraping](https://www.mediapost.com/publications/article/418510/bytedance-must-face-suit-over-scraping.html); [Wikipedia: Lawsuits involving TikTok](https://wikipedia.com/wiki/Lawsuits_involving_TikTok); [Fortune, 2023-05-13](https://fortune.com/2023/05/13/tiktok-bytedance-lawsuit-california-executive-china-access-data/)
- TikTok enforces technically: JS challenges, region and IP blocks, and bot detection (see the yt-dlp and TikTokApi findings in section 2) — [yt-dlp #15418](https://github.com/yt-dlp/yt-dlp/issues/15418); [TikTok-Api README](https://github.com/davidteather/tiktok-api)

### Inferences
- Lowest-risk ordering: (1) official oEmbed or embeds, and the user's own export or Data Portability; (2) logged-out fetching of public pages at low volume; (3) buying from vendors, which moves the scraping act to them but still feeds the app on ToS-violating data; (4) logged-in or developer-account scraping, with the most contract exposure. hiQ lost because of logged-in, fake accounts.
- The app will hold a TikTok developer account if it uses oEmbed, Login Kit or Data Portability. Scraping in parallel could put that relationship at risk, through app revocation, even if it causes no lawsuit.
- The X Corp ruling's carve-out for privacy-based claims fits this app: the most realistic exposure is privacy law (sections 5–6), not TikTok contract claims.
- Circumventing technical measures such as JS challenges may raise DMCA §1201-style anti-circumvention theories. The YouTube creators' suit against ByteDance used one. This is an inference; it was not researched in depth.

### Gaps
- The full current text of the TikTok US ToS, the Developer Terms and the embed terms on caching and storage could not be fetched. In particular, any rule limiting how long oEmbed or embed data may be cached is unverified.
- Whether X Corp v. Bright Data was appealed or later resolved was not determined.

---

## 5. EU/UK GDPR and the EU AI Act: inferring sensitive characteristics from viewing history

### Takeaway
Under EU law, a profile that infers (or merely makes it possible to deduce) sexual orientation, health, religion, political views or ethnicity from what someone watched is special-category processing under Art. 9. This follows from CJEU C-184/20 (2022) and C-252/21 (2023). Meta v Bundeskartellamt also holds that merely visiting content does not make it "manifestly public". The workable legal basis is the user's explicit consent, given separately for each sensitive inference. A DPIA is almost certainly required. The UK ICO tests whether the inference is drawn intentionally, which this app's sensitive-trait features would be. If video frames were analyzed to infer creators' race or similar traits from biometric data, the EU AI Act's Art. 5(1)(g) ban (in force since 2025-02-02) could apply.

### Cited Findings
- **C-184/20 *OT v Vyriausioji tarnybinės etikos komisija*** (Grand Chamber, 2022-08-01): data capable of revealing sexual orientation "by means of an intellectual operation involving comparison or deduction" is special category data. Commentators read the ruling as applying to any data that indirectly reveals any Art. 9 category — [Covington Inside Privacy](https://www.insideprivacy.com/eu-data-protection/special-category-data-by-inference-cjeu-significantly-expands-the-scope-of-article-9-gdpr/); [Bird & Bird](https://www.twobirds.com/en/insights/2022/global/what-is-in-a-name-cjeu)
- The controller's intent to obtain special category data does not affect whether the data qualifies — [Baker McKenzie](https://connectontech.bakermckenzie.com/?p=4552)
- **C-252/21 *Meta v Bundeskartellamt*** (2023-07-04): processing that "allows information falling within one of those categories to be revealed" is prohibited in principle, subject to the Art. 9(2) exceptions. A mere visit to a website or app does not mean the user "manifestly made public" the data. Making data public requires an explicit, informed choice made beforehand through settings — [FRA case summary](https://fra.europa.eu/en/node/44533); [DLA Piper](https://dlapiper.com/insights/publications/2023/07/cjeus-landmark-decision-in-meta-vs-bundeskartellamt); [IAPP](https://iapp.org/news/a/is-this-the-end-of-consent-less-tracking-by-online-platforms-in-the-eu)
- **ICO (UK)**: the guidance "no longer focuses on the certainty of an inference". What matters is "whether you are intentionally drawing that inference, or intentionally treating someone differently based on an inference". Inferred special-category details may count as special category data — [ICO: What is special category data?](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-is-special-category-data); [ICO special category data guide](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/special-category-data)
- **DPIA**: the ICO's automatic triggers include large-scale processing of special categories and large-scale profiling. The ICO considers a DPIA best practice even where it is not strictly required. Its Art. 35(4) list references the EDPB (WP248) criteria — [ICO: When do we need a DPIA?](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia); [ICO examples of high-risk processing](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/examples-of-processing-likely-to-result-in-high-risk); [ICO Art. 35(4) list on EDPB site](https://www.edpb.europa.eu/sites/default/files/decisions/uk_ico_article_354_list_for_edpb.pdf)
- **EU AI Act Art. 5(1)(g)**, in force since 2025-02-02, with Commission guidelines of 2025-02-04: it prohibits biometric categorisation systems that categorise *individuals* based on biometric data to deduce race, political opinions, sexual orientation and similar traits (example: inferring race from voice). Exclusions cover labelling or filtering lawfully acquired datasets and ancillary uses that are strictly necessary. The guidelines are non-binding and call for case-by-case assessment — [Orrick](https://www.orrick.com/en/insights/2025/04/eu-commission-publishes-guidelines-on-the-prohibited-ai-practices-under-the-ai-act); [CMS](https://cms.law/en/gbr/legal-updates/eu-commission-issues-guidelines-on-prohibited-ai-practices-part-ii); [Bundesnetzagentur](https://bundesnetzagentur.de/EN/Areas/Digitalisation/AI/08_ProhibitedPractices/start.html)
- In the 2023 TikTok data-donation study, the export included the full viewing history and engagement activities. This confirms that the input is a detailed behavioral record — [Zannettou et al. (ar5iv)](https://ar5iv.labs.arxiv.org/html/2301.04945)

### Inferences
- **Legal basis**: for features that infer Art. 9 traits, the only realistic exception for a consumer app is Art. 9(2)(a) explicit consent. That means a separate opt-in for each sensitive dimension, easy withdrawal, and no bundling with sign-up. Legitimate interest under Art. 6(1)(f) cannot lift the Art. 9 prohibition.
- **Avoiding Art. 9 by design**: an app that only produces content "niches" ("you watch a lot of #booktok, cooking, lifting") and does not label the person with a protected trait is on safer ground. Even so, C-184/20 suggests that a niche such as "LGBTQ+ creators" or "chronic-illness content" may itself "reveal" a trait. Treat such clusters as sensitive and gate them behind opt-in.
- **Controller status**: if processing happens entirely on the user's device and the developer never receives the export or the results, the developer may process little or no personal data as a controller. This is the strongest risk reducer. It is an inference: no source in this session addressed controllership for local-first apps, and CJEU case law on joint controllership exists but was not reviewed.
- **AI Act**: inferring the *viewer's* traits from the *creators'* faces or voices could be argued to fall within Art. 5(1)(g), because it categorises the creators biometrically. Avoid biometric analysis of frames for sensitive traits altogether.
- **Third-party data**: creator handles and captions are personal data of the creators. Keep them minimal, and avoid building profiles of creators.

### Gaps
- The full judgment texts (CURIA) were not read; the findings rely on law-firm summaries.
- The EDPB's own DPIA guidelines and any EDPB guidance on inferences/profiling were not fetched directly.
- No source was found on whether "self-reflection" framing, where the user requests analysis of their own data, changes the analysis. The GDPR household exemption applies to the user, not to the app provider; this is from general knowledge and was not verified here.

---

## 6. US law: CCPA/CPRA, Washington MHMDA, other state laws, FTC Section 5, COPPA and teens, BIPA, VPPA

### Takeaway
US exposure centers on four points. (1) Washington's MHMDA reaches *inferred* health data, has a private right of action and is already being litigated. (2) Maryland's MODPA (effective 2025-10-01) bans selling sensitive data and allows processing only when "strictly necessary", regardless of consent. (3) Under CCPA/CPRA, processing sensitive personal information "for the purpose of inferring characteristics" triggers the right to limit, and from 2026 all data of known under-16 users counts as sensitive. (4) The FTC treats browsing-type data as sensitive (Avast, 2024), and the amended COPPA Rule applies from 2026-04-22. BIPA is a serious risk if any face analysis runs on video frames. VPPA risk looks low unless the app itself delivers video and shares viewing data with third parties.

### Cited Findings

**CCPA/CPRA (California)**
- 11 CCR §7027: sensitive personal information collected or processed "without the purpose of inferring characteristics about a consumer" is not subject to requests to limit. A business that only processes it without such a purpose (and says so in its privacy policy) need not post a "Limit the Use of My Sensitive Personal Information" link. Exceptions are in §7027(m) — [Cornell LII 11 CCR §7027](https://law.cornell.edu/regulations/california/11-CCR-7027)
- The 2025 regulation updates make all personal information of consumers under 16 sensitive personal information where the business has actual knowledge of their age — [Latham & Watkins, Oct 2025](https://www.lw.com/en/insights/2025/10/navigating-new-obligations-under-the-ccpa-updated-regulations); [CPPA Final Statement of Reasons](https://www.cppa.ca.gov/regulations/pdf/ccpa_updates_cyber_risk_admt_fsor_and_uid.pdf)

**Washington My Health My Data Act**
- "Consumer health data" can include inferred health information. The Act gives a private right of action through the Washington CPA, with actual damages, attorney's fees and possible trebling — [Orrick, Feb 2025](https://www.orrick.com/en/Insights/2025/02/First-Lawsuit-Filed-Under-Washingtons-My-Health-My-Data-Act); [WilmerHale, 2025-02-20](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20250220-first-lawsuit-filed-under-washingtons-my-health-my-data-act)
- The first suit was *Maxwell v. Amazon.com* (W.D. Wash., filed 2025-02-10), over SDK data collection. Commentators flagged weaknesses in its injury allegations — [Orrick](https://www.orrick.com/en/Insights/2025/02/First-Lawsuit-Filed-Under-Washingtons-My-Health-My-Data-Act); [Proskauer](https://www.proskauer.com/blog/my-health-my-dollar-amazons-health-data-troubles-in-washington)

**Other states**
- Maryland MODPA: in effect 2025-10-01, enforcement from 2026-04-01. A controller "may not sell sensitive data", the first such ban even with consent. Collection and processing of sensitive data are limited to what is "strictly necessary" for the product, "irrespective of consumer consent"; the term is undefined. It also restricts targeted advertising and sale for under-18s, with the knowledge standard described differently by different sources — [Maryland AG](https://oag.maryland.gov/Resources-Info/Pages/data-privacy.aspx); [Bloomberg Law](https://news.bloomberglaw.com/business-and-practice/maryland-privacy-crackdown-raises-bar-for-disclosure-compliance); [Manatt](https://www.manatt.com/insights/newsletters/privacy-and-data-security/now-in-effect-maryland-law-raises-bar-on-sensitive-data-data-minimization-and-children-s-privacy); [DLA Piper](https://www.dlapiper.com/en/insights/publications/2024/07/us-maryland-online-data-privacy-act-summary-and-comparative-analysis)
- Connecticut SB 1295 (Public Act 25-113): signed June 2025, substantive changes effective 2026-07-01. It expands "sensitive data" (disability or treatment, neural data, nonbinary/transgender status), adds minors' provisions and expands the profiling opt-out — [FPF](https://fpf.org/blog/the-connecticut-data-privacy-act-gets-an-overhaul-again/); [Hunton](https://www.hunton.com/privacy-and-information-security-law/connecticut-amends-the-connecticut-data-privacy-act); [WilmerHale, 2026-07-31](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260731-connecticut-amends-its-data-privacy-act-to-increase-data-protections)

**FTC Section 5**
- *Avast* (proposed February 2024, final June 2024): the FTC treated re-identifiable browsing data as sensitive, because it "reveals consumers' religious beliefs, health concerns", among other traits. The order bans selling or licensing browsing data for advertising, requires affirmative express consent for other sharing, requires deletion of derived models and algorithms, and carries a $16.5M payment — [FTC press release, June 2024](https://www.ftc.gov/news-events/news/press-releases/2024/06/ftc-finalizes-order-avast-banning-it-selling-or-licensing-web-browsing-data-advertising-requiring-it); [Chair Khan statement](https://www.ftc.gov/system/files/ftc_gov/pdf/2024.02.21StatementofChairKhanRegardingAvast.pdf); [FTC Tech blog](https://ftc.gov/policy/advocacy-research/tech-at-ftc/2024/03/ftc-cracks-down-mass-data-collectors-closer-look-avast-x-mode-inmarket); [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20240909-ftcs-enforcement-action-against-avast-signals-increased-focus-on-consumer-web-data)
- It is unclear whether the FTC's "sensitive" framing of browsing data marks a lasting shift — [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20240909-ftcs-enforcement-action-against-avast-signals-increased-focus-on-consumer-web-data)

**COPPA and teens**
- The amended COPPA Rule was published 2025-04-22, took effect 2025-06-23, and has applied since 2026-04-22. It requires neutral age gates (ask for a date of birth, not "are you over 13?"), separate parental consent before disclosing children's data to third parties, and a new "mixed audience" definition — [Federal Register](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule); [Latham & Watkins](https://www.lw.com/en/insights/2025/05/ftc-publishes-updates-to-coppa-rule); [White & Case](https://www.whitecase.com/insight-alert/unpacking-ftcs-coppa-amendments-what-you-need-know); [Davis Polk](https://www.davispolk.com/index%2Ephp/insights/client-update/ftc-prioritizes-coppa-enforcement-new-compliance-obligations-take-effect)

**BIPA (Illinois)**
- A 2024 amendment (Public Act 103-0769, effective 2024-08-02) limits damages to one recovery per person per collection method. The Seventh Circuit held it retroactive in *Clay v. Union Pacific* (April 2026). Statutory damages remain $1,000 for negligent and $5,000 for intentional or reckless violations — [Duane Morris, 2026-04-03](https://blogs.duanemorris.com/classactiondefense/2026/04/03/seventh-circuit-holds-bipa-amendment-applies-retroactively-reversing-three-illinois-federal-court-decisions/); [Reed Smith](https://www.reedsmith.com/our-insights/blogs/viewpoints/102moxx/the-clay-decision-how-the-7th-circuit-is-molding-the-future-of-bipa-damages); [AFS Law](https://www.afslaw.com/perspectives/privacy-counsel/damages-limiting-amendment-bipa-applies-retroactively)

**VPPA**
- In *Salazar v. Paramount Global* (No. 25-459), cert was granted 2026-01-26 on whether "goods or services from a video tape service provider" means all of a provider's goods or services, or only audiovisual ones. The circuit split is 2–2 (2d and 7th broad, 6th narrow). Argument was reportedly set for 2026-10-14. No decision was found as of 2026-11-28 — [Cornell LII](https://www.law.cornell.edu/supct/cert/25-459); [EPIC](https://epic.org/scotus-to-resolve-circuit-split-on-vppa-consumer-definition-in-salazar-v-paramount-global/); [ABA, Spring 2026](https://www.americanbar.org/groups/communications_law/resources/magazine/2026-spring/supreme-court-confronts-video-privacy-protection-act-digital-age); [WilmerHale, 2026-01-30](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260130-us-supreme-court-to-define-who-can-sue-under-the-video-privacy-protection-act)
- Commentators expect the case not to fix the split among lower courts over "personally identifiable information" — [Bloomberg Law commentary](https://news.bloomberglaw.com/tax-insights-and-commentary/splintered-video-privacy-rulings-wont-be-fixed-by-supreme-court)

### Inferences
- **MHMDA** is the sharpest US risk for any "health" or "mental health" niche inference, such as eating-disorder, ADHD, pregnancy or fitness/weight-loss content. It reaches inferences, has a private right of action, and (from general knowledge, not verified here) has no revenue threshold. Exclude health-trait inference for Washington users, or get MHMDA-grade separate consent and offer deletion.
- **MODPA's "strictly necessary" test** may be met when the user expressly asks for the sensitive analysis, but the term is undefined. A conservative design either does not infer sensitive categories for Maryland users or makes that inference an explicit, user-requested feature with no retention.
- **CCPA**: if the app deliberately infers sensitive traits, it is processing sensitive personal information "for the purpose of inferring characteristics", so the right-to-limit machinery applies. Whether the app crosses the CCPA thresholds is a separate question (see Gaps).
- **FTC**: under the Avast reasoning, viewing histories are analogous to browsing data. Any sale or sharing for advertising without affirmative express consent is high-risk, and so is any privacy promise the app does not keep (deception).
- **COPPA and teens**: TikTok's minimum age is 13, but a history export from a 13–17-year-old is plausible. Use a neutral date-of-birth gate. Block under-13s. For under-16s or under-18s, disable sensitive inferences and any sharing (CCPA, Maryland and Connecticut minors' rules).
- **BIPA**: running face detection or recognition on video frames would capture face geometry of *creators* who never consented. That cannot be fixed by user consent. Avoid facial analysis entirely, or use only face-free signals (captions, audio transcripts, OCR of on-screen text).
- **VPPA**: the app is likely not a "video tape service provider", because it neither rents, sells nor delivers video. Displaying TikTok embeds while also running ad pixels (Meta Pixel and the like) that report what the user viewed is the pattern VPPA suits target. Do not put third-party trackers on pages that render viewing history.

### Gaps
- CCPA applicability thresholds (revenue about $25M+ adjusted, 100k+ consumers, or 50% of revenue from selling or sharing) were not re-verified this session.
- MHMDA's scope details (no revenue threshold; consent and authorization requirements for sale) were not verified this session.
- The full sensitive-data rules of Colorado, Virginia, Oregon, Texas and others, and California's or Maryland's Age-Appropriate Design Codes (and litigation over them), were not researched. Most comprehensive state laws require opt-in consent for sensitive data, and several now cover data "revealing" or inferred about protected traits; this needs a per-state check.
- No source was found on how the BIPA amendment applies to facial geometry taken from video frames.

---

## 7. Sending viewing histories to third-party LLM APIs (OpenAI, Anthropic, Google)

### Takeaway
All three major providers say paid API data is not used for training by default. They differ on retention. OpenAI keeps abuse-monitoring logs for up to 30 days, with Zero Data Retention only for approved customers and not on every endpoint. Anthropic's frontier "Covered Models" require 30-day retention and are not available under ZDR. Google's no-training protection depends on billing being enabled and on not opting into the "Contributor" discount tier. Sending raw histories or sensitive inferences to an LLM makes the provider a processor or sub-processor, so it needs a DPA, a privacy-policy disclosure and possibly cross-border transfer mechanisms.

### Cited Findings
- OpenAI: API data is not used for training by default. Abuse-monitoring logs are retained for up to 30 days unless longer retention is required by law. Zero Data Retention is available only to approved customers, and endpoints marked not ZDR-eligible "may still store application state" — [OpenAI: Your data](https://developers.openai.com/api/docs/guides/your-data)
- Axios (2026-08-19) reported that OpenAI previewed a "zero-retention safety system" while Anthropic required data logs. The details were not confirmed against official pages — [Axios](https://axios.com/2026/08/19/openai-previews-zero-retention-safety-system-as-anthropic-requires-data-logs)
- Anthropic: the commercial terms state that Anthropic may not train models on Customer Content from the Services — [Anthropic Commercial Terms](https://www.anthropic.com/legal/commercial-terms)
- Anthropic: "Covered Models" (Claude Fable 5.1/5.2 and Mythos) require 30-day data retention and are "not available under zero data retention unless expressly authorized by Anthropic". Requests from ZDR orgs get `400 invalid_request_error`. Message Threads and Managed Agents are not ZDR-eligible — Anthropic claude-api developer documentation bundled with Claude Code (cached 2026-11-03), no public URL in the bundle; Message Threads docs: [platform.claude.com message-threads](https://platform.claude.com/docs/en/build-with-claude/message-threads.md)
- Google Gemini API: for billing-enabled projects the logs policy governs data use. An opt-in "Contributor Tier" trades discounted tokens for permission to use data, and forum posts say paid-tier protections depend on project and billing setup — [Gemini API logs policy](https://ai.google.dev/gemini-api/docs/logs-policy); [Google AI developer forum](https://discuss.ai.google.dev/t/is-my-data-used-for-training-or-retained-with-gemini-paid-api-calls/64837)

### Inferences
- For sensitive inferences, prefer on-device models (in-browser embeddings or small local LLMs). If a cloud LLM is needed, send only de-identified, aggregated features (for example, top-k hashtags and caption snippets with no user ID or timestamps). Use a ZDR-eligible model or endpoint where available, and do not use frontier "covered" models that require retention.
- Disclose the LLM provider as a sub-processor. Under GDPR, Art. 9 explicit consent should cover that the analysis runs on a third-party AI service.

### Gaps
- Anthropic's public ZDR documentation page was not fetched. The "covered model" retention facts come from Anthropic's bundled developer docs and from a secondary report.
- The exact current Gemini paid-tier retention period was not confirmed.

---

## 8. Design patterns that reduce legal risk

### Takeaway
The strongest risk reducers come from architecture. Process the export locally in the browser (WebAssembly or in-browser embeddings), never upload or store the raw export, and enrich through official public surfaces (oEmbed or embeds) called from the user's own browser. Make sensitive-trait inference opt-in for each category, off for minors and excluded or tightly gated in WA and MD. Never sell, share or ad-target. Avoid face or biometric analysis of frames. Present the product as user-requested self-reflection, but do not rely on that framing as a legal shield.

### Cited Findings
- Art. 9 is triggered by data that "allows" sensitive information to be revealed, whatever the controller intends — [FRA C-252/21 summary](https://fra.europa.eu/en/node/44533); [Baker McKenzie on C-184/20](https://connectontech.bakermckenzie.com/?p=4552)
- The ICO's test turns on intentionally drawing a special-category inference — [ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-is-special-category-data)
- Under CCPA §7027, no right-to-limit link is needed if sensitive personal information is not used to infer characteristics — [Cornell LII](https://law.cornell.edu/regulations/california/11-CCR-7027)
- MODPA bans the sale of sensitive data outright and limits its processing to what is strictly necessary — [Maryland AG](https://oag.maryland.gov/Resources-Info/Pages/data-privacy.aspx)
- The FTC Avast order required deleting derived algorithms and banned selling browsing data for ads — [FTC](https://www.ftc.gov/news-events/news/press-releases/2024/06/ftc-finalizes-order-avast-banning-it-selling-or-licensing-web-browsing-data-advertising-requiring-it)
- COPPA requires neutral age gating — [White & Case](https://www.whitecase.com/insight-alert/unpacking-ftcs-coppa-amendments-what-you-need-know)
- TikTok's Data Portability review asks whether apps support deleting TikTok-sourced data on request — [TikTok DP application guidelines](https://developers.tiktok.com/docs/en/data-portability-api-application-guidelines)
- Scraping guides warn that TikTok profile data is personal data needing a lawful basis under GDPR or CCPA — [HasData](https://hasdata.com/blog/tiktok-scraping-python)

### Inferences (recommended pattern set)
1. **Local-first parsing**: parse the export ZIP or JSON in the browser, with no server upload. Keep derived results in the browser (IndexedDB) and let the user delete them. Offer an explicit "nothing leaves your device" mode.
2. **Enrichment from the user's browser**: call oEmbed, or render official embeds, from the client if CORS allows (unverified). Otherwise use a thin server proxy that caches only non-personal video metadata keyed by video ID, never linked to a user ID. Rate-limit, and back off on errors.
3. **Sampling**: enrich a capped, stratified sample instead of the full history. That cuts cost, request volume and the amount of data retained.
4. **Two tiers of inference**: (a) default "content niches" (topics, formats, creators), with protected-trait-adjacent clusters suppressed or collapsed; (b) opt-in "sensitive lens" per category (health, sexuality, religion, politics, ethnicity), with an explicit consent screen, processed on-device only, never stored server-side, and disabled for under-18s and possibly for WA and MD residents.
5. **No biometrics**: no face detection or recognition on frames. If visual analysis is needed, use scene or object tags, not face attributes.
6. **No selling, sharing or ads**: no third-party ad pixels on analysis pages (to avoid VPPA and FTC risk), and no data brokering. Say so plainly in the privacy policy, then keep the promise to avoid FTC deception claims.
7. **Age gate**: neutral date-of-birth entry, block under-13s, restricted features for under-18s.
8. **Documentation**: a DPIA for EU/UK users, a record of processing, sub-processor disclosure for any LLM or enrichment vendor, and a deletion flow.
9. **Avoid scraping where possible**: prefer oEmbed and official surfaces. If you use paid scrapers, do so knowing the ToS risk, keep a vendor DPA, and never use logged-in or developer credentials to scrape.
10. **Framing**: "self-reflection" (the user asks to analyze their own data) helps with transparency and purpose limitation, and supports MODPA-style "requested by the consumer" arguments. It does not take processing outside GDPR Art. 9 or MHMDA.

### Gaps
- No regulator guidance was found that specifically approves local-first or on-device processing as removing controller obligations. This needs counsel review.
- No source evaluated "self-reflection" apps (for example, Spotify Wrapped-style analyzers of third-party exports) under these laws. No enforcement precedent for this product category was found.
