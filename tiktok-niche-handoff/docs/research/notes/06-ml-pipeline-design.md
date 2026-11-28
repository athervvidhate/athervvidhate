# ML Pipeline & System Design for Discovering, Naming, and Describing a Person's TikTok "Interest Niches" (as of late Nov 2026)

Research notes for the report writer. Research date: 2026-11-28. Notes on sourcing:
- Items marked **(verified this session)** were confirmed against search results in this session.
- Items marked **(background, not re-fetched)** come from well-known papers or docs that I could not open this session. arXiv, modelmenu.dev and Firecrawl were unreachable or out of credits; only search-result snippets were available. The report writer should treat these as reliable-but-unverified and spot-check the most important numbers.
- Many 2026 prices come from third-party aggregator sites, not vendor pages. Each is flagged.

---

## Q1. Video representation: which signals best separate short-form niches, and what does it cost per 10k videos?

### Takeaway
Use a **text-first fused representation**: caption + hashtags (with #fyp-style noise removed) + creator handle + sound title + optional transcript/OCR snippet, embedded with a modern instruction-tuned embedding model. Better still, embed an **LLM-written one-line "niche facet"** per video (the Clio approach). Add **graph signals** (shared creators and sounds) as extra edges at clustering time. Text embedding costs well under $1 per 10k videos. Transcription adds about $12–40 per 10k. Full video embeddings cost $100s per 10k and are not justified per user. Use them only through a global, deduplicated cache, if at all.

### Cited Findings

**What the TikTok export actually contains (this drives everything):**
- TikTok's data-portability docs list "Favorite Videos" as Date + Video landing page link, and "Searches" as Date + Search Term. Browsing history is likewise date + link. — [TikTok for Developers: Data Types](https://developers.tiktok.com/doc/data-portability-data-types) (verified this session)
- A community write-up says the "All data" export includes "Video Browsing History", and each entry is only a video link plus a date (the view date, not the post date). Custom "Activity"-only exports left browsing history out. — [levon003 blog, Jan 2025](https://levon003.github.io/2025/01/16/tiktok-download.html) (verified this session)
- Likes sit at `Activity → Like List → ItemFavoriteList`, and each item has a `link`. — community scripts, e.g. [tiktok-save](https://www.github.com/samirelanduk/tiktok-save) and [tikfav](https://www.npmjs.com/package/tikfav) (search snippet; exact attribution between the two not confirmed)
- Recap-tool docs say the export records when each video *started playing*, not how long it was watched. This contradicts a general guide that claims watch duration is included. The recap-tool version is the more credible one. — [TikTok Unwrapped](https://tiktokunwrapped.github.io), [Redact TikTok Wrapped](https://redact.dev/tools/tiktok-wrapped) (search snippets)
- So captions, hashtags, creator, sound, transcript and thumbnail are **not** in the export and must come from enrichment. TikTok's public oEmbed endpoint returns caption title, author name/URL and a thumbnail URL for a video link. — [TikTok Embed docs](https://developers.tiktok.com/doc/embed-videos) (background, not re-fetched). TikTok's Research API has a "query user liked videos" endpoint, but it is restricted to approved researchers. — [Research API spec](https://developers.tiktok.com/doc/research-api-specs-query-user-liked-videos) (verified exists this session)

**Text embedding models (MTEB state, 2026):**
- Microsoft open-sourced **Harrier-OSS v1** (Apr 2026). It ranked #1 on multilingual MTEB v2 as of Apr 6, 2026. Scores: 27B = 74.3, 0.6B = 69.0, 270M = 66.5. Dimensions are 5,376 / 1,024 / 640, all with a 32,768-token context. The models are decoder-only with last-token pooling and instruction-tuned. The 0.6B is built on Qwen3 and the 270M on Gemma 3. — [Bing blog, Apr 2026](https://blogs.bing.com/search/April-2026/Microsoft-Open-Sources-Industry-Leading-Embedding-Model); [HF: harrier-oss-v1-27b](https://huggingface.co/microsoft/harrier-oss-v1-27b); [HF: harrier-oss-v1-270m](https://huggingface.co/microsoft/harrier-oss-v1-270m)
- The 0.6B Harrier was distilled from larger family members, which partly explains its strong score for its size. — [Microsoft Foundry blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/now-in-foundry-microsoft-harrier-and-nvidia-egm-8b/4510851)
- An aggregator snapshot (Nov 18, 2026) still lists Harrier-OSS v1 27B first, at MTEB avg 74.27 and retrieval 78.27. Another aggregator (Oct 2026) lists QZhou-Embedding (75.97) and Qwen3-Embedding-8B (75.23) as the best open English models. Scores across aggregators use different task subsets and are not directly comparable. — [modelmenu.dev MTEB (Nov 2026)](https://modelmenu.dev/benchmarks/mteb); [presenc.ai open-weight embeddings 2026](https://presenc.ai/research/best-open-weight-embedding-models-2026); [QZhou-Embedding report](https://arxiv.org/pdf/2508.21632) (search snippets; official HF MTEB leaderboard not retrieved)
- **Qwen3-Embedding** comes in 0.6B, 4B and 8B, with 1024 / 2560 / 4096 dimensions. All support Matryoshka (MRL) custom output dimensions (the 0.6B accepts 32–1024), instructions, a 32K context and 100+ languages. The 8B scored 70.58 on MTEB Multilingual and was #1 as of June 5, 2025. License is Apache 2.0. — [Qwen3 Embedding blog](https://qwenlm.github.io/blog/qwen3-embedding); [Qwen3 Embedding paper](https://arxiv.org/abs/2506.05176v3)
- Google's Gemini Embedding has a technical report (2025). — [Gemini Embedding paper](https://arxiv.org/pdf/2503.07891)

**Embedding API prices (per 1M tokens, 2026; mostly aggregators):**
- OpenAI text-embedding-3-small is about $0.02 and text-embedding-3-large about $0.13 (one source gives $0.065 batch for large). Voyage 4 is $0.12 (large), $0.06 (standard) and $0.02 (lite). Cohere embed-v4 is about $0.12 in most sources, with one $0.01 outlier, and one source notes no public per-token price on Cohere's page. — [buildmvpfast comparison](https://www.buildmvpfast.com/blog/best-embedding-model-comparison-voyage-openai-cohere-2026); [aiapiprices embeddings](https://aiapiprices.com/embeddings-api-pricing/); [aiapiprices Cohere v4](https://aiapiprices.com/cohere-embed-v4-pricing/); [deploybase](https://deploybase.ai/articles/best-embedding-models) (aggregators; verify on vendor pages)
- **Gemini Embedding 2** is a natively multimodal embedding model covering text, image, PDF, audio and video. Google's pricing page lists online rates per 1M input tokens of text $0.20, image $0.45, audio $6.50 and video $12.00. Batch is half price and output is free. It is still labeled "Preview" on Google's page, while one aggregator says it has been stable on the Gemini API since Apr 22, 2026. — [Google Cloud Model Garden pricing](https://cloud.google.com/model-garden/pricing); [OpenRouter: gemini-embedding-2](https://openrouter.ai/google/gemini-embedding-2); [embeddingcost.com/google](https://embeddingcost.com/google); [Gemini Embedding 2 paper](https://arxiv.org/pdf/2605.27295)

**Multimodal / video embeddings:**
- **SigLIP 2** (Google DeepMind, Feb 2025) comes in ViT-B (86M), L (303M), So400m (400M) and g (1B). It was trained on 109 languages (90% English pairs). ViT-g reaches 85.0% ImageNet zero-shot, and a NaFlex variant supports native aspect ratios. It is in HF Transformers and is a strong open local thumbnail and frame encoder. — [SigLIP 2 paper](https://arxiv.org/abs/2502.14786); [HF Transformers SigLIP2 docs](https://huggingface.co/docs/transformers/main/model_doc/siglip2)
- **Twelve Labs Marengo:** the legacy developer pay-as-you-go Embed API was $0.042/min of video ($0.0083/min audio), plus $0.0015/min/month for embedding infrastructure, with a 600-minute free tier. With Marengo 3.5 (2026), billing moved to modality-specific tokens. One aggregator snapshot (Sep 11, 2026) gives video at $0.26/1M tokens, but tokens-per-minute is not published in what I found. — [Twelve Labs pricing](https://www.twelvelabs.io/pricing-2); [Marengo 3.5 blog](https://www.twelvelabs.io/blog/marengo-3.5); [usagepricing.com snapshot](https://www.usagepricing.com/blueprint/activity/twelve-labs-2026-09-11-embed-api-token-pricing)

**Transcription and music ID:**
- Batch STT prices (Oct–Nov 2026 aggregator tables): AssemblyAI Universal-2 about $0.0025/min, OpenAI gpt-4o-mini-transcribe about $0.003/min. Deepgram Nova-3 is $0.0043/min pre-recorded and $0.0048–0.0077/min streaming, and sources conflict on which rate applies. — [convertaudiototext STT pricing 2026](https://convertaudiototext.com/blog/speech-to-text-api-pricing-2026); [Cekura Deepgram pricing](https://www.cekura.ai/blogs/deepgram-pricing); [Deepgram STT comparison](https://deepgram.com/blog/best-speech-to-text-apis-2026)
- faster-whisper (CTranslate2) is "up to 4x faster than openai/whisper for the same accuracy while using less memory", which makes local transcription viable on a server GPU. — [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) (background, not re-fetched)
- ACRCloud publishes no public per-request price: it offers a 14-day free trial, then pay-per-use or sales quotes. The only per-1,000 figure found is an old 2019 forum post ($5.8/1000 beyond 100 free/day), which is unreliable. AudD is an alternative. — [ACRCloud Music Recognition](https://acrcloud.com/music-recognition/); [dBpoweramp forum (2019)](https://forum.dbpoweramp.com/forum/other-topics/wishlist/39494-acrcloud-recognition-and-metadata); [AudD](https://audd.io/)

**Graph / co-occurrence signals (prior art):**
- **PinnerSage** (Pinterest, KDD 2020) builds multi-embedding user profiles. It clusters a user's last 90 days of action pins with Ward hierarchical agglomerative clustering and represents each cluster by a medoid with an importance score. Light users get about 3–5 clusters and heavy users about 75–100. It beat single-embedding baselines in offline and A/B tests. — [PinnerSage arXiv](https://arxiv.org/abs/2007.03634); [Pinterest Engineering blog](https://medium.com/pinterest-engineering/pinnersage-multi-modal-user-embedding-framework-for-recommendations-at-pinterest-bfd116b49475)
- **SimClusters** (Twitter, KDD 2020) makes overlapping communities a general representation layer. It builds a producer–producer similarity graph from the bipartite follow graph and runs Metropolis–Hastings sampling-based community detection. Users and content become sparse, interpretable community vectors at billions-of-users scale. — [Twitter/X help: SimClusters overview](https://help.x.com/en/resources/recommender-systems/communities-recommendations); [DBLP: Satuluri et al. KDD 2020](https://dblp.uni-trier.de/rec/conf/kdd/SatuluriWZQWDTJ20.html)

**Cost arithmetic for 10k videos (my calculations from the prices above):**
- Assume about 60 tokens/video for caption + hashtags + creator + sound, and about 300 tokens with a transcript. That is 0.6M–3M tokens per 10k. text-embedding-3-small or Voyage-4-lite ($0.02/M) cost **$0.01–0.06**. Voyage-4-large or Cohere v4 ($0.12/M) cost **$0.07–0.36**. Gemini Embedding 2 text ($0.20/M) costs **$0.12–0.60**, or half that on batch. — prices from [aiapiprices](https://aiapiprices.com/embeddings-api-pricing/) and [Google pricing](https://cloud.google.com/model-garden/pricing)
- Transcription, assuming a 30 s average video = 5,000 audio-minutes per 10k: about **$12.50 (AssemblyAI) / $15 (gpt-4o-mini-transcribe) / $21–38 (Deepgram)**. — prices from [convertaudiototext](https://convertaudiototext.com/blog/speech-to-text-api-pricing-2026)
- Twelve Labs legacy video embed: 5,000 min × $0.042 = **about $210 per 10k** plus storage. — [Twelve Labs pricing](https://www.twelvelabs.io/pricing-2)
- Gemini Embedding 2 on thumbnails and video uses an assumed token rate. Gemini's generative models historically count about 258 tokens per image and about 263 tokens per second of video ([Gemini token docs](https://ai.google.dev/gemini-api/docs/tokens), background, may differ for Embedding 2). Thumbnails come to about 2.6M tokens × $0.45 ≈ **$1.16 per 10k**. Full 30 s videos come to about 79M tokens × $12 ≈ **$950 per 10k**, or about $475 on batch.

### Inferences
- **Text should dominate niche separation on TikTok.** Niches like "Desi wedding TikTok" or "Souls-like lore" are mostly signalled by language, hashtags, creators and sounds, not pixels. Thumbnails mainly help with aesthetic niches (e.g., "cottagecore", "clean girl", "car detailing") and with captionless or non-English videos. No head-to-head benchmark on short-video niche separation was found (see Gaps), so this is a judgment call that should be validated with the intrusion tests in Q5.
- **Recommended per-video document:** `"{caption minus generic tags} | tags: {hashtags minus stoplist: fyp, foryou, foryoupage, viral, trending, xyzbca…} | creator: @{handle} | sound: {sound title / artist} | said: {first ~60 words of transcript or on-screen text}"`.
- **Clio-style facet step (high leverage):** have a cheap LLM write one line per video, e.g. "A comedic skit about corporate meeting culture from a Gen-Z office-worker POV". Embed that line instead of, or in addition to, the raw text. This normalizes slang, emoji-only and multilingual captions into comparable semantic space. Cost is about $0.25–0.50 per 10k videos with Claude Haiku 5.5 batch (see Q5 pricing).
- **Model picks (Nov 2026):**
  - Server API, cheapest: OpenAI text-embedding-3-small or Voyage-4-lite.
  - Server API, quality: Voyage-4-large, Gemini Embedding 2 (also does images in the same space) or Cohere embed-v4.
  - Self-hosted open: Qwen3-Embedding-0.6B/4B or Harrier-OSS-v1-0.6B. Use MRL to truncate to 256–512 dims for clustering speed.
  - In-browser: Harrier-OSS-v1-270m (640-d), or a small multilingual e5/gte-class model, if ONNX builds exist (unverified).
  - Thumbnails, local: SigLIP 2 So400m or B. Thumbnails, API: Gemini Embedding 2 image.
- **Graph signals are nearly free and very discriminative.** Two videos by the same creator, or using the same non-generic sound, are strong evidence of the same niche. Build a heterogeneous kNN graph: embedding-kNN edges plus same-creator edges plus same-sound edges plus shared rare-hashtag edges, weighted by IDF. Then run community detection (Q2). This mirrors SimClusters and PinnerSage at personal scale.
- **Transcription is optional and should be selective.** Run VAD first, transcribe only videos with speech and little caption text, and skip music-only videos. Downloading TikTok media for audio or frames carries ToS and legal risk and adds latency. Text-only from oEmbed is the safest MVP.
- **Full video embeddings (Twelve Labs, Gemini video) are not cost-justified per user.** At $200–950 per 10k they only make sense with a global cache keyed by video ID, where popular videos are embedded once across all users.

### Gaps
- No published benchmark compares text vs. thumbnail vs. video embeddings for *niche/topic separation on short-form social video*. The CHI 2026 TikTok paper ([arXiv 2503.20030](https://arxiv.org/html/2503.20030v2)) uses ML video-content analysis, but I could not read its feature comparison.
- The official HF MTEB leaderboard (and its **clustering** sub-score, which matters more here than the overall average) could not be fetched. Model choice should be checked against the MTEB clustering column.
- Gemini Embedding 2's actual tokens per image and per video second were not confirmed. Twelve Labs Marengo 3.5 tokens per minute were not found.
- Whether Harrier/Qwen3-Embedding have official ONNX/Transformers.js builds was not verified.
- Which fields TikTok oEmbed returns in 2026 (e.g., whether the sound/music title is included) was not re-verified. Sound names may require page scraping.
- VideoPrism availability and licensing was not researched.

---

## Q2. Clustering: BERTopic vs HDBSCAN vs Leiden vs hierarchical vs overlapping vs LLM-native, and small personal datasets

### Takeaway
For a 2k–50k personal history, use **embeddings → (optional UMAP to ~5–10 dims) → a kNN graph enriched with creator and sound edges → Leiden at 2–3 resolutions**. This gives a natural niche → super-niche hierarchy. HDBSCAN, or BERTopic as a ready-made wrapper, is a solid alternative with built-in c-TF-IDF keywords, outlier handling, topics-over-time and soft distributions. Add **soft or overlapping membership** with HDBSCAN membership vectors, BERTopic `approximate_distribution`, or LLM multi-label concept scores (LLooM-style). Use **LLM-native methods** (Clio, TnT-LLM, k-LLMmeans, LLooM) for the *naming and taxonomy layer*, not for raw assignment of 20k items.

### Cited Findings
- **BERTopic** is a modular pipeline (embeddings → UMAP → HDBSCAN → c-TF-IDF) with pluggable representation models, including KeyBERTInspired and LLM wrappers (e.g., an OpenAI model generating labels). It supports `.partial_fit` (online), `.topics_over_time(docs, timestamps)` (dynamic), zero-shot topics (predefined topics plus newly discovered ones) and `.merge_models` (v0.16) to combine fitted models. — [BERTopic GitHub README](https://github.com/maartengr/bertopic); [BERTopic v0.16 newsletter](https://newsletter.maartengrootendorst.com/p/bertopic-what-is-so-special-about)
- BERTopic also has `hierarchical_topics` (agglomerative tree over topics), `approximate_distribution` (per-document topic mixture, i.e. soft membership) and `reduce_outliers` (reassigning HDBSCAN's -1 noise documents). — [BERTopic docs: hierarchical topics](https://maartengr.github.io/BERTopic/getting_started/hierarchicaltopics/hierarchicaltopics.html); [distribution](https://maartengr.github.io/BERTopic/getting_started/distribution/distribution.html); [outlier reduction](https://maartengr.github.io/BERTopic/getting_started/outlier_reduction/outlier_reduction.html) (background, not re-fetched)
- A 2025 paper stresses that online and dynamic topic modeling are different settings. It calls BERTopic's merge-based approach "pseudo-online" and notes that a topic can split into several subtopics as new data arrives, creating hard-to-interpret extra topics. — [arXiv 2504.07711](https://arxiv.org/html/2504.07711v2)
- A 2025 paper studies LLM-assisted topic reduction for BERTopic on social media data. — [arXiv 2509.19365](https://arxiv.org/pdf/2509.19365) (found; contents not read)
- The HDBSCAN library supports **soft clustering** (`all_points_membership_vectors`), giving each point a membership-probability vector across clusters. — [hdbscan docs: soft clustering](https://hdbscan.readthedocs.io/en/latest/soft_clustering.html) (background, not re-fetched)
- **Leiden** (Traag, Waltman & van Eck, Sci. Rep. 2019) fixes Louvain's tendency to produce badly connected or even disconnected communities, guarantees well-connected communities, and is faster. It has a resolution parameter that gives coarse-to-fine partitions. — [From Louvain to Leiden](https://www.nature.com/articles/s41598-019-41695-z) (background, not re-fetched)
- **PinnerSage** chose Ward agglomerative clustering on a user's own items for its per-user interest clusters, because Ward merges only conceptually similar items. Cluster count scales with activity (about 3–5 to about 75–100). — [PinnerSage arXiv](https://arxiv.org/abs/2007.03634)
- **Clio** (Anthropic, Dec 2024):
  - It extracts a natural-language *facet* per item with Claude, embeds the facets and k-means-clusters them.
  - It then builds a multi-level hierarchy by combining k-means with prompting, so users can drill from broad to specific.
  - Only aggregated higher-level clusters are visible to analysts.
  - The system is now branded "Anthropic Insights" (Aug 2026 update).
  - Sources: [Clio arXiv 2412.13678](https://arxiv.org/abs/2412.13678); [Anthropic Clio page](https://www.anthropic.com/news/clio); [Simon Willison summary](https://simonwillison.net/2024/Dec/12/clio/)
- **TnT-LLM** (Microsoft, KDD 2024) has two phases. First, zero-shot multi-stage prompting has an LLM generate and iteratively refine a label taxonomy. Second, LLM labels become pseudo-labels for training a lightweight classifier that runs at scale. It was applied to Bing Copilot logs and produced more accurate, relevant taxonomies than baselines. — [TnT-LLM arXiv](https://arxiv.org/abs/2403.12173v1); [Microsoft Research page](https://www.microsoft.com/en-us/research/publication/tnt-llm-text-mining-at-scale-with-large-language-models/)
- **LLooM** (Lam et al., CHI 2024) does "concept induction": an LLM iteratively synthesizes sampled text into human-interpretable concepts of increasing generality. Each concept has explicit inclusion criteria, representative examples and 0–1 per-item scores, which is effectively multi-label, overlapping membership. Its concepts beat topic models on quality and coverage. Example: topic model "women, power, female" vs. concept "Criticism of traditional gender roles". — [LLooM arXiv](https://arxiv.org/abs/2404.12259v1); [Stanford HCI page](https://hci.stanford.edu/publications/paper.php?id=489)
- **k-LLMmeans** (Diaz-Rodriguez, 2025) is k-means where an LLM periodically summarizes each cluster and the summary's embedding replaces the numeric centroid. The LLM budget is independent of dataset size. A mini-batch streaming variant gives evolving, interpretable centroids. It outperforms k-means and is comparable to SOTA LLM clustering. v5 adds an LLM-free k-NLPmeans. — [k-LLMmeans arXiv v2](https://arxiv.org/abs/2502.09667v2); [v5 PDF](https://arxiv.org/pdf/2502.09667v5)
- **GoalEx** (Wang, Shang & Zhong, EMNLP 2023) does goal-driven explainable clustering. An LLM proposes natural-language cluster descriptions conditioned on a user goal, then items are assigned and a subset of descriptions is selected (propose–assign–select). — [GoalEx arXiv 2305.13749](https://arxiv.org/abs/2305.13749) (background, not re-fetched)

### Inferences
- **Recommended personal-scale recipe (2k–50k items):**
  1. **Embed** fused text or LLM facets (Q1). L2-normalize and optionally truncate with MRL to 256–512 dims.
  2. **Build a kNN graph** (k ≈ 15–30, cosine) using an exact or HNSW index; at 20k points exact is fine. Add same-creator edges (weight about 0.5–1), same-sound edges for non-generic sounds, and rare-hashtag edges.
  3. **Partition with Leiden** at three resolutions: fine (about 50–200 micro-niches), mid (about 15–40 niches) and coarse (about 5–10 "worlds"). Nested partitions give the niche → super-niche tree directly. Alternatively, use Ward or agglomerative clustering on niche centroids, following PinnerSage.
  4. **Alternative path:** BERTopic(UMAP n_components 5–10, HDBSCAN min_cluster_size ≈ max(8, N/1000)), then `reduce_outliers`, then `hierarchical_topics`. This is convenient and comes with c-TF-IDF keywords, but on short, noisy social text expect a large −1 outlier share that must be reassigned.
  5. **Soft and overlapping membership:** compute each video's affinity to every niche centroid (softmax over cosine) or use HDBSCAN membership vectors. Report a video as belonging to up to 2–3 niches above a threshold. Some cross-cutting dimensions (humor style, aesthetic, language, region) are better handled as separate LLooM-style concept tags than as clusters.
- **Small-data cautions:**
  - With 2k items, many genuine micro-niches have fewer than 10 videos. Lower min cluster size, but require **at least one liked or favorited item** or **at least N distinct creators** before calling something a niche. This avoids "niches" that are one creator's binge or autoplay noise.
  - UMAP and HDBSCAN are stochastic. Run 3–5 seeds and keep clusters stable across runs (ARI/Jaccard).
- **Global-scale difference:** at millions of unique videos, k-means or mini-batch k-means on facets (Clio) or MH-sampling community detection on a creator co-engagement graph (SimClusters) is the scalable choice. TnT-LLM's "LLM builds the taxonomy, small classifier assigns" pattern then lets you label every new video cheaply.
- **LLM-native methods belong in labeling and taxonomy:**
  - Use Clio/TnT-LLM-style prompting to name clusters and build the upper hierarchy.
  - Use k-LLMmeans when you want interpretable centroids that stay stable over time.
  - Use LLooM for cross-cutting, overlapping "concept" tags.
  - Pure LLM assignment of 20k items is unnecessary; embeddings do that.

### Gaps
- Clio's exact hyperparameters were not verified this session because arXiv was unreachable. These include the embedding model (I recall all-mpnet-base-v2), k-means cluster counts, hierarchy depth, minimum aggregation thresholds and its synthetic-data reconstruction accuracy (I recall roughly 94%). The report writer should not quote them without checking [arXiv 2412.13678](https://arxiv.org/abs/2412.13678).
- No study found compares Leiden-on-kNN vs HDBSCAN vs BERTopic specifically on personal short-video histories. Hyperparameters above are engineering defaults, not literature-derived.

---

## Q3. Engagement weighting (watched vs liked vs favorited vs shared vs searched) and tracking niches over time

### Takeaway
Treat signals as **confidence weights on implicit feedback**. Passive views (including autoplay) are weak and noisy. Likes are moderately strong, favorites and shares strong, and searches are explicit intent. Combine them into a per-niche "affinity" score with recency decay. Over time, keep a **stable niche identity** (fixed niche centroids or a global taxonomy) and compute niche share per week or month. Do not refit clusters per period. Render this as a streamgraph with emergence and decline detection.

### Cited Findings
- The export has separate sections for browsing history (date + link), likes (link, with date in recent exports), favorites (date + link) and searches (date + term), but apparently no watch duration. — [TikTok Data Types](https://developers.tiktok.com/doc/data-portability-data-types); [TikTok Unwrapped](https://tiktokunwrapped.github.io)
- The classic implicit-feedback formulation (Hu, Koren & Volinsky 2008) treats observations as *preference* with a *confidence* that grows with signal strength, c = 1 + α·r. This is a standard basis for weighting weak vs strong implicit signals. — [Collaborative Filtering for Implicit Feedback Datasets](http://yifanhu.net/PUB/cf.pdf) (background, not re-fetched)
- A CHI 2024 data-donation study of 347 TikTok users collected 9.2M video views with engagement signals, a dataset of the type needed to calibrate how views relate to likes and shares. — [Zannettou et al., CHI 2024](https://dl.acm.org/doi/10.1145/3613904.3642433)
- A CHI 2026 study predicting whether a user watches more than 10% of a video reached about 70% accuracy (best 69.65%), indicating that watch behavior on TikTok is only weakly predictable from content. — [UIUC CHI 2026 paper](https://dprg.cs.uiuc.edu/data/files/2026/TikTok-CHI2026.pdf); [arXiv 2503.20030](https://arxiv.org/html/2503.20030v2)
- For temporal analysis, BERTopic's `topics_over_time` computes topic representations per time bin after a single global fit. Dynamic modeling (fixed bins, after the fact) differs from online modeling (incremental), and merge-based online updating tends to fragment topics. — [BERTopic README](https://github.com/maartengr/bertopic); [arXiv 2504.07711](https://arxiv.org/html/2504.07711v2)
- k-LLMmeans' mini-batch variant gives interpretable, evolving centroids for streams. — [k-LLMmeans](https://arxiv.org/abs/2502.09667v2)
- PinnerSage scores per-cluster importance with recency weighting and refreshes it daily. — [PinnerSage](https://arxiv.org/abs/2007.03634)

### Inferences
- **Suggested starting weights** (to tune against user feedback, not literature-derived): view = 1; repeated view of the same link within 7 days = +1 each, capped; like = 4; favorite = 6; share = 8 if the export includes Share History; search term matching the niche (embed the search and assign to its nearest niche) = 5 per search.
  - **Niche affinity** = Σ weight × exp(−Δt / half-life). Use a half-life of about 60–90 days for "current you" and no decay for "all-time you".
  - **Separate "fed to you" from "chosen by you":** niches with high views but low like-rate are "algorithm-pushed / guilty pleasure". Niches with a high like or favorite rate are "core identity". Searches are "active curiosity". This distinction is a compelling UX insight and fits what the data can honestly support.
- **Temporal tracking design:**
  1. Fit niches once on the full history, or place videos on the global taxonomy.
  2. Assign each event to a niche (soft).
  3. Aggregate weighted counts per ISO week.
  4. Normalize to shares and smooth (e.g., 3-week rolling).
  5. Detect "emerging" (share up more than k× vs trailing 8 weeks, with minimum support), "fading", "seasonal" (recurs yearly) and "binges" (spike shorter than 2 weeks).
  6. On re-fits, match old and new clusters with the Hungarian algorithm on centroid cosine or member Jaccard to preserve IDs and names.

### Gaps
- No published empirical weights for TikTok view/like/favorite/share as interest evidence were found. TikTok's internal weighting is not public.
- Whether 2026 exports include "Share History" and like timestamps for all regions was not confirmed; another researcher may cover export details.

---

## Q4. A shared global "niche map" vs per-user clustering; "people with your exact niche mix"; privacy

### Takeaway
A global atlas is the better long-term design: consistent names, cross-user comparability, amortized LLM and embedding cost, and a "people like you" feature. The proven pattern is SimClusters-style communities built from a creator co-engagement graph, labeled once with a Clio/TnT-LLM-style process, with each user represented as a sparse vector over communities. It needs Clio-style aggregation thresholds, opt-in consent and care around re-identification. Sparse consumption histories are highly identifying, and donated-data populations are biased.

### Cited Findings
- SimClusters shows a production global community layer. It detects overlapping communities on a producer–producer similarity graph, then represents users and content as sparse, interpretable community vectors at billions-of-users scale. — [X help: SimClusters](https://help.x.com/en/resources/recommender-systems/communities-recommendations); [KDD 2020 record](https://dblp.uni-trier.de/rec/conf/kdd/SatuluriWZQWDTJ20.html)
- Clio's privacy design aggregates and anonymizes, and exposes only higher-level clusters to human analysts. — [Anthropic Clio](https://www.anthropic.com/news/clio); [Clio arXiv](https://arxiv.org/abs/2412.13678)
- Sparse behavioral records are highly re-identifiable:
  - Narayanan & Shmatikov de-anonymized Netflix Prize records. With about 8 movie ratings (2 may be wrong) and dates within ±14 days, 99% of records were uniquely identified. — [Robust De-anonymization of Large Sparse Datasets](https://arxiv.org/abs/cs/0610105) (background, not re-fetched)
  - De Montjoye et al. found that 4 spatio-temporal points uniquely identify 95% of individuals in mobility data. — [Unique in the Crowd](https://www.nature.com/articles/srep01376) (background, not re-fetched)
- Data-donation populations are biased. A 2025 cross-platform study found self-reported political leaning predicted donation, with right-leaning respondents less likely to donate YouTube, Instagram and TikTok data, plus some age and gender non-response bias (TikTok showed no gender, age or education bias in that sample). — [Communication Methods & Measures, 2025](https://doi.org/10.1080/19312458.2025.2605946); [Much et al.](https://melinamuch.com/assets/who_donates_data_ideology_mem.pdf)
- Under EU law, the CJEU (C-184/20, Aug 1, 2022) held that data which can reveal a special category (e.g., sexual orientation) "by an intellectual operation involving comparison or deduction" is itself special-category data under GDPR Art. 9, regardless of intent. A global atlas whose communities proxy ethnicity, religion, sexuality, health or politics therefore processes Art. 9 data. — [Inside Privacy (Covington)](https://www.insideprivacy.com/eu-data-protection/special-category-data-by-inference-cjeu-significantly-expands-the-scope-of-article-9-gdpr/); [IAPP](https://iapp.org/news/a/cjeu-rules-on-interpretation-of-eu-gdpr-special-categories-of-data)

### Inferences
- **Hybrid architecture:**
  1. **Global atlas (server, opt-in contributors only).** Build from the deduplicated set of video IDs, creators and sounds across consenting users. The core graph is creator–creator similarity from co-likes, as in SimClusters. Overlay video-facet embeddings. Run Leiden at several resolutions to get roughly 5k–50k micro-communities, then tens of mid-level and about 20 top-level "continents".
  2. **Label once** with an LLM using a Clio/TnT-LLM pipeline. Version the taxonomy.
  3. **Ship the atlas to clients** as community centroids, creator→community maps and labels. Personal histories are placed on the map *locally*, so raw histories never leave the device.
  4. **Personal residual clustering:** items far from any global community are clustered per user to find truly idiosyncratic niches.
- **"People with your exact niche mix":**
  - Represent each user as an L1-normalized sparse vector over communities and compare with cosine or Jensen–Shannon similarity.
  - Show only aggregate statements such as "your mix is closest to 0.3% of users" or "people who share your top-3 niches also love X".
  - Allow mutual-opt-in matching only, never browsing other users' vectors.
- **Privacy controls:**
  - Show or label a community only if it has at least k distinct contributors (e.g., k ≥ 50–100).
  - Add differential-privacy noise to any published community statistics.
  - Never store raw event histories server-side for atlas building; store only creator-level co-engagement counts with per-user contribution caps.
  - Exclude or gate communities flagged by the LLM as sensitive (Art. 9 proxies) from social comparison features.
  - Treat a user's community vector as personal data that can re-identify them, and do not publish it.
- Expect the atlas to under-represent groups less willing to donate data, which also skews niche names toward contributors' culture.

### Gaps
- No public example was found of a consumer app building a cross-user TikTok "community atlas" from data exports; this would be novel.
- SimClusters' community count and producer scale were not verified this session. I recall about 145k communities over the top about 20M producers from Twitter's open-sourced repo, unverified.
- US state-law treatment of *inferred* sensitive data (e.g., CO/CT/VA/CA "sensitive data" definitions) was not researched; another researcher may cover this.

---

## Q5. LLM labeling: prompts for culturally fluent names, descriptions, related niches, "why you're here"; evaluation; model choice and cost

### Takeaway
Label each niche with a **contrastive, evidence-grounded prompt**. Give the model about 20–40 representative items (medoids plus diverse samples), the c-TF-IDF keywords, top creators and sounds, and the names of the 3–5 nearest sibling niches. Ask for structured JSON with a short culturally fluent name, a description, inclusion criteria (LLooM), related niches, a "why you're here" explanation tied to the user's engagement stats, and a confidence. Validate with intrusion tests and in-app "is this you?" feedback. Cost is trivial: a full 20k-video profile with about 150 niches costs about $0.10 with Claude Haiku 5.5 and about $1.50 with Claude Sonnet 5.5, before batch discounts.

### Cited Findings
- **Anthropic prices** (Claude API, per 1M tokens, Claude API skill model table cached 2026-11-03):
  - Claude Haiku 5.5 (`claude-haiku-5-5`): $0.10 in / $0.50 out for prompts up to 100K tokens; $0.50 / $2.50 beyond.
  - Claude Sonnet 5.5 (`claude-sonnet-5-5`): $2 / $10.
  - Claude Opus 5.5 (`claude-opus-5-5`): $4 / $20.
  - Claude Fable 5.2: $8 / $40.
  - Message Batches run asynchronously at 50% cost.
  - Sources: [Anthropic pricing docs](https://platform.claude.com/docs/en/about-claude/pricing). Third-party corroboration of Haiku 5.5 at $0.10/$0.50 with cached input $0.01, and batch halving list price: [morphllm LLM API pricing (Nov 2026)](https://www.morphllm.com/llm-api); [getnadir pricing comparison](https://getnadir.com/blog/llm-api-pricing-june-2026-complete-comparison/)
- **Other vendors (aggregators only):** OpenAI's cheap tier "GPT-6 Luna" is listed at $0.10/$0.50, with flagship GPT-6 Astra at $10/$50. "Gemini 3.8 Flash" is listed at $0.75/$3.75. Gemini Pro-tier pricing is inconsistent across aggregators ($2/$10–12, or $4/$20 from Dec 1, 2026). One aggregator calls Haiku 5.5, GPT-6 Luna and "Muse Ember" a three-way tie for cheapest at $0.10/$0.50 (Nov 27, 2026). — [morphllm](https://www.morphllm.com/llm-api); [getnadir](https://getnadir.com/blog/llm-api-pricing-june-2026-complete-comparison/); [benchlm](https://benchlm.ai/llm-pricing) (aggregators; OpenAI and Google figures not verified on official pages)
- LLooM's concept format (name + explicit inclusion criteria + representative examples + 0–1 item scores) improved interpretability and coverage over topic-model keywords. — [LLooM](https://arxiv.org/abs/2404.12259v1)
- TnT-LLM's iterative "generate → refine taxonomy" prompting produced more accurate and relevant taxonomies than baselines. — [TnT-LLM](https://www.microsoft.com/en-us/research/publication/tnt-llm-text-mining-at-scale-with-large-language-models/)
- Clio has Claude generate cluster names and summaries and builds parent levels by prompting over groups of child clusters. — [Clio](https://arxiv.org/abs/2412.13678); [Simon Willison summary](https://simonwillison.net/2024/Dec/12/clio/)
- BERTopic natively supports LLM representation models for topic labels, e.g. gpt-4o-mini in the README example. — [BERTopic README](https://github.com/maartengr/bertopic)
- **Human evaluation of topics:**
  - The "word intrusion" and "topic intrusion" tests (Chang et al., NeurIPS 2009) showed that standard likelihood metrics can anti-correlate with human interpretability. — [Reading Tea Leaves](https://proceedings.neurips.cc/paper/2009/hash/f92586a25bb3145facd64ab20fd554ff-Abstract.html) (background, not re-fetched)
  - LLM raters can approximate human topic-coherence judgments. — [Stammbach et al., EMNLP 2023, arXiv 2305.12152](https://arxiv.org/abs/2305.12152) (background, not re-fetched)
- In-browser LLM options: WebLLM decodes about 90 tok/s with a 4-bit 3B model on an Apple M3 and about 41 tok/s with Llama-3.1-8B (about 71% of native MLC). Custom models require MLC compilation. — [WebLLM paper](https://arxiv.org/abs/2412.15803); [MLC blog](https://blog.mlc.ai/2024/06/13/webllm-a-high-performance-in-browser-llm-inference-engine)

### Inferences
- **Prompt pattern (per niche), structured output:**
  - **Inputs:**
    - (a) 25 representative items: 10 nearest the centroid, 10 diverse via max-marginal-relevance and 5 most-engaged (liked or favorited), each as a compact line of caption | tags | creator | sound.
    - (b) Top 15 c-TF-IDF terms.
    - (c) Top creators and sounds with counts.
    - (d) Names and one-line summaries of the 3–5 nearest niches, so the model names *what distinguishes this one*.
    - (e) Engagement stats: views, like-rate vs the user's baseline, first and last seen, trend.
  - **Instructions:**
    - "Name it the way people inside this community would, 2–5 words, using platform-native vernacular (e.g., '-Tok', 'girlie', 'core', 'lore', 'POV'). Prefer specific over generic: not 'Comedy' but 'Corporate girlie humor'."
    - "Avoid naming protected attributes of the viewer; describe the content, not the person."
    - Return: `name`, `alt_names[3]`, `one_liner`, `description (2–3 sentences)`, `inclusion_criteria`, `exemplar_ids[3]`, `related_niches[3–5]` (existing or plausible adjacent niches), `why_youre_here` (grounded in stats: e.g., "You liked 41% of these vs your 6% average, and it surged in March"), `parent_world`, `sensitivity_flags[]` and `confidence 0–1` with reason.
  - **Two-pass refinement (TnT-LLM style):** after naming all niches, send the full list back in one call to deduplicate, sharpen near-duplicates contrastively and build the 2–3-level hierarchy.
- **Deep analyses** ("inferred tastes": music, games, sports, food, humor style, aesthetic, life stage, locale) work better as a **second-stage LLM pass over niche cards plus top creators, sounds and search terms** than as clustering. Ask for each claim with cited evidence (niche IDs and exemplar videos) and a confidence. Music taste can come from sound titles and artists aggregated across liked videos. Locale signals come from language of captions, local creators, place names and regional slang.
- **Cost for a 20k-video user** (my arithmetic, Anthropic list prices):
  - Per-video facet extraction (optional), about 300 in / 40 out tokens: 6M in + 0.8M out. Haiku 5.5 costs **about $1.00, or $0.50 on batch**. Sonnet 5.5 costs about $20, so Sonnet is not worth it here.
  - Niche labeling for 150 niches × (about 3.5k in + 0.4k out) ≈ 0.53M in + 0.06M out. Haiku 5.5 ≈ **$0.08**, Sonnet 5.5 ≈ **$1.65**, Opus 5.5 ≈ **$3.30**.
  - Hierarchy refinement pass plus deep-profile pass: about 40k in + 6k out. Sonnet 5.5 ≈ **$0.14**.
  - **Recommendation:** Haiku 5.5 for facets and first-pass names; Sonnet 5.5 or Opus 5.5 for the user-facing refinement and deep-analysis passes, where cultural fluency matters most. Total about $0.25–2 per user.
- **Local or offline option:** a 3B–8B model via WebLLM can produce acceptable names, but cultural fluency with fast-moving TikTok slang will likely be noticeably weaker than frontier models. Use local models for privacy mode and offer a cloud "enhance names" opt-in.
- **Evaluation protocol:**
  1. **Item intrusion:** show 5 videos from a niche plus 1 from a sibling; raters or an LLM judge pick the intruder. Target at least 80% detection.
  2. **Label intrusion / matching:** given 5 videos and 4 candidate names (1 true, 3 sibling names), pick the right one.
  3. **Specificity rating** on a 1–5 Likert scale ("would someone in this community recognize this name?"). Use a panel that includes community insiders, which matters for cultural or ethnic niches.
  4. **In-app thumbs up/down/rename per niche card:** the best long-run signal. Track the rename rate.
  5. **Stability:** names persist across re-runs.
  6. **Hallucination check:** every "why you're here" number must come from computed stats passed into the prompt, never generated by the model.

### Gaps
- No published benchmark exists for *culturally fluent* naming of social-media micro-communities. Quality must be established through the app's own evals.
- OpenAI and Google November 2026 model names and prices could not be verified on official pages.

---

## Q6. Inferring latent attributes (location, ethnicity/culture, age, gender, sexuality, politics) from consumption: accuracy, presentation, opt-in

### Takeaway
Research consistently shows that consumption footprints predict many attributes well above chance. Kosinski 2013 is the canonical result, with AUCs of 0.75–0.95 from Facebook likes. Modern LLMs can infer personal attributes from text at near-human or better accuracy. But the headline numbers are *pairwise AUCs on curated binary samples*, not population accuracy. No peer-reviewed study was found that predicts demographics specifically from TikTok or YouTube watch histories. Present such inferences as "what an algorithm *could* infer", with evidence, ranges and uncertainty. Keep sensitive categories off by default, local-only and opt-in, especially since EU law treats such inferences as special-category data.

### Cited Findings
- **Kosinski, Stillwell & Graepel (PNAS 2013):** 58,466 US volunteers via myPersonality. Likes were reduced with SVD and fed to linear or logistic regression. The model "correctly discriminates between homosexual and heterosexual men in 88% of cases, African Americans and Caucasian Americans in 95% of cases, and between Democrat and Republican in 85% of cases". Openness was predicted close to test–retest reliability of a personality test. — [PubMed 23479631](https://pubmed.ncbi.nlm.nih.gov/23479631/); [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3625324)
  - Lesbian vs heterosexual women was lower (75%). Gender is reported at about 93% in secondary summaries. — [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3625324); [UBC course wiki summary](https://wiki.ubc.ca/Course:LIBR559A/Kosinski,_M._(2013))
  - Caveats: sexual orientation came from the profile "Interested in" field, not self-report, and the categories were binary. — [UBC course wiki](https://wiki.ubc.ca/Course:LIBR559A/Kosinski,_M._(2013))
  - These percentages are AUC-style pairwise discrimination (probability of ranking a random positive above a random negative), not the accuracy of labeling individuals in a population with realistic base rates. — [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3625324) (methodological reading; I recall the paper reports AUC)
- Youyou, Kosinski & Stillwell (PNAS 2015) found that computer judgments of personality from likes beat a work colleague with about 10 likes, a friend with about 70, family with about 150 and a spouse with about 300. — [PNAS 2015](https://www.pnas.org/doi/10.1073/pnas.1418680112) (background, not re-fetched)
- **App usage → demographics:**
  - Malmi & Weber (ICWSM 2016): gender 82.3% accuracy, age (18–32 vs 33+) 77.1%, household income 60.3% (10-fold CV). Gender accuracy dropped to 73.6% with less training data. — [arXiv 1603.00059](https://arxiv.org/abs/1603.00059)
  - Qin et al. 2014: gender 81.21%, multi-class age group 73.84%. — [IEEE 7043857](https://ieeexplore.ieee.org/document/7043857/)
  - A 235-user mobile-footprint study reported gender balanced accuracy of 0.862 and education 0.719. — [PubMed 37582212](https://pubmed.ncbi.nlm.nih.gov/37582212)
- **Political leaning** can be inferred from non-political content and followed accounts. — [arXiv 2208.05662](https://arxiv.org/abs/2208.05662)
- **LLM inference:**
  - LLMs inferred personal attributes (location, income, sex, etc.) from Reddit comments with about 85% top-1 accuracy (GPT-4), at a fraction of human cost and time. — [Staab et al., "Beyond Memorization", arXiv 2310.07298](https://arxiv.org/abs/2310.07298) (background, not re-fetched)
  - Web-browsing LLMs can access X profiles and infer user demographics, including political orientation. — [arXiv 2507.12372](https://arxiv.org/html/2507.12372v1)
- **TikTok-specific:**
  - In a data-donation study of about 350 users, adding demographics gave only a *marginal* gain in predicting watch behavior. This suggests content features carry most of the signal, and it also implies demographics are only weakly coupled to per-video watching. Real-world accuracy was much lower than in controlled settings. — [ACM 10.1145/3795513.3810457](https://doi.org/10.1145/3795513.3810457)
  - The CHI 2024 TikTok donation dataset had optional demographic surveys but limited demographic coverage. — [Zannettou et al. CHI 2024](https://dl.acm.org/doi/10.1145/3613904.3642433)
- **Legal:** the CJEU (C-184/20) held that information indirectly revealing special categories via deduction falls under GDPR Art. 9. Processing then needs an Art. 9(2) exception, typically explicit consent. — [Inside Privacy](https://www.insideprivacy.com/eu-data-protection/special-category-data-by-inference-cjeu-significantly-expands-the-scope-of-article-9-gdpr/); [IAPP](https://iapp.org/news/a/cjeu-rules-on-interpretation-of-eu-gdpr-special-categories-of-data)

### Inferences
- **Expected accuracy for this app (my extrapolation, not measured):**
  - Locale and language from caption language, local creators and place names: likely high, especially at country level, and lower at city level.
  - Age band ("life stage": student / early career / parent) and gender-skewed interest mixes: moderately accurate.
  - Cultural or diaspora community signals (e.g., Desi, Nigerian, Filipino, Latinx content): often strongly expressed in content and therefore inferable. They are also highly sensitive and prone to stereotyping.
  - Sexuality, religion, politics and health: possible but error-prone. Consuming content ≠ identity: allies, hate-watchers, researchers and algorithmic push all generate false positives.
  - The autoplay-heavy browsing history adds algorithmic noise that 2013 like-based studies did not have.
- **Presentation pattern: "What the algorithm might think about you"**
  - Frame the output as inference from the *content*, not as facts about the user.
  - Show each guess with (a) the evidence niches and example videos, (b) a coarse confidence band (low/medium/high) rather than a falsely precise %, (c) base-rate context, and (d) a "this is wrong" button that feeds evaluation.
  - Use ranges: age "likely 18–24 (medium)", not "21".
  - Distinguish "content you're shown" vs "content you choose" (Q3).
- **Gating:**
  - Tier 1, on by default: tastes in music, games, sports, food, humor style and aesthetic, plus coarse locale and language.
  - Tier 2, opt-in: life stage and age band, gender-skew of content.
  - Tier 3, explicit opt-in with warning, local-only computation, not stored or shared, and excluded from social comparison and the global atlas: ethnicity/cultural background, religion, sexual orientation, politics, health.
  - For Tier 3, consider showing "TikTok's algorithm may associate you with communities X, Y" rather than "you are X".
- **Validation:** accuracy claims require ground truth. Run an opt-in survey (age band, country, self-described communities), report AUC *and* calibration (reliability diagrams) per attribute, and audit error rates across demographic groups. Never claim research-paper accuracy numbers transfer to this app.

### Gaps
- No peer-reviewed study was found that predicts demographics or sensitive traits from **TikTok or YouTube watch or like histories** specifically. This is a clear literature gap, and accuracy for this app is unknown until measured.
- Exact Kosinski AUCs for religion, relationship status, substance use, age correlation and the "<5% of gay users liked explicitly gay pages" detail were not verified this session (recalled only). Check the PMC full text before quoting.
- Accuracy of LLM-based inference from *video-consumption summaries* (as opposed to user-authored text) was not found.

---

## Q7. System architecture: local-first vs server, pipeline, visualizations, storage, cost and latency for a 20k-video history

### Takeaway
Use a **local-first hybrid**. Parse, dedupe, store, cluster and visualize in the browser (DuckDB-WASM or IndexedDB, Transformers.js/WebGPU embeddings with a small model, JS or WASM clustering). Send only video IDs or links to a server for **metadata enrichment** (the unavoidable network step) and optionally caption text to a cloud LLM for naming. Present that as an explicit opt-in. A text-only server pipeline for 20k videos costs about **$0.25–3** and takes about **5–15 minutes**, dominated by metadata enrichment. Adding transcription adds about $25–80 and download time. Per-user video embeddings ($400–2,000 per 20k) are not viable without a global cache.

### Cited Findings
- Transformers.js enables WebGPU by setting `device: 'webgpu'` (ONNX Runtime Web backend). The v3 docs describe this, and main-branch docs require a source install. — [Transformers.js WebGPU guide](https://huggingface.co/docs/transformers.js/guides/webgpu)
- Community benchmark (2024, Chrome 122) for all-MiniLM-L6-v2 at sequence length 512: batch 1 took 45.7 ms on WebGPU vs 507 ms on WASM; batch 32 took 579 ms on WebGPU vs 16.4 s on WASM. Results vary widely by hardware. — [Xenova WebGPU embedding benchmark](https://huggingface.co/spaces/Xenova/webgpu-embedding-benchmark/discussions/1)
- WebLLM runs quantized LLMs in-browser via WebGPU at about 71–80% of native speed (Llama-3.1-8B 41 tok/s, Phi-3.5-mini 71 tok/s on M3 Max) and needs a WebGPU browser (Chrome 113+). — [WebLLM paper](https://arxiv.org/abs/2412.15803); [MLC blog](https://blog.mlc.ai/2024/06/13/webllm-a-high-performance-in-browser-llm-inference-engine)
- Harrier-OSS-v1-270m (Gemma 3 base, 640-d) and Qwen3-Embedding-0.6B (1024-d, MRL down to 32) are the smallest current high-quality open embedders and the natural in-browser candidates. — [HF Harrier 270m](https://huggingface.co/microsoft/harrier-oss-v1-270m); [Qwen3 Embedding blog](https://qwenlm.github.io/blog/qwen3-embedding)
- Storage options:
  - DuckDB's VSS extension adds HNSW indexes for vector similarity, and DuckDB runs in-browser via WASM. — [DuckDB VSS docs](https://duckdb.org/docs/extensions/vss.html) (background, not re-fetched)
  - LanceDB is an embedded, serverless vector DB. — [LanceDB docs](https://lancedb.github.io/lancedb/) (background)
  - pgvector adds HNSW and IVFFlat vector indexes to Postgres for the server-side global atlas. — [pgvector](https://github.com/pgvector/pgvector) (background)
- Visualization tooling:
  - DataMapPlot (Tutte Institute, Leland McInnes) produces labeled, publication-quality UMAP "data maps" and interactive HTML. — [datamapplot](https://github.com/TutteInstitute/datamapplot) (background)
  - Apple's Embedding Atlas is an open-source interactive embedding visualization tool. — [Embedding Atlas](https://apple.github.io/embedding-atlas/) (background)
- PinnerSage is the industry precedent for medoid-based "niche cards": each cluster is shown by a representative item plus importance. — [PinnerSage](https://arxiv.org/abs/2007.03634)

### Inferences
- **Pipeline (20k videos):**
  1. **Parse** the export JSON or TXT in the browser (Web Worker).
     - Normalize links to video IDs.
     - Merge views, likes, favorites, shares and searches into an `events` table: `video_id, type, ts`.
     - **Dedupe:** a 20k-event history may hold about 12–18k unique videos.
  2. **Enrich** with a server proxy (needed for CORS and rate limits).
     - Fetch oEmbed (caption, author, thumbnail URL) and optionally page metadata (sound title, hashtags).
     - Cache globally by video ID, keyed only by public video ID, so popular videos are fetched once across users.
     - Mark deleted or private videos as unavailable; expect a meaningful share.
     - At about 20–50 concurrent requests this takes about 5–15 minutes for 20k and is the latency bottleneck and the fragile part, since TikTok may rate-limit or change endpoints.
  3. **Optional enrich+:**
     - Thumbnails: download and embed with SigLIP 2, locally or on the server.
     - Transcripts: selective, VAD-gated, via gpt-4o-mini-transcribe or AssemblyAI, about $0.003/min.
     - Music ID: only for "original sound" audio.
  4. **Facets (optional):** Haiku-class batch, about $0.50 per 20k, with minutes to hours of batch latency. Alternatively a synchronous parallel run takes about 2–5 minutes.
  5. **Embed:**
     - Cloud: text-embedding-3-small or Voyage-4-lite cost about $0.02–0.12 per 20k and take about 1–2 minutes.
     - Browser: a MiniLM-class model is minutes on WebGPU (extrapolating from the benchmark: 20k/32 batches × about 0.6 s ≈ 6 minutes at sequence length 512). A 0.6B model is roughly 25× more compute, so likely tens of minutes to over an hour on a laptop GPU (my extrapolation, unmeasured).
  6. **Cluster:**
     - kNN graph (exact cosine on 20k × 512 dims runs in seconds).
     - Leiden at three resolutions (seconds).
     - Or UMAP + HDBSCAN (about 1–2 minutes CPU in Python; slower in JS).
     - Compute soft memberships, c-TF-IDF keywords and medoids.
  7. **Label:** about 150 niche prompts in parallel (about 1–2 minutes), then one hierarchy and refinement call, then one deep-profile call.
  8. **Persist:**
     - Local DuckDB-WASM or IndexedDB/OPFS for events, videos, embeddings (float16 or int8; 20k × 512 × 2 bytes ≈ 20 MB), niches and memberships.
     - Server holds only the public-video metadata cache and, if opted in, the global-atlas aggregates.
  9. **Visualize:**
     - (a) **"Galaxy"**: 2-D UMAP scatter with labeled niche regions (DataMapPlot or deck.gl), points sized by engagement weight and colored by super-niche.
     - (b) **Sunburst or treemap** of world → niche → micro-niche, sized by affinity.
     - (c) **Streamgraph** of weekly niche share with emerging and fading annotations.
     - (d) **Niche cards** with name, description, 3 exemplar thumbnails (medoids), top creators and sounds, "why you're here" stats, related niches, confidence and a thumbs-up/rename control.
     - (e) **"Shown vs chosen" quadrant** plotting view share vs like-rate per niche.
     - (f) **"What the algorithm might infer"** panel, gated per Q6.
- **Cost summary per 20k-video user (list prices, Nov 2026):**
  - Text-only (oEmbed + embeddings + Haiku labeling): about **$0.10–0.30**.
  - Plus Haiku facets: **+$0.50–1**.
  - Plus Sonnet or Opus 5.5 refinement and deep analysis: **+$1.5–3.5**.
  - Plus thumbnails via Gemini Embedding 2: **+about $2.3** (assumed token rate).
  - Plus selective transcription: **+$10–60**.
  - Plus full video embedding: **+$400–2,000**, not recommended.
  - The global video-ID cache makes all per-video costs sublinear in users.
- **Latency summary:** about 5–15 minutes end-to-end for text-only (dominated by enrichment); about 1–2 minutes if metadata is already cached; about 20–60+ minutes if fully local with a larger embedding model or with transcription.
- **Local-first trade-off:**
  - Browser-only gives the strongest privacy story ("your history never leaves your device"). It needs WebGPU, has weaker naming with local LLMs and still cannot enrich without network calls (though those can send only public video IDs).
  - Server mode gives better quality and speed.
  - A sensible default: local parse, cluster and store; server enrichment by public video ID; opt-in cloud LLM naming that receives only niche-level aggregates (captions of exemplar videos), never the raw timestamped history.

### Gaps
- No current (2026) Transformers.js release notes or benchmarks were found. Throughput for Harrier-270m or Qwen3-0.6B in-browser is unmeasured.
- TikTok oEmbed rate limits, availability for deleted or private videos, and ToS constraints on bulk metadata fetching were not researched here. These are the main operational risk.
- No JS-native Leiden or HDBSCAN performance numbers were gathered. Server-side Python (leidenalg, hdbscan, umap-learn) is well established, but browser implementations need validation.
- The proportion of videos in a typical export that are deleted or unavailable at enrichment time is unknown.

---

*Tooling note for the report writer: arXiv.org, modelmenu.dev and Firecrawl (out of credits) were unreachable for full-page fetches this session. Claims from those sources rely on search-result snippets, and items marked "background, not re-fetched" rely on well-known published works.*
