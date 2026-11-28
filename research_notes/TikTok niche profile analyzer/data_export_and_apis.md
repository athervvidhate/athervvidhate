# TikTok user data export ("Download your data") and official APIs for reaching a user's TikTok data

Research notes compiled 2026-11-28. **How this was researched and what limits it:** this session could not reach developers.tiktok.com, support.tiktok.com, arxiv.org, homes.cs.washington.edu or pupulcorp.com (DNS or proxy blocks), and the Firecrawl credits ran out partway through. So:
- Official TikTok developer docs were read from a **committed static mirror on GitHub** (`rioanandaputra-bot/tiktok-docs`, commit `9af2799d`). The mirror's snapshot date is unknown. Mirror links are given next to the canonical developers.tiktok.com URLs.
- JSON structure was read **directly from export files committed to public GitHub repos**, both real (anonymised) and synthetic, and from open-source parsers. Only key names were inspected, never personal values.
- Facts about papers and the help centre come from WebSearch result summaries. They are flagged where I could not read the primary text.

---

## 1. How a user requests the export: app and web paths, TXT vs JSON, timing, link lifetime, size, custom selection

### Takeaway
Users request the export in-app at Profile → Settings and privacy → Account → Download your data, or on the web. They choose "All data" or "Custom" categories, and TXT or JSON. The result is a ZIP. TikTok's own API docs say a prepared archive stays downloadable for 4 days, and third-party guides report the same 4 days for the in-app download. No source confirms a date-range picker for the export, and no source gives typical file sizes.

