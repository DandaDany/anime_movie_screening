# Taiwan theatrical catalog: Japanese animated films ONLY

This collection tracks **Japanese-produced animated films playing in Taiwan**, not all animated movies released in Taiwan.

## Eligibility gate (check on every discovery run)
1. The film/revival/special theatrical screening must be **a Japanese animation production**. Confirm primarily Japanese animation production and creative production from official studio, production committee, film and distributor materials. Japanese IP, Japanese language, anime-like art, a Japanese investor or Japan as a minor co-production credit **alone** are insufficient.
2. It must have confirmed Taiwan cinema screening dates or current real Taiwan cinema showtimes, per existing source and eligibility policy.
3. Cross-border productions led by non-Japanese studios (e.g. Hollywood films with Japanese equity) are outside scope. When primary production is uncertain, do not add to active: research and seek authoritative production credits first.
4. Keep existing Japanese productions, including 2026-10-23 **煙囪小鎮的普佩2：約定的鐘樓**, produced by Japanese STUDIO4℃.
5. Validate **all** tracked, poster, and discovery catalog titles for origin before each PR, not just new additions. Deleting an ineligible film from all three JSON files preserves its historical record in Git.

## Ineligible titles removed 2026-10-26
| Movie | Reason | Verification |
|---|---|---|
| 歡迎光臨魔法秘境 | 美國 Walt Disney Animation Studios 製作 | https://thewaltdisneycompany.com/news/disneys-hexed-billie-alice/ |
| 戴帽子的貓 | 美國 Warner Bros. Pictures Animation 製作 | https://www.catinthehatfilm.com/ |
| 憤怒鳥玩電影3：全家總動員 | 國際製作，DNEG Animation 為主要動畫團隊；日本廠商參與不代表日本動畫 | https://www.rovio.com/articles/the-angry-birds-movie-3-is-in-production/ |
| 嘟嘟魚的冒險 | 澳洲主導製作（Like A Photon Creative／MIMO Studios），非日本動畫 | https://www.screenaustralia.gov.au/screen-guide/pout-pout-fish-the-movie-41572/ |
| Jim Queen：肌情四射 | 法國與比利時製作 | https://www.cnc.fr/professionnels/visas-et-classification/161890 |
| 汪汪隊立大功：恐龍大電影 | Spin Master Entertainment／Paramount Animation，非日本動畫 | https://www.mikrosanimation.com/en/project/paw-patrol-the-dino-movie/ |
| 歡迎來到朵莉之家 | 台灣原創製作 | https://pavilion.taicca.tw/portfolio-item/welcome-to-dollys-house/ |

Source/origin exclusion is independent of poster quality. Do not replace or remove any valid Japanese film's last-known-good image during scope corrections.