### Cited Findings
- Mobile path: "TikTok > Profile > Settings and Privacy > Account > Download your data". Under "Select data to download", choose "all data". For format, choose JSON. The download is a zip containing `user_data_tiktok.json`. A desktop/web path also exists while logged in to tiktok.com — [MakerProducts TikTok JSON extractor](https://makerproducts.art/tiktok/)
- Older guides (c. 2023) give the path as "Settings > Account > Get my data", ask for JSON, and name the zipped file `user_data.json` — [Elazrod56/tiktok_json_analyzer README](https://github.com/Elazrod56/tiktok_json_analyzer); [zollo/tiktok-downloader README](https://github.com/zollo/tiktok-downloader). zollo also warns the file "could be quite large and I recommend not trying to open it in your text editor".
- "All data" or "Custom": under "Select data to download", users choose all data or switch to Custom and tick only the categories they want, such as profile and posts, activity, or messages. This comes from third-party guides; I could not reach the official help page — [unfollowtool guide](https://www.unfollowtool.com/blog/how-to-request-tiktok-data-export.html); [socialguardian guide](https://socialguardian.app/blog/how-to-download-tiktok-data/); [scroll-back guide](https://scroll-back.com/guides/how-to-download-your-tiktok-data)
- No date-range option: I found no source describing a date-range option in the export request. The date-range picker one guide mentions belongs to in-app Watch history or Ads Manager, not the export (WebSearch synthesis of [sociallyin](https://sociallyin.com/resources/how-to-see-tiktok-history/) and related guides).
- The official help article is https://support.tiktok.com/en/account-and-privacy/personalized-ads-and-data/requesting-your-data. It is referenced by [levon003's blog post](https://github.com/levon003/levon003.github.io/blob/HEAD/_posts/2025-01-16-tiktok-download.md), but I could not fetch it.
- TXT vs JSON: guides say both hold the same activity. JSON is a single file with a fixed shape and is better for tools. TXT is "a folder of plain text files, one for each list" — [Redact TikTok data viewer FAQ](https://redact.dev/tools/tiktok-data-viewer); [Phyllo guide](https://www.getphyllo.com/post/how-to-download-tiktok-data-see-everything-the-app-knows-about-you)
- TXT line format is `Date: ...` followed by `Link: ...`, in files such as `Favorite Videos.txt` and `Like List.txt` — [vptr-dev/keptwise importer, checked against a real export Nov 2026](https://github.com/vptr-dev/keptwise/blob/HEAD/backend/app/importers/tiktok.py)
- TXT file names a 2026 parser expects (English): `Watch History.txt`, `Like List.txt`, `Favorite Videos.txt`, `Favorite Collections.txt`, `Favorite Comments.txt`, `Favorite Places.txt`, `Favorite Effects.txt`, `Favorite HashTags.txt`, `Favorite Sounds.txt`, `Searches.txt`, `Share History.txt`, `Comments.txt`, `Posts.txt`, `Reposts.txt`, `Recently Deleted Posts.txt`, `Follower.txt`, `Following.txt`, `Login History.txt`, `Status.txt`, `Settings.txt`, `Ad Interests.txt`, `Off TikTok Activity.txt` / `Off-TikTok Activities.txt`, `Instant Form Ads Responses.txt`, `Activity Summary.txt`, `Most Recent Location Data.txt`, `Purchases.txt`, `Vouchers.txt`, `Stickers.txt`, `Donation.txt`, `Fundraiser.txt`, plus Dutch equivalents such as `Kijkgeschiedenis.txt` (watch history), `Advertentie-interesses.txt` (ad interests) and `Profielweergaven.txt` (profile views) — [D3I data-donation TikTok script, "time_last_tested": "15-06-2026"](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py)
- Processing time, from guides: "a few days"; "within 24 hours to 4 days"; and "often within seconds, sometimes a few hours". After TikTok notifies the user, the file is downloadable for 4 days — [Phyllo](https://www.getphyllo.com/post/how-to-download-tiktok-data-see-everything-the-app-knows-about-you) ("stays downloadable for 4 days after the notification, then expires"); [tuckii](https://tuckii.app/blog/tiktok-watch-history)
- Official wording for the API channel: "We aim to provide data within a few seconds, minutes, or hours, depending on the data requested… Data will be available to download for four days after it's been prepared." — [TikTok Data Portability API Get Started (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md) / [canonical](https://developers.tiktok.com/doc/data-portability-api-get-started)
- Some guides disagree on whether the export can be requested from the desktop site — WebSearch synthesis of [takeoutday.org](https://takeoutday.org/guides/how-to-export-tiktok-data) and [windowsdispatch](https://www.windowsdispatch.com/download-tiktok-video-watch-history/)

### Inferences
- Expect "All data" to be the reliable choice. Ad interests may appear only in full-data requests: one guide said so, but I could not verify it ([WebSearch synthesis; scrolldecoded/ttwrapper guides](https://www.scrolldecoded.com/blog/tiktok-data-export-guide/)). The upload UI should tell users to choose JSON and "All data".
- The app should accept the ZIP directly as well as the bare JSON, and handle both file names.

### Gaps
- The official help-centre text could not be fetched, so the exact official processing time, any re-request cooldown, and whether "Custom" exposes per-category or date-range filters are unconfirmed.
- No source gives typical export sizes in MB or entries. Size scales with watch history and DMs.

---

## 2. Full structure of the JSON export: top-level sections, keys and version history

### Takeaway
The JSON is one nested object: section → category → a single "...List" key → an array of flat records, usually `{"Date": "YYYY-MM-DD HH:MM:SS", "Link"/"UserName"/...}`. The schema has changed several times:
- File name: `user_data.json` became `user_data_tiktok.json`.
- Link field: `VideoLink` became `Link`.
- Like list: became lowercase `date`/`link`.
- Top level: `"Activity"` became `"Your Activity"`, and more recently parts moved to `"Likes and Favorites"` and `"Profile And Settings"`.
- Watch history: `"Video Browsing History"` became `"Watch History"`, and `"Search History"` became `"Searches"`.

TikTok says it does not guarantee the layout, so parsers must be tolerant of all of these.

### Cited Findings

**Official field-level description (no JSON key names).** TikTok's Data Portability "Data Types" page lists the full archive by Folder → Category → Fields:
- **Profile** → Profile Information (Username, Email, Telephone, Date of birth, Likes, Bio, Profile photo/video, Linked third-party platform name/photo/account name/description).
- **App Settings** → Settings (Allow Others to find me, Private Account, Personalized Ads, Who can comment/view liked videos/Duet/DM/Stitch, Allow downloads, Filter Comments, Ads Based on Data Received from Partners, Ads From Third-party Ad Networks, "Content preferences: Interests, Video languages, Filter Video Keywords in For You feeds, Filter Video Keywords in Following feeds", Push notification settings, Language) and Block List.
- **Posts** → Posts (Date, Video Link, Title, Who can view, Allow comments/stitches/duets/stickers/sharing to story, Content disclosure, AI-generated content, Location, Sound).
- **Comments** (Date, Comment content).
- **Direct Messages** → Chat History (Date, From, Content).
- **Activity**: Favorite Effects, Favorite Hashtags, Favorite Sounds, Favorite Videos, Purchase History, Gifts, Hashtag, Like List, Following List, Follower List, Browsing History (Date, Video landing page link), Login History (Date, IP, Device Model, Device System, Network Type, Carrier), Status (Screen Resolution, App Version, IDFA, GAID, Android ID, IDFV, WebID), Share History (Date, Shared Content, Link, Method), Search History (Date, Search Term), Most Recent Location Data ("Not available in most countries, file may be missing or empty").
- **Ads and data** → Off-TikTok Activity (Date, Source, Event) and Ad Interests (Ad Interest Categories).
- **TikTok Shopping**: product browsing, cart, vouchers, orders, reviews, returns/refunds, payment info, saved addresses, customer support, disputes, shop communications.
- **TikTok LIVE**: Go LIVE history and settings, Watch LIVE history and settings.
- **POI Review**, **Income+ Wallet**.

The page adds: "Not all features are available in all regions. If a feature isn't live for a user, or a user doesn't have data, then the relevant file may be empty or missing from the archive." — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md) / [canonical](https://developers.tiktok.com/doc/data-portability-data-types)
- "TikTok doesn't publish the exact layout of the file you download, and it has shifted over the years. You may find favorites under **Activity**, **Your Activity**, or **Likes and Favorites**." — [Stashr](https://stashr.me/blog/export-tiktok-data)

**Version A: early `user_data.json` (c. 2021–2022).** Source: C# model in [tmk907/MyTikTokBackup UserData.cs](https://github.com/tmk907/MyTikTokBackup/blob/HEAD/MyTikTokBackup.Core/TikTok/UserData/UserData.cs), corroborated by an anonymised 2022 sample at [hestiaAI/data-catalog user_data.json](https://github.com/hestiaAI/data-catalog/blob/HEAD/entity-specific/Social/TikTok/inputs/user_data.json).
- Top-level keys: `"Activity"`, `"Ads and data"`, `"App Settings"`, `"Comment"`, `"Direct Messages"`, `"Profile"`, `"Video"`. The 2022 sample adds `"Tiktok Shopping"`.
- `Activity`:
  - `"Video Browsing History"`→`"VideoList"`: [{`"Date"`, `"VideoLink"`}]
  - `"Like List"`→`"ItemFavoriteList"`: [{`"Date"`, `"VideoLink"`}]
  - `"Favorite Videos"`→`"FavoriteVideoList"`: [{`"Date"`, `"Link"`}]
  - `"Favorite Sounds"`→`"FavoriteSoundList"`
  - `"Favorite Hashtags"`→`"FavoriteHashtagList"`
  - `"Favorite Effects"`→`"FavoriteEffectsList"`: [{`"Date"`, `"EffectLink"`}]
  - `"Follower List"`→`"FansList"`: [{`"Date"`, `"UserName"`}]
  - `"Following List"`→`"Following"`: [{`"Date"`, `"UserName"`}]
  - `"Search History"`→`"SearchList"`: [{`"Date"`, `"SearchTerm"`}]
  - `"Share History"`→`"ShareHistoryList"`: [{`"Date"`, `"SharedContent"`, `"Link"`, `"Method"`}]
  - `"Login History"`→`"LoginHistoryList"`: [{`"Date"`, `"IP"`, `"DeviceModel"`, `"DeviceSystem"`, `"NetworkType"`, `"Carrier"`}]
  - `"Status"`→`"Status List"`: [{`"Resolution"`, `"App Version"`, `"IDFA"`, `"GAID"`, `"Android ID"`, `"IDFV"`, `"Web ID"`}]
  - `"Hashtag"`, `"Purchase History"`
- `"Ads and data"`:
  - `"Ad Interests"`→`"AdInterestCategories"`
  - `"Ads Based On Data Received From Partners"`→`"DataPartnerList"`, `"AdvertiserList"`
  - `"Usage Data From Third-Party Apps And Websites"`
- `"App Settings"`: `"Block"`→`"BlockList"` and `"Settings"`→`"SettingsMap"`.
- `"Comment"`→`"Comments"`→`"CommentsList"`: [{`"Date"`, `"Comment"`}]
- `"Direct Messages"`→`"Chat History"`→`"ChatHistory"`→{`"Chat History with <username>:"`: [{`"Date"`, `"From"`, `"Content"`}]}
- `"Profile"`→`"Profile Information"`→`"ProfileMap"`: {`"PlatformInfo"`, `"bioDescription"`, `"birthDate"`, `"emailAddress"`, `"likesReceived"`, `"profilePhoto"`, `"profileVideo"`, `"telephoneNumber"`, `"userName"`}
- `"Video"`→`"Videos"`→`"VideoList"`: [{`"Date"`, `"Likes"`, `"Link"`}] — the structure zollo documents in [tiktok-downloader](https://github.com/zollo/tiktok-downloader).

**Version B: `user_data_tiktok.json` with top-level "Activity" (observed in a file with entries up to 2024-12-08).** Source: [geekbrownbear/ytdlp4tt user_data_tiktok.json](https://github.com/geekbrownbear/ytdlp4tt/blob/HEAD/user_data_tiktok.json). Its search term is the placeholder "term1", so it was edited.
- Same `"Activity"` sub-keys as Version A, but `"Video Browsing History"`→`"VideoList"` and `"Like List"`→`"ItemFavoriteList"` now use `{"Date", "Link"}`, with `Link` like `https://www.tiktokv.com/share/video/<19-digit id>/`.
- Favourite sounds and hashtags link to `https://m.tiktok.com/h5/share/music/<id>.html` and `.../share/tag/<id>.html`.
- Comments use lowercase keys: `{"date", "comment", "photo", "url"}`.
- New top-level keys: `"Income Plus Wallet Transactions"`, `"Poi Review"`, `"Tiktok Live"` (`"Go Live History"`→`"GoLiveList"`, `"Go Live Settings"`, `"Watch Live History"`→`"WatchLiveMap"`, `"Watch Live Settings"`), `"Tiktok Shopping"` (e.g. `"Product Browsing History"`→`"ProductBrowsingHistories"`, `"Order History"`→`"OrderHistories"`).
- `"Ads and data"` now has `"Ad Interests"`, `"Instant Form Ads Responses"`→`"ResponsesList"` and `"Off TikTok Activity"`.
- `"Video"`→`"Videos"`→`"VideoList"` and `"RecentlyDeletedPosts"`→`"PostList"`.
- Many category objects carry the metadata keys `"App": <int>` and `"IsFastLane": <bool>`.
- **Empty lists are `null`, not `[]`.**
- In Jan 2025 levon003 read likes as `user_data["Activity"]["Like List"]["ItemFavoriteList"]` and each item as `like["link"]` (lowercase) from `user_data_tiktok.json` — [levon003 blog](https://github.com/levon003/levon003.github.io/blob/HEAD/_posts/2025-01-16-tiktok-download.md)

**Version C: `user_data_tiktok.json` with top-level "Your Activity" (observed Dec 2024 and in an EU export from July 2025).** Sources: [Sbell-ppd/TikTokMiniGamesPrivacy user_data_tiktok.json](https://github.com/Sbell-ppd/TikTokMiniGamesPrivacy/blob/HEAD/user_data_tiktok.json) (entries dated 2024-12-15) and [AdrianBindas/digital-methods-algorithmic-mirror sanne_gdpr.json](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json). The second is a sock-puppet account from a KInIT DSA audit project in the EU, with entries dated 2025-07-01 ([project README](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror)).
- Top-level keys: `"Ads and data"`, `"App Settings"`, `"Comment"`, `"Direct Message"` (singular), `"Income Plus Wallet Transactions"`, `"Location Review"`, `"Post"`, `"Profile"`, `"TikTok Shop"`, `"Tiktok Live"`, `"Your Activity"`.
- `"Your Activity"`:
  - `"Watch History"`→`"VideoList"`: [{`"Date"`, `"Link"`}]
  - `"Like List"`→`"ItemFavoriteList"`: [{`"date"`, `"link"`}] (lowercase)
  - `"Favorite Videos"`→`"FavoriteVideoList"`: [{`"Date"`, `"Link"`}]
  - `"Favorite Effects"`, `"Favorite Hashtags"`, `"Favorite Sounds"`
  - `"Follower"`→`"FansList"` and `"Following"`→`"Following"`
  - `"Hashtag"`→`"HashtagList"`
  - `"Login History"`→`"LoginHistoryList"`
  - `"Purchases"`→`"SendGifts"`/`"BuyGifts"`
  - `"Searches"`→`"SearchList"`: [{`"Date"`, `"SearchTerm"`}]
  - `"Share History"`→`"ShareHistoryList"`
  - `"Status"`→`"Status List"`
  - July 2025 EU file only: `"Activity Summary"`→`"ActivitySummaryMap"` and `"Most Recent Location Data"`→`"LocationData"`: {`"Date"`, `"GpsData"`, `"LastRegion"`} (all "N/A" in that file).
- `"Post"`: `"Posts"`→`"VideoList"` and `"Recently Deleted Posts"`→`"PostList"`.
- `"Profile"`:
  - `"Profile Info"`→`"ProfileMap"`, which gains `"inferredGender"` in the July 2025 EU file
  - `"AI-Moji"`→`"AIMojiList"`
  - `"Autofill"`: {`"PhoneNumber"`, `"Email"`, `"FirstName"`, `"LastName"`, `"Address"`, `"ZipCode"`, `"Unit"`, `"City"`, `"State"`, `"Country"`}
- `"Ads and data"`: `"Ad Interests"`→`"AdInterestCategories"`, `"Instant Form Ads Responses"`→`"ResponsesList"`, and `"Off TikTok Activity"`→`"OffTikTokActivityDataList"`.
- `"App Settings"`: `"Block List"`→`"BlockList"` and `"Settings"`→`"SettingsMap"`. SettingsMap keys include `"Allow DownLoad"`, `"Allow Others to Find Me"`, `"App Language"`, `"Content Preferences"` {`"Keyword filters for videos in Following feed"`, `"Keyword filters for videos in For You feed"`, `"Video Languages Preferences"`}, `"Family Content Preferences"`, `"Filter Comments"`, `"Interests"`, `"Private Account"`, `"Push Notification"`, `"Suggest your account to …"` (3 keys), `"Web Language"`, `"Who Can Duet With Me"`, `"Who Can Post Comments"`, `"Who Can Send Me Message"`, `"Who Can Stitch with your videos"`, `"Who Can View Videos I Liked"`.
- `"Direct Message"`→`"Direct Messages"`→`"ChatHistory"`.
- `"Location Review"`→`"Location Reviews"`→`"ReviewsList"`.
- `"TikTok Shop"`: `"Communication With Shops"`, `"Product Reviews"`, etc.

**Version D: 2025–2026 regrouping into "Likes and Favorites" and "Profile And Settings".** This comes from parsers, not from a full raw file.
- [creator-dna parser.ts](https://github.com/nalediym/creator-dna/blob/HEAD/packages/core/src/parser.ts) documents these paths, with a sample date "2025-10-05 23:06:58":
  - Watch: `data["Your Activity"]["Watch History"]["VideoList"]`
  - Likes: `data["Likes and Favorites"]["Like List"]["ItemFavoriteList"]`, with code falling back from `link`/`date` to `Link`/`Date`
  - Favorites: `data["Likes and Favorites"]["Favorite Videos"]["FavoriteVideoList"]`
  - Searches: `data["Your Activity"]["Searches"]["SearchList"]`
  - Shares: `data["Your Activity"]["Share History"]["ShareHistoryList"]`
  - Following: `data["Profile And Settings"]["Following"]["Following"]`
- [keptwise importer](https://github.com/vptr-dev/keptwise/blob/HEAD/backend/app/importers/tiktok.py) ("checked against the user's real export, Nov 2026") says:
  - `user_data_tiktok.json` (older exports: `user_data.json`) holds "Likes and Favorites" (older exports: "Activity") → "Favorite Videos" → "FavoriteVideoList": [{"Date": "2026-11-10 19:43:17", "Link": "https://www.tiktokv.com/share/video/<id>/"}]. "Dates are UTC."
  - "Favorite Collection" → "FavoriteCollectionList": [{"Date": ..., "FavoriteCollection": "Gym"}] "lists the names only. TikTok doesn't say which videos are in which collection".
  - "Empty lists may be null instead of []."
- [danfox127-dotcom/TikTokAnalyzer parser](https://github.com/danfox127-dotcom/TikTokAnalyzer/blob/HEAD/parsers/tiktok.py) uses fallback chains, including:
  - `"Profile And Settings"`→`"Profile Info"`→`"ProfileMap"`
  - `"Profile And Settings"`→`"Settings"`→`"SettingsMap"`
  - `"Profile And Settings"`→`"Block List"`/`"Follower"`/`"Following"`
  - `"Your Activity"`→`"Ad Interests"`→`"AdInterestCategories"`
  - `"Likes and Favorites"`→`"Favorite Collection(s)"`→`"FavoriteCollectionList"`
  - `"Your Activity"`/`"Profile And Settings"`/`"Activity"`→`"Off TikTok Activity"`→`"OffTikTokActivityDataList"`
  - `"Direct Message"`→`"Direct Messages"`→`"ChatHistory"`
  - It accepts dates as `%Y-%m-%d %H:%M:%S`, `%Y-%m-%dT%H:%M:%S`, `%Y-%m-%dT%H:%M:%S.%f` or `%Y-%m-%d`.
- [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py) (tested 15-06-2026, English and Dutch) tries these alternatives:
  - `["Activity","Your Activity"]` → `["Video Browsing History","Watch History"]` → `"VideoList"`
  - `(["Activity","Your Activity"]|"Likes and Favorites")` → `"Like List"`→`"ItemFavoriteList"` and `"Favorite Videos"`→`"FavoriteVideoList"`
  - `(["Activity","Your Activity"] → "Follower List"|"Profile And Settings" → "Follower")` → `"FansList"`
  - `["Search History","Searches"]` → `"SearchList"`
  - `"Profile And Settings"`→`"Off TikTok Activity"`→`"OffTikTokActivityDataList"`
  - `"Comment"`→`"Comments"`→`"CommentsList"`, with items read from `Comment`, `Photo` and `Url`/`Link`/`originalPostUrl`
- **Localisation:** D3I also reads Dutch item keys such as `"Datum"`, `"Zoekterm"`, `"Gebruikersnaam"`, `"Gedeelde inhoud"` and `"Methode"`. Exports from a non-English app can therefore carry translated keys and file names — [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py)
- Newer categories appear only in D3I's 2026 TXT-name list: Favorite Collections, Favorite Comments, Favorite Places, favourite playlists (`Favoriete afspeellijsten`), favourite movies/TV (`Favoriete films en tv-programma's`), Reposts, profile views (`Profielweergaven`), group chats (`Groepschat`), ad-link history (`Geschiedenis van advertentielinks`), third-party information (`Informatie van derden`), coin purchase history, Fundraiser, Donation, Stickers and LIVE comments — [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py)
- Synthetic fixtures that depict the "modern" layout say outright: "TikTok does not document its JSON nesting, so the 'modern' and 'legacy' shapes are based on public write-ups and must be checked against a real export." Their zip path is `TikTok_Data_<…>/user_data_tiktok.json` — [rafaeljjd/data_donation_tiktok generate_export.py](https://github.com/rafaeljjd/data_donation_tiktok/blob/HEAD/fixtures/generate_export.py). Other synthetic "2025+ layout" samples: [maleaumb-lab/profile-plus-plus make_sample.py](https://github.com/maleaumb-lab/profile-plus-plus/blob/HEAD/samples/tiktok/make_sample.py); [achkum/Drift fixture](https://github.com/achkum/Drift/blob/HEAD/src/lib/parsers/__fixtures__/tiktok-new/user_data_tiktok.json).
- Third-party summaries of what a 2025–26 export holds: watch history, likes, favourites, searches, comments, DMs, followers/following, login history with devices and IPs, profile and settings, plus "shopping, LIVE and ad data" depending on the account — [Redact](https://redact.dev/tools/tiktok-data-viewer); [MakerProducts](https://makerproducts.art/tiktok/)
- Posts: the Data Portability API provides "a URL that your app can access to download .mp4 or .jpg files". Users' own posts appear as a list of details with a download link each, not as video files in the ZIP — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md); [Stashr](https://stashr.me/blog/export-tiktok-data)
- Unverified: Phyllo claims the export "carries your direct messages in full, and that covers conversations you already deleted in the app". I found no corroboration — [Phyllo](https://www.getphyllo.com/post/how-to-download-tiktok-data-see-everything-the-app-knows-about-you)

### Inferences
- **Parser design:** don't hard-code paths. Find leaf list keys anywhere in the tree with a case-insensitive recursive search, as keptwise does with `find_key`. The useful leaf keys are `VideoList` under a watch or browsing parent, `ItemFavoriteList`, `FavoriteVideoList`, `SearchList`, `ShareHistoryList`, `FansList`, `Following`, `CommentsList`, `OffTikTokActivityDataList`, `AdInterestCategories`, `ActivitySummaryMap` and `ProfileMap`.
  - Disambiguate `VideoList` by its parent: `"Watch History"`/`"Video Browsing History"` means watch history; `"Posts"`/`"Videos"` means the user's own posts.
  - Normalise `Date|date|TimeStamp|Datum` and `Link|link|VideoLink`.
  - Treat `null` as empty.
  - Record which variant was seen, to monitor drift.
- From the observed files, the "Activity" → "Your Activity" switch and the `VideoBrowsingHistory` → `Watch History` rename happened around Dec 2024. Two files with entries dated 2024-12-08 and 2024-12-15 show different layouts, though they may come from different app versions or regions. The "Likes and Favorites"/"Profile And Settings" regrouping appears in 2025–2026 parsers.
- The time field is a string with no timezone marker. Two independent parsers (D3I, keptwise) treat it as UTC.

### Gaps
- I did not inspect a complete, raw, unedited 2026 export showing every top-level key. Version D is reconstructed from parser code plus one parser author's note about a real Nov 2026 export.
- Exact item-level keys for newer sections (Reposts, Favorite Comments, Favorite Places, Profile Views, Group Chat, ad-link history, "third-party information") are unknown.
- I did not confirm whether US and EU exports differ in structure, beyond `inferredGender` and `Activity Summary` appearing in the one EU file inspected.

---

## 3. Watch history: what each entry holds, whether duration is included, how far back it goes, and what metadata is present

### Takeaway
Each watch-history entry is only a timestamp and a share link: `{"Date": "YYYY-MM-DD HH:MM:SS", "Link": "https://www.tiktokv.com/share/video/<id>/"}`. Older entries used `VideoLink`. There is no watch duration, completion flag, creator, caption, hashtag or sound. History appears to cover roughly the last 6 months (about 180 days). Likes appear to be capped at the most recent 6,000. The only completion signal is a lifetime aggregate count, `videosWatchedToTheEndSinceAccountRegistration`, seen in a 2025 EU export.

### Cited Findings
- Watch-history items in real files are `{"Date": "2024-12-15 18:43:41", "Link": "https://www.tiktokv.com/share/video/7424885637381131563/"}` with no other fields — [Sbell-ppd export](https://github.com/Sbell-ppd/TikTokMiniGamesPrivacy/blob/HEAD/user_data_tiktok.json); [geekbrownbear export](https://github.com/geekbrownbear/ytdlp4tt/blob/HEAD/user_data_tiktok.json); [EU July 2025 export](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json). The older 2021–22 shape was `{"Date", "VideoLink"}` — [MyTikTokBackup](https://github.com/tmk907/MyTikTokBackup/blob/HEAD/MyTikTokBackup.Core/TikTok/UserData/UserData.cs)
- TikTok's official field list for Browsing History is only "Date" and "Video landing page link" — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- D3I's codebook describes the fields: `"Date": "Watch time (UTC, YYYY-MM-DD HH:MM:SS)."` and `"Link": "URL of the watched TikTok video."` — [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py)
- Favourites and likes have the same shape. Stashr lists what's missing: "No caption", "No creator name", "No thumbnail", "No Collection names", "No video. The link points back at TikTok, and only works while the video is up." — [Stashr](https://stashr.me/blog/export-tiktok-data)
- Lifetime aggregate (EU export, July 2025): `"Your Activity"`→`"Activity Summary"`→`"ActivitySummaryMap"`: {`"note": "data may have delays of up to several days"`, `"videosCommentedOnSinceAccountRegistration"`, `"videosSharedSinceAccountRegistration"`, `"videosWatchedToTheEndSinceAccountRegistration"`} — [sanne_gdpr.json](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json). D3I reads it as "Videos watched to the end since registration" and also accepts alias keys `commentVideoCount` and `sharedVideoCount` — [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py)
- **Retention, from the GDPR study:** search summaries of Karnam, Dash, Mousavi, Bechtold, Gummadi, Mukherjee, Weber & Zannettou (2025) say "YouTube provided a lifetime history, whereas TikTok provided roughly six months, and Instagram provided only two weeks". This is a third-party summary; I could not read the PDF — [arXiv 2502.11208](https://arxiv.org/abs/2502.11208)
- Guides agree in-app Watch history covers about 180 days, though the Help Center doesn't state a number. One guide says the export's browsing-history file lists links and viewing times "for the past 180 days" — [tuckii](https://tuckii.app/blog/tiktok-watch-history); [lightxtremevpn](https://lightxtremevpn.com/blog/en/tiktok-watch-history/). Others claim the export can reach further back — [kayatoday](https://kayatoday.com/software/how-to-see-tiktok-watch-history/); [sociallyin](https://sociallyin.com/resources/how-to-see-tiktok-history/). These conflict, and none is official.
- Redact's demo export shows "Videos watched 2,460 Apr 2, 2026 to Sep 28, 2026 … across 180 days", which fits a 180-day window (a sample, not proof) — [Redact viewer](https://redact.dev/tools/tiktok-data-viewer)
- **Like cap:** "It appears there is a hard cap of 6,000 likes in the personal data export. You'll only get your most recent 6,000 liked videos." (Edit, May 2026). The same author found that of 3,837 liked videos, only 1,915 (50.1%) were still downloadable — [levon003](https://github.com/levon003/levon003.github.io/blob/HEAD/_posts/2025-01-16-tiktok-download.md)
- Zannettou et al. (CHI 2024) used data donations from 347 users covering about 9.2 million video views, including viewing, like, search and share histories. They report a large share of videos (55%) not watched to the end and attention steady around 45% — [paper PDF](https://homes.cs.washington.edu/~franzi/pdf/zannettou-tiktok-chi24.pdf); [Semantic Scholar](https://www.semanticscholar.org/paper/Analyzing-User-Engagement-with-TikTok's-Short-Video-Zannettou-Nemes-Nemeth/ee37d6070aefed08ff3290c323cc3e22e549d25f/figure/3); [DOI listing](https://seclab.cs.georgetown.edu/bibliography/DBLP_conf/chi/ZannettouNAGGRR24.html)
- Open-source parsers estimate engagement from timestamps. TikTokAnalyzer marks a video "passive" if "It follows the previous video by < 2 seconds (autoplay artifact)" or sits in a session of 5+ videos with no likes, comments or shares, using a 30-minute session gap — [danfox127-dotcom/TikTokAnalyzer](https://github.com/danfox127-dotcom/TikTokAnalyzer/blob/HEAD/parsers/tiktok.py)
- The video ID can be parsed from the link (`/video/(\d+)`) — [creator-dna parser](https://github.com/nalediym/creator-dna/blob/HEAD/packages/core/src/parser.ts). Redact "reads each video's posting date out of its link" and reports "Typical age when watched" — [Redact](https://redact.dev/tools/tiktok-data-viewer)
- One guide claims the activity file logs every video that appeared in the feed, not only those watched to the end. This is unverified (WebSearch synthesis citing [Phyllo](https://www.getphyllo.com/post/how-to-download-tiktok-data-see-everything-the-app-knows-about-you)).

### Inferences
- Watch time per video can only be estimated, as the gap to the next entry with gaps truncated at a session break. Zannettou et al. appear to do this, but I couldn't confirm their method from the text. Treat the estimate as a heuristic; the last video in each session has no reliable duration.
- Topic or niche modelling needs separate metadata enrichment by video ID: caption, hashtags, creator, sound, duration. The export contains none of it. Options and their limits are in section 6.
- TikTok IDs are commonly understood to embed the creation Unix time in their upper 32 bits (`id >> 32`), which matches Redact deriving post dates from links. This is a widely known community observation, not confirmed here from an official source.
- Expect link rot: about 50% of liked videos were unavailable in one user's sample, so enrichment must handle deleted or private videos.

### Gaps
- No official TikTok statement of the watch-history retention window or entry cap was found. The "~6 months" comes from a paper summary and guides.
- I couldn't confirm whether the 180-day window is a rolling cutoff or an entry cap, or whether repeated views of the same video are deduplicated.
- I couldn't read the full Zannettou paper to quote how it derived watch time.

---

## 4. Ad Interests, Off-TikTok Activity, inferred demographics, and interest or topic sections

### Takeaway
The closest the export comes to TikTok's own label for a user is `"Ads and data"`→`"Ad Interests"`→`"AdInterestCategories"`. It is a single string, not an array, and was empty (`""`) in every real export inspected. Off-TikTok activity is `OffTikTokActivityDataList` with `Date`/`TimeStamp`, `Source` and `Event` per entry. One EU export carries `"inferredGender"` in `ProfileMap`. "Interests" in settings is the user-chosen content-preference field. The 2024–25 "Manage topics" sliders are not documented as part of the export.

### Cited Findings
- Official fields: "Ads and data | Off-TikTok Activity | Date, Source, Event" and "Ad Interests | Ad Interest Categories" — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- `"AdInterestCategories": ""` (empty string) in all four real or anonymised exports inspected:
  - [2022 hestiaAI sample](https://github.com/hestiaAI/data-catalog/blob/HEAD/entity-specific/Social/TikTok/inputs/user_data.json)
  - [Dec 2024 geekbrownbear](https://github.com/geekbrownbear/ytdlp4tt/blob/HEAD/user_data_tiktok.json)
  - [Dec 2024 Sbell-ppd](https://github.com/Sbell-ppd/TikTokMiniGamesPrivacy/blob/HEAD/user_data_tiktok.json)
  - [EU July 2025 sanne_gdpr](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json)
  The last two are new or test accounts, so emptiness may reflect little activity.
- Parsers read the field as `data["Ads and data"]["Ad Interests"]["AdInterestCategories"]` — [12LuA/TikTok-Statistics interests.py](https://github.com/12LuA/TikTok-Statistics/blob/HEAD/src/analyze/interests.py). TikTokAnalyzer also tries `"Your Activity"`→`"Ad Interests"` — [TikTokAnalyzer](https://github.com/danfox127-dotcom/TikTokAnalyzer/blob/HEAD/parsers/tiktok.py). Synthetic fixtures show a pipe-delimited string such as `"Food & Drink | Travel | Sports"`, but that format is not verified from a real export — [achkum/Drift fixture](https://github.com/achkum/Drift/blob/HEAD/src/lib/parsers/__fixtures__/tiktok-new/user_data_tiktok.json); [profile-plus-plus sample](https://github.com/maleaumb-lab/profile-plus-plus/blob/HEAD/samples/tiktok/make_sample.py)
- Third-party guides describe the section as "the advertising topic categories TikTok has assigned to your profile" and note it may only appear on full-data requests (unverified WebSearch synthesis; [scrolldecoded](https://www.scrolldecoded.com/blog/tiktok-data-export-guide/), [ttwrapper](https://ttwrapper.com/blog/tiktok-data-export-folders-explained)).
- The Off-TikTok container is `"Off TikTok Activity"`→`"OffTikTokActivityDataList"` (null in the real samples). D3I reads each item as `Date` (or `Datum`/`TimeStamp`), `Source` (`Bron`) and `Event` (`Evenement`), and finds the container under `"Profile And Settings"` in newer exports — [D3I script](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py). A synthetic fixture shows items like `{"TimeStamp": ..., "Source": "Demo Shoe Store", "Event": "ViewContent"}` — [Drift fixture](https://github.com/achkum/Drift/blob/HEAD/src/lib/parsers/__fixtures__/tiktok-new/user_data_tiktok.json)
- Older exports had `"Ads Based On Data Received From Partners"` {`"DataPartnerList"`, `"AdvertiserList"`} and `"Usage Data From Third-Party Apps And Websites"` — [MyTikTokBackup model](https://github.com/tmk907/MyTikTokBackup/blob/HEAD/MyTikTokBackup.Core/TikTok/UserData/UserData.cs); [hestiaAI sample](https://github.com/hestiaAI/data-catalog/blob/HEAD/entity-specific/Social/TikTok/inputs/user_data.json)
- Inferred demographics: `"Profile"`→`"Profile Info"`→`"ProfileMap"`→`"inferredGender"` appears in the EU export from July 2025, with value `"None"` for that sock-puppet account. It is absent from the Dec 2024 samples — [sanne_gdpr.json](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json)
- User-declared preferences: `SettingsMap` has `"Interests"` (empty string in samples) and `"Content Preferences"` {`"Video Languages Preferences"`, keyword filters for For You and Following}. The official docs list "Content preferences: Interests, Video languages, Filter Video Keywords in For You feeds, Filter Video Keywords in Following feeds" — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md); [Sbell-ppd export](https://github.com/Sbell-ppd/TikTokMiniGamesPrivacy/blob/HEAD/user_data_tiktok.json)
- "Manage topics": Settings → Content preferences → Manage topics offers sliders for about a dozen broad categories that only affect the For You feed. It launched in mid-2024 for US users first, and a June 2025 newsroom post describes dialling topics up or down — [TikTok Help: Manage topics](https://support.tiktok.com/en/account-and-privacy/account-privacy-settings/manage-topics); [TechCrunch 2024-08-30](https://techcrunch.com/2024/08/30/tiktoks-new-manage-topics-tool-gives-you-more-control-over-your-for-you-feed-heres-how-to-use-it); [TikTok Newsroom June 2025](https://newsroom.tiktok.com/tiktoks-new-features-to-help-you-control-your-scroll). No source says the slider values appear in the export.
- noyb's Dec 2024 complaints concern TikTok's off-app tracking (via AppsFlyer and Grindr) and refusal to disclose users' full personal data — [CADE summary](https://cadeproject.org/updates/noyb-files-complaints-over-tiktoks-off-app-tracking-and-refusal-to-disclose-users-full-personal-data/)

### Inferences
- Don't rely on `AdInterestCategories` as the user's niche label. It is often empty, and where filled it is a free-form string of broad ad categories, probably delimited (format unverified). Use it as an optional secondary signal: split on `|` or `,` and trim.
- The export holds no recommendation-side interest vector or topic weights. Niche inference must come from the watched, liked, favourited, searched and shared videos plus enrichment.

### Gaps
- I found no real, non-empty `AdInterestCategories` example to confirm its delimiter or vocabulary.
- I found no real off-TikTok activity entry showing actual `Event` values.
- It is unconfirmed whether `inferredGender` (or other inferred fields such as age range) appear in US exports or only EU ones.

---

## 5. Differences by jurisdiction: do GDPR Article 15 requests yield more than the standard export, and what have people received?

### Takeaway
In the EEA and UK, TikTok largely treats "Download your data" as its Article 15 response. An academic audit found TikTok's packages the most consistent and complete of Instagram, TikTok and YouTube, but still short of GDPR's requirements. noyb's complaints say formal requests were redirected to the same download tool without the purposes, recipients or transfer information Article 15 requires. EU exports do show some extra fields (`inferredGender`, `Activity Summary`), but there is no evidence that a DSAR yields recommendation inferences or profiling logic.

### Cited Findings
- Karnam et al. (2025), "Setting the Course, but Forgetting to Steer: Analyzing Compliance with GDPR's Right of Access to Data by Instagram, TikTok, and YouTube", audited the platforms' Data Download Packages under Article 15. The v2 abstract says "TikTok's DDPs offer more consistent and complete data", while others "exhibit notable shortcomings". The authors find "significant inconsistencies in implementing the Right of Access" and, from a 400-participant survey, conclude that DDPs "substantially fall short" of GDPR standards. Summaries add that TikTok reached 100% in bot tests (Instagram 91%) and that TikTok provided about 6 months of history. These details come from search summaries; I couldn't read the PDF — [arXiv 2502.11208](https://arxiv.org/abs/2502.11208); [ResearchGate](https://www.researchgate.net/publication/389090099_Setting_the_Course_but_Forgetting_to_Steer_Analyzing_Compliance_with_GDPR's_Right_of_Access_to_Data_by_Instagram_TikTok_and_YouTube)
- noyb filed complaints on 17 July 2025 against TikTok, AliExpress and WeChat for violating GDPR Articles 12 and 15. The TikTok complaint went to the Greek DPA. TikTok reportedly answered by redirecting the complainant to the download tool and its general privacy policy, without specifics on purposes, recipients or transfers to China. The download feature reportedly delivered technical files lacking the information required by Article 15(1) — [CADE](https://cadeproject.org/updates/noyb-files-gdpr-complaints-against-tiktok-aliexpress-and-wechat-over-data-access/); [BABL AI](https://babl.ai/tiktok-aliexpress-and-wechat-face-gdpr-complaints-over-data-access-failures/); [Born's Tech](https://borncity.com/win/2025/07/27/noyb-gdpr-complaint-against-tiktok-aliexpress-and-wechat/)
- An earlier Austrian complaint (reference C-103-01) concerned incomplete access responses under Articles 12 and 15, alongside complaints about off-app tracking (TikTok, AppsFlyer, Grindr). Sources differ on dates and grouping, and I verified no regulator outcome — [CADE](https://cadeproject.org/updates/noyb-files-complaints-over-tiktoks-off-app-tracking-and-refusal-to-disclose-users-full-personal-data/); [TelecomLead](https://telecomlead.com/broadband/noyb-files-gdpr-complaints-over-tiktoks-alleged-cross-app-tracking-and-data-access-failures-123892)
- The EU export observed (KInIT audit sock-puppet, July 2025, file named `*_gdpr.json`) includes `inferredGender`, `Activity Summary` and `Most Recent Location Data`. The US-looking Dec 2024 files lack them — [sanne_gdpr.json](https://github.com/AdrianBindas/digital-methods-algorithmic-mirror/blob/HEAD/data/archetypes/STI/sanne_gdpr.json) vs [Sbell-ppd](https://github.com/Sbell-ppd/TikTokMiniGamesPrivacy/blob/HEAD/user_data_tiktok.json)
- TikTok's official docs say features and files vary by region: "Most Recent Location Data… Not available in most countries"; "Not all features are available in all regions" — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)

### Inferences
- EU and UK users' exports may contain slightly more fields, so build the parser to accept them. The difference in the samples might also come from timing (Dec 2024 vs Jul 2025) rather than jurisdiction. I couldn't separate the two with the files available.
- A formal DSAR is unlikely to surface per-video watch durations or recommendation interest scores, based on the noyb reporting.

### Gaps
- I found no first-hand public account of a DSAR to TikTok that produced data beyond the download tool, such as inferences, segment memberships or profiling logic.
- I couldn't read the full Karnam et al. paper to list exactly what TikTok's packages lacked.

---

## 6. Official APIs: Data Portability API, Display API and Login Kit, Research API, Commercial Content API

### Takeaway
- **Data Portability API:** the only official, consented, programmatic way to get the same archive as "Download your data", including watch history, likes and searches. It requires a 3–4-week application review plus Login Kit and Webhooks approval, and it only returns data for EEA and UK users. US users are not covered as of the latest sources.
- **Display API / Login Kit:** returns only the authorised user's profile, stats and public posts.
- **Research API:** returns rich public video metadata such as description, hashtags, voice_to_text and duration. It is restricted to approved non-profit researchers and is unusable for a commercial app.
- **Commercial Content API:** an ad library, not user data.

### Cited Findings

**Data Portability API**
- Launched in 2024 for Digital Markets Act compliance. Developers worldwide can apply, but "portability will be available for TikTok users in the European Economic Area (EEA)" — [TikTok dev blog 2024](https://developers.tiktok.com/blog/2024-introducing-tiktok-data-portability-api); [Social Media Today](https://www.socialmediatoday.com/news/tiktok-data-portability-api-meet-new-eu-requirements/709266/)
- The product page (via search summary) says the API is open to qualified applicants worldwide, but the data covers only EEA and UK users and "will not return data for users outside the EEA or UK". US availability is not mentioned — [TikTok product page](https://developers.tiktok.com/products/data-portability-api/). A UK advocacy group reports securing UK coverage — [CODE](https://www.codepolicy.org/post/code-has-secured-data-portability-for-tiktok-users-in-the-uk)
- Prerequisites: a developer account; a registered app at least in Staging; "Screenshots of detailed UX mockups"; adding the Data Portability API, Login Kit and Webhooks products; then applying with the needed scopes. "You can typically expect to hear back within 3-4 weeks." — [Get Started (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- The application asks for four specific high-fidelity UX screens (connection page, connecting explainer, TikTok's authorisation page, final result), a GDPR data-subject-request process, and a data protection policy. It must be in English. TikTok "may revoke access if application terms are breached" — [Application Guidelines and FAQ (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- Scopes are `portability.<type>.single|ongoing` with `<type>` one of `all`, `activity`, `directmessages`, `postsandprofile`, eight scopes in total. "Subsequent requests made using ongoing permission … will return the full data for the given scope", so every request returns the full data, not an incremental delta — [mirror](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- Endpoints:
  - `POST https://open.tiktokapis.com/v2/user/data/add/?fields=request_id` with body `{"data_format": "text"|"json", "category_selection_list": ["all_data"|"video"|"profile"|"activity"|"direct_message"]}`, returning `request_id` (int64). "all_data" takes precedence. A `.single` scope allows only one Add call.
  - `POST /v2/user/data/check/?fields=request_id,status,apply_time,collect_time,data_format,category_selection_list` returns `status` ∈ {`pending`, `downloading` (ready), `expired` ("within 4 days from when it was ready"), `cancelled`}.
  - `POST /v2/user/data/cancel/`.
  - `POST /v2/user/data/download/` streams a ZIP.
  - A webhook callback signals readiness, but polling Check is allowed instead.
  - Source: [API Reference (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- Category to scope mapping: `activity` needs `portability.activity.*`; `video` and `profile` need `portability.postsandprofile.*`; `direct_message` needs `portability.directmessages.*`; `portability.all.*` covers everything. The Activity category includes Browsing History, Like List, Favorite Videos/Sounds/Hashtags/Effects, Search History, Comments, Purchase History, Gifts, Hashtag, Most Recent Location Data and Location Reviews — [Data Types (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- Rate limit: "1000 requests per minute … of any given type"; increases go through support — [FAQ (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Data_Portability_API.md)
- An open-source SDK wraps the four endpoints and maps statuses to `pending`, `downloading`, `expired`, `cancelled` and `unknown` — [opencoredev/social-sdk docs](https://github.com/opencoredev/social-sdk/blob/3626eaa5b255422a95b76fd8cfe448788b1345c2/apps/docs/docs/platforms/tiktok.mdx)

**Display API and Login Kit**
- Display API has `/v2/user/info/`, `/v2/video/list/` and `/v2/video/query/`. Permissions are `video.list` ("Read a user's public videos on TikTok") and `user.info.basic` — [Display API overview (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Display_API.md)
- User fields by scope:
  - `user.info.basic`: `open_id`, `union_id`, `avatar_url`, `display_name`
  - `user.info.profile`: `bio_description`, `profile_deep_link`, `is_verified`, `username`
  - `user.info.stats`: `follower_count`, `following_count`, `likes_count`, `video_count`
  - Source: [Display API reference (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Display_API.md)
- Video object fields: `id`, `create_time`, `cover_image_url` ("TTL of 6 hours"), `share_url`, `video_description` (max length 150), `duration`, `height`, `width`, `title`, `embed_html`, `embed_link`, `like_count`, `comment_count`, `share_count`, `view_count`.
  - `/v2/video/list/` returns the authorised user's **public** posts sorted by `create_time` descending.
  - `/v2/video/query/` "verifies that the videos belong to the user" and takes up to 20 IDs.
  - Source: [mirror](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Display_API.md); [canonical video list doc](https://developers.tiktok.com/docs/en/tiktok-api-v2-video-list)

**Research API**
- For "independent and academic researchers who conduct research on a non-for-profit basis". DSA "Vetted Researchers" have a separate route — [Research Tools overview (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Research_Tools.md); [Vetted researcher page](https://developers.tiktok.com/products/research-api/vetted-researcher-data-access)
- Eligibility, per a search summary of the current product page: academic institutions in the US, EEA, UK, Canada or Switzerland, plus not-for-profit research bodies in the EU. The page is internally inconsistent about scope — [TikTok Research Tools product page](https://developers.tiktok.com/products/research-api). A Slovak institute (KInIT) reported rejection on institutional and legal-form grounds — [KInIT](https://kinit.sk/when-research-apis-close-the-door/)
- Codebook scope: public videos by creators aged 18+, "posted in the regions of US, Europe and Rest of the World" and not belonging to Canada.
- `POST /v2/research/video/query/` (scope `research.data.basic`) returns these fields: `id, video_description, create_time, region_code, share_count, view_count, like_count, comment_count, music_id, hashtag_names, username, effect_ids, playlist_id, voice_to_text, is_stem_verified, favorites_count, video_duration, hashtag_info_list, sticker_info_list, effect_info_list, video_mention_list, video_label, video_tag`.
  - Conditions can filter on `create_date`, `username`, `region_code`, `video_id`, `hashtag_name`, `keyword`, `music_id`, `effect_id`, `video_length`, `view_count` and `comment_count`.
  - `start_date`/`end_date` are required, and "end_date must be no more than 30 days after the start_date".
  - `max_count` maximum is 100.
  - Source: [Research API reference (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Research_Tools.md)
- Quotas: "1000 requests per day … up to 100,000 records per day". Followers/Following allow up to 2M records per day over 20,000 calls. The quota resets at 00:00 UTC. The Virtual Compute Environment test stage is limited to 5,000 records per day — [FAQ (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Research_Tools.md)
- User-level endpoints exist: Query User Info, Followers, Following, Liked Videos, Pinned Videos, Reposted Videos, Video Comments, Playlist and TikTok Shop info. Liked videos (`/v2/research/user/liked_videos/`) returns `id, create_time, username, region_code, video_description, music_id, like_count, comment_count, share_count, view_count, hashtag_names`, apparently only for public data — [Query User Liked Videos](https://developers.tiktok.com/docs/en/research-api-specs-query-user-liked-videos)

**Commercial Content API**
- An ad library and advertiser query API, e.g. `POST https://open.tiktokapis.com/v2/research/adlib/ad/query/` filtered by `ad_published_date_range` and `country_code`. Access is approval-based through a research client. It holds no personal user data — [Commercial Content API (mirror)](https://github.com/rioanandaputra-bot/tiktok-docs/blob/9af2799d7fa9ac3f341d3745822f2a880c9e0956/docs/developers_tiktok_com/Commercial_Content_API.md); [TikTok newsroom July 2023](https://newsroom.tiktok.com/tiktoks-research-api-and-commercial-content-library?lang=en-GB)

### Inferences
- **US users:** the only official route to their watch, like and search history is a manual export they upload to the app. A Data Portability "Connect TikTok" flow is worth building only for EEA and UK users, and needs approval plus four UX mockup screens. Plan for that flow returning the same JSON or TXT ZIP, so the same parser serves both paths.
- **Enrichment:** because the export has only links, a commercial app cannot officially get captions or hashtags in bulk through TikTok's APIs. The Display API covers only the user's own posts, and the Research API is non-profit only. Remaining options are TikTok's public embed endpoint, which Stashr uses to look up captions, creators and covers for up to 50 videos per run ([Stashr](https://stashr.me/blog/export-tiktok-data)), or third-party data providers. Each brings terms-of-service and rate-limit risk the report should flag.
- `.ongoing` Data Portability scopes could support periodic re-sync. Each pull is a full snapshot, so the pipeline must deduplicate on (video_id, timestamp).

### Gaps
- No 2026 source confirms whether Data Portability has been extended to US users under TikTok USDS. The latest sources say EEA and UK only.
- I couldn't extract Login Kit token lifetimes (access or refresh) from the mirror, and the full current scope list wasn't extracted.
- The mirror's snapshot date is unknown. Field lists may have changed since, especially the Research API's `video_tag` and `sticker_info_list`.

---

## 7. Changes in 2025–2026, including the US joint venture (TikTok USDS)

### Takeaway
Through 2025–2026 the export kept evolving, per open-source parsers updated in 2026:
- "Likes and Favorites" and "Profile And Settings" became groupings.
- New lists arrived: Favorite Collections, Favorite Comments, Favorite Places, Reposts, Profile Views, Group chats, ad-link history.
- An "Activity Summary" block and `inferredGender` appeared in at least one EU export.

TikTok USDS Joint Venture LLC became the US contracting party with new terms and a new privacy policy on 22 Jan 2026, which notably permit precise location collection. I found no reporting of changes to the US export tool itself.

### Cited Findings
- New US terms took effect 22 Jan 2026 and name "TikTok USDS Joint Venture LLC" as the contracting party. The new policy allows collecting precise location if location services are enabled, whereas the Aug 2024 US policy said precise GPS location was not collected. It also covers off-platform ad personalisation. One secondary source mentions a further update on 15 Jul 2026, which I did not verify — [Mobile Ecosystem Forum](https://mobileecosystemforum.com/2026/02/03/tiktoks-new-u-s-privacy-policy-industry-aligned-tougher-governance-but-less-protective-than-its-previous-u-s-version/); [Social Media Today](https://www.socialmediatoday.com/news/tiktok-us-explains-privacy-policy-update/811665/); [TikTok USDS explainer](https://usdsjv.tiktok.com/Understanding-TikTok-US-Privacy-Policy); [Wikipedia: TikTok USDS](https://en.wikipedia.org/wiki/TikTok_USDS); [NewsNation](https://www.newsnationnow.com/business/tech/tiktoks-new-2026-policies-explained-why-thousands-of-users-say-they-are-leaving/); [cloudspress (secondary)](https://www.cloudspress.com/what-are-tiktoks-new-terms-and-conditions-what-users-agreed-to-in-2026/)
- None of the USDS coverage found discusses changes to "Download your data" (WebSearch result synthesis).
- Export drift in 2025–2026:
  - "Since I originally wrote this post, the format of the user data export has changed slightly" (May 2026 edit), and the 6,000-like cap — [levon003](https://github.com/levon003/levon003.github.io/blob/HEAD/_posts/2025-01-16-tiktok-download.md)
  - "Likes and Favorites" and "Favorite Collection" → "FavoriteCollectionList" (Nov 2026 real export) — [keptwise](https://github.com/vptr-dev/keptwise/blob/HEAD/backend/app/importers/tiktok.py)
  - "Profile And Settings" paths, with Off TikTok Activity moved there — [D3I, tested 15-06-2026](https://github.com/d3i-infra/dd-education-whatsapp-uu/blob/HEAD/packages/python/port/platforms/tiktok.py); [TikTokAnalyzer](https://github.com/danfox127-dotcom/TikTokAnalyzer/blob/HEAD/parsers/tiktok.py)
  - New categories in D3I's TXT list (section 2)
- Feed controls added in 2024–2025 ("Manage topics", content-preference controls) live in Settings and are not documented as export fields — [TikTok Help: Manage topics](https://support.tiktok.com/en/account-and-privacy/account-privacy-settings/manage-topics); [TikTok Newsroom June 2025](https://newsroom.tiktok.com/tiktoks-new-features-to-help-you-control-your-scroll)

### Inferences
- If US users now grant precise location under the 2026 policy, `"Most Recent Location Data"`→`"LocationData"` {`Date`, `GpsData`, `LastRegion`} may start being populated in US exports. That is sensitive data the pipeline should drop on ingest unless needed.
- Treat the schema as a moving target. Use version detection, golden-file tests built from real anonymised exports gathered from early users, and telemetry on unknown top-level keys.

### Gaps
- I found no source documenting a US-specific export format change after the USDS transition, and no USDS-specific privacy-centre feature for data access.
- Whether the USDS entity will offer Data Portability API coverage to US users is unknown.