## 2026-11-22 verified Japanese film and Taiwan poster provenance
- **劇場版 排球少年!! 垃圾場的決戰**: 2026-11-27 Taiwan limited theatrical re-release; authoritative cinema https://www.vscinemas.com.tw/film/detail.aspx?id=7142 ; Miramar Coming Soon cross-check; Japan's production committee and animation studio Production I.G: https://haikyu.jp/movie/mv2024/ .
- 2026 Taiwan Medialink poster archived at https://www.ptt.cc/bbs/movie/M.1795067258.A.CBE.html ; direct 897×1280 JPEG https://i.mopix.cc/WO1W25.jpg ; image has 11.27, confirmed manual visual check; old cinema poster https://www.unicornpopcorn.com.tw/ForVsWeb/upload/film/film_20240227025.jpg says **4/12** and is explicitly rejected. Poster 897×1280 meets 800×1200 floor, but original 1000w+ Taiwan asset still worth seeking; image is stable non-signed mirror, not ephemeral social token CDN.
- **劇場版 來自深淵：覺醒的神秘**: Taiwan released 2026-11-20 (official distributor Muse: https://www.youtube.com/watch?v=bFDy1OxGqQk). Previous Japanese existing image must no longer carry UPCOMING FALLBACK label. Preserve it temporarily as last-known-good, mark BLOCKED_TW_POSTER until a Taiwan official poster is found and browser decoded. No new overseas fallback has been introduced.

## 2026-11-29 maintenance audit
- PR scope rechecked against current main and all 43 branch canonical records; 42 active, 42 discovery, zero missing poster; seven excluded non-Japanese titles remain absent, STUDIO4℃ title retained. No newly eligible title confirmed in accessible sources; no deactivation without affirmative showtime/end-of-run evidence.
- Discovery coverage: Vieshow/MUVIE https://www.vscinemas.com.tw/film/coming.aspx ; Showtime https://www.showtimes.com.tw/programs/ ; Miramar https://www.miramarcinemas.tw/Movie/Index?type=coming ; Ambassador https://www.ambassador.com.tw/ ; Century Asia https://ximen.centuryasia.com.tw/ComingSoon.aspx ; in89 https://www.in89cinemax.com/film.aspx?TheaterId=17&type=ComingSoon ; Shin Kong https://www.skcinemas.com/ ; MiraNew https://www.miranewcinemas.com/ ; Garage https://www.garageplay.tw/ ; Muse/Mandy CCPA official member releases https://www.ccpa.org.tw/ccpa/data.php?id=815&tpl= and https://www.ccpa.org.tw/ccpa/data.php?id=829&tpl= ; searched Proware, Vie Vision, Medialink and other distributor releases for recent announcements and December–March dates. Partial coverage: dynamic Century Asia/in89/Shin Kong/MiraNew listings and some distributor social/announcement pages not fully retrievable; cannot assert exhaustive negative discovery. Japan-only dates for SEED FREEDOM ZERO, Love Live Nijigasaki and Medalist are insufficient for Taiwan eligibility. Existing releases not retired on age alone.
- Poster comparison preflight: https://github.com/DandaDany/anime_movie_screening/actions/runs/46205109541 (Chromium, PASS, before replacements). All candidate images decoded; the selected Taiwan artwork was visually checked for identity and local dates.
  - Abyss: old https://miabyss.com/part1_images/news/p_015.jpg 1100×1581 (Japan), new https://www.unicornpopcorn.com.tw/ForVsWeb/upload/film/film_20261111001.jpg 823×1183, Taiwan official alternative https://www.ccpa.org.tw/ccpa/images/ckfinder/2/images/%E3%80%8A%E5%8A%87%E5%A0%B4%E7%89%88%20%E4%BE%86%E8%87%AA%E6%B7%B1%E6%B7%B5%EF%BC%9A%E8%A6%BA%E9%86%92%E7%9A%84%E7%A5%9E%E7%A7%98%E3%80%8B.jpg 663×952. Taiwan identity/date supersedes Japanese last-known-good; correct but low-resolution, use highest verified Taiwan option. Both Taiwan sources now available, remove overseas fallback.
  - Fireworks: old https://image.tmdb.org/t/p/original/fP2BlnOo7D8VZrKaldgQsji6QEV.jpg 2000×2829 (Japanese July date), new https://www.unicornpopcorn.com.tw/ForVsWeb/upload/film/film_20261119009.jpg 636×908, official Garage alternative https://flicksbank.console360.net/images/5228/default.jpg 500×714. Taiwan 12/4 artwork corrects date before release; highest verified Taiwan option, still low-resolution.
  - Sakura: old https://uch-movies.tw/upload/movies/S_2026101402432229ne.jpg 601×808, Vieshow https://www.unicornpopcorn.com.tw/ForVsWeb/upload/film/film_20261117022.jpg 650×866, new https://www.ccpa.org.tw/ccpa/images/ckfinder/2/images/%E3%80%8A%E5%BA%AB%E6%B4%9B%E9%AD%94%E6%B3%95%E4%BD%BF%20%E5%8A%87%E5%A0%B4%E7%89%88%EF%BC%9A%E8%A2%AB%E5%B0%81%E5%8D%B0%E7%9A%84%E5%8D%A1%E7%89%87%E3%80%8B.jpg 1600×2133, all Taiwan same title/date, distributor release chosen for meaningful resolution improvement; old verified Taiwan URL retained as fallback.
  - Rakuen Tsuiho: Heart Resonance retains current Taiwan 707×1000 poster; Vieshow candidate 652×932 is worse; Japanese artwork has different release date and cannot be introduced after release. Remaining existing low-resolution sources remain pending.
- No new local binaries; existing local asset structure and fallback behavior covered in CI. Final runtime verifies new primary URLs and actual cards; no merge authorized.
