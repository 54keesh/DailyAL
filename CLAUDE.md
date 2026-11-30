# DailyAL

Flutter client for MyAnimeList (MAL), forked from JICA98/DailyAL and now maintained personally (origin `54keesh/DailyAL`, branch `psycho`). Upstream stopped at v2026.2.5+107. Toolchain pins are in `versions` (Flutter 3.38.7, Rust 1.93.0). Flutter and Dart are not yet installed on the dev machine, so nothing here has been built or run.

README rule: no state management suggestions. The app uses `provider` (vestigial, provides null) plus a global mutable `late User user` in `lib/main.dart`. Match that style.

This file comes from a read-only audit (static reading, no build). Items marked (unverified) were not confirmed against the code.

## Layout

| Path | Purpose |
|---|---|
| `lib/api/` | `malapi.dart` (MAL v2), `maluser.dart` (lists and edits), `malforum.dart`, `malclubs.dart`, `jikahelper.dart` (Jikan), `dalapi.dart` (own backend and in-process scraper), `malconnect.dart` (HTTP, retry, cache), `auth/auth.dart` (OAuth), `credmal.dart` (endpoints and env getters) |
| `lib/screens`, `lib/pages`, `lib/widgets` | UI. Biggest: `screens/contentdetailedscreen.dart`, `screens/generalsearchscreen.dart`, `widgets/user/contenteditwidget.dart`, `widgets/user/contentlistwidget.dart`, `widgets/listsortfilter.dart` |
| `lib/user`, `lib/cache`, `lib/util/streamutils.dart` | Prefs and local state |
| `lib/constant.dart` | Utility grab-bag (1466 lines): spacing, loaders, snackbars and toasts, `gotoPage`, `currentColorScheme`, `shouldUpdateContent`, `HtmlW` renderer. MAL constant tables are in `lib/generated/` |
| `lib/l10n/*.arb`, `lib/generated/` | Localization sources and generated output (about 25k of the ~94k lines) |
| `dal-api/` and `dal-api/dal_commons/` | Local Dart packages the app depends on: models, HTML parsers (`services/html_parser.dart`, `model/html/*`), request handler `handlers/handler_core.dart` (24 routes). The server entry point, Dockerfile and `lambda_build.sh` are not needed by the app |
| `dal-rust-api/` | Axum backend. Dead (`dal-rust-api.onrender.com` returns 503). Needed only for 4 features |
| `config/{github,fdroid,playstore}/serverConfigV3*.json` | Runtime config the app fetches |
| `web_assets/` | Images fetched at runtime from raw.githubusercontent.com |
| `python/` | `init.py` (machine-translate missing ARB keys via googletrans), `web-utils/index.py` (MAL scraper that regenerates `web_assets/` and `lib/generated` maps) |
| `.vscode/tasks.json` | `intl generate` = `dart run intl_utils:generate`; `build runner` = `dart run build_runner build --delete-conflicting-outputs`; `python translate` = `python3 python/init.py` |

## Architecture

**Data flow.** `DalApi` calls `${preferredServer}<endpoint>`. When the preferred server is `http://0.0.0.0:8080/`, `MalConnect._getWithOptions` routes the call to `HandlerCore` in the same process, which scrapes MAL HTML or calls Jikan. No socket is opened. This only works with `retryOnFail:false` (all current callers). `retryGet` checks `localhost:8080`, which never matches `0.0.0.0:8080`.

**Remote config.** `APP_CONFIG_URL/<BUILD_VARIANT>/serverConfigV3.json` (currently upstream's raw GitHub URL). It supplies `preferredServers`, `strategy`, `dalAPIUrl`, `featureFlags`, `platformMaintenances`, `errorLogging`. A network failure falls back to `CredMal.defaultConfig`. A non-JSON body (for example an HTML 404) is not handled: `jsonDecode` throws, `_dalConfigFuture` rejects, and every `httpGet` breaks.

**Secrets and env.** `assets/n8TN5qDG22PAuP50Il` is a committed obfuscated `.env`, loaded in `main()` via `flutter_dotenv`. Keys: `MAL_CLIENT_ID`, `MAL_CLIENT_SECRET`, `APP_CONFIG_URL`, `ERROR_REPORT_URL`, `API_URL`, `API_SECRET`, `BUILD_VARIANT`. If loading fails, `CredMal.*` getters return the string `"null"`.

**Boot** (`main.dart`). One try with an empty catch runs: dotenv, `Environment.i.malClientId`, `ensureInitialized`, `ErrorReporting.init`, `StreamUtils.init`, Linux helper, Android SDK probe, high refresh rate. Any failure silently skips the rest. Then notifications init (Android and Linux only), then `runApp(Phoenix(MultiProvider(RestartApp(MyApp))))`. `MyApp` loads `User.getInstance()`, sets the global `user`, and shows `OpenScreen`, which runs `user.runPostInitialization()` and picks `IntroScreen` (first launch) or `HomeScreen`. `CFutureBuilder` shows no error: a throwing future leaves the startup loader forever.

**State.** `user` (`lib/user/user.dart`) is mutated in place and saved with `await user.setIntance()`. Persistence: prefs key `user` holds `{auth_status, preferences, theme_v3}` (no tokens). OAuth tokens live in `flutter_secure_storage` key `authResponse`. Prefs are hand-serialized in `userpref.dart` with per-key defaults and renamed-key migrations. `StreamUtils` holds broadcast streams for search history and bookmarks. Restarts use `Phoenix.rebirth`. Sign-out calls `CacheManager.resetData()`, which wipes all prefs, including bookmarks, history and private notes.

**Caching.**
- Client: SharedPreferences through `CacheManager`. Content cache TTL is `user.pref.cacheUpdateFrequency` (default 8 h on home). Autocomplete 7 days. Dub info and top characters 1 h. Entries with a missing or unparseable `lastUpdated` count as fresh forever.
- In-process dal-api: in-memory map, 1 h TTL, key `path?query`, errors not cached.
- Images: `cached_network_image`.

**Auth.** MAL OAuth with `plain` PKCE (verifier equals challenge, no `code_challenge_method`, no scope; this matches what MAL supports). Redirect is `http://localhost:8585/callback` on desktop (`flutter_web_auth_2`) and `com.teen.dailyanimelist://login-callback` on mobile (custom tab). Token refresh is lazy before each call and swallows errors. The PKCE verifier is stored in plain SharedPreferences. The client secret is bundled in the app.

**Theme.** `lib/theme/*`. Modes Auto, Light, Dark, Black. Seed colour from a 20-value enum, or platform dynamic colour when set to Auto. Seasonal backgrounds are user-selected (shown on Home only). Fonts: 6 families (default Poppins). The Black theme overrides only apply where the mode is passed explicitly.

**Navigation.** Phone: 5 tabs (Home, Forums and Clubs, List, Explore, Profile). Tablet and desktop (width at least `expanded`, 840 px up): NavigationRail with 9 destinations. Index constants in `main.dart` differ between phone and tablet. `DalPathUtils.handleUri` maps MAL URLs and the OAuth callback to widgets.

**Models** (`dal_commons/lib/src/model`). Only 3 models use json_serializable; the rest are hand-written `fromJson`. `Node` is the base (`AnimeDetailed`, `MangaDetailed` extend it). `BaseNode` wraps `{content, ranking, myListStatus}` as the universal list row. `SearchResult` is the paged envelope. The detail screen does not merge sources into one object. It keeps three: MAL API detail, scraped HTML detail (`AnimeDetailedHtml` via `DalApi.getContent(htmlOnly:true)`), and Jikan videos. A fourth input is `ScheduleData` from `DalApi.scheduleForMalIds`.

**Rust backend** (only for related graph, AI review summary, background image upload, autocomplete). Routes: `GET /anime`, `GET /anime/{id}/related`, `GET|POST|DELETE /types/{t}/images/{id}`, `POST /schedules`, `POST /reviews`, all with Bearer auth. To self-host it needs these env vars: `BEARER_SECRET`, `MAL_CLIENT_ID`, `BASE_URL`, `SUPABASE_URL_STORAGE`, `SUPABASE_API_KEY`, `TABLE_NAME`, `ANIME_DB_URL`, `LLM_API_KEY`, `LLM_MODEL_NAME`, `LLM_API_URL`, plus dummy `REDISCLOUD_URL` and `AI_API_URL`. It also needs a DynamoDB table (`pk`, `sk`, TTL `ttl`) with a seeded `PK#HEALTH` / `HEALTH` item, and a Supabase `user-bgs` bucket. The LLM must be an OpenAI-compatible endpoint returning bare JSON `{data:{pros,cons,verdict}}`.

## Features and data sources

| Area | What it does | Source |
|---|---|---|
| Home | Configurable sections (news, seasonal, suggested, top, my list, forum) | MAL, HTML, in-process dal-api |
| Explore | Rankings, genres, seasonal, random, global recommendations and reviews, stacks, top characters | MAL, in-process dal-api, Jikan (random) |
| Search | Categories: all, anime, manga, character, person, forum, club, user, featured, news, stacks. Autocomplete. Filter modal | MAL, HTML, Jikan, Rust (autocomplete) |
| Detail | 17 customizable tabs as scroll anchors (not pages): synopsis, media, related, reviews, recommendations, stacks, characters, forums, pictures, news, featured, user updates, stats, score stats, adaptations, more info | MAL + HTML + Jikan |
| Related graph | `graphview` Sugiyama layout, PNG export | Rust (dead) |
| Reviews | List plus AI summary behind flag `aireviews` | HTML; Rust (dead) |
| User lists | Status tabs, sort, filter, grid or list, custom card profiles (anime only), weekly view, next-episode and unseen counts | MAL (login) |
| List editing | PUT and DELETE `my_list_status`, not optimistic, local private notes | MAL (login) |
| Profile | About, friends, clubs, favorites, history, stats charts, background image | HTML, Jikan, MAL; Rust (dead, image) |
| Forums and clubs | Read-only. BBCode rendered via `BbcodeWidget` and `HtmlW` (`flutter_html`) | MAL API (forum), HTML |
| Calendar | Weekly seasonal schedule, ICS export, add to device calendar (mobile) | MAL plus livechart.me scrape |
| Notifications | Episode alerts for Watching and Plan-to-watch | Android `zonedSchedule`; Linux in-process timer plus `notify-send` |
| Bookmarks, history | 10 bookmark types, 7 recent queries, 24 anime and 24 manga | Local |
| Settings | Theme, 11 locales, per-page prefs, backup and restore to JSON, dub badges | Local; dub data from GitHub raw |
| Desktop | Linux: tray and close-to-tray. Windows and macOS: none | Local |

**Search syntax.** A `#` prefix triggers special search; a non-matching query aborts silently.
- `#<ranking>` is an anime ranking: all, airing, bypopularity, favorite, movie, ova, special, tv, upcoming, ona.
- `#<ranking>@manga` is a manga ranking: all, manga, oneshots, doujin, lightnovels, novels, manhwa, manhua, bypopularity, favorite.
- `#<season>@<year>` is a seasonal list (for example `#spring@2024`).
- `#suggested@anime|manga` gives suggestions.
- `#<genre>@anime|manga` is a genre search via Jikan, with underscores for spaces (for example `#slice_of_life@anime`).
- Numeric query searches by id. Autocomplete needs 3 or more characters and category anime or all. Search results use a manual Load More button; user lists, forum topics and club lists use infinite scroll.

**User list fetch.** One `UserContentBuilder` per status tab. If there are no filters and the sort is a native MAL value, it pages through `MalUser.getMyContentList`. Otherwise it fetches the whole list through `getAllUserList` (chunks of 1000) and sorts and filters on the client (`getSortedFilteredData` in `listsortfilter.dart`).

**Detail tabs and prefs.** Tab visibility and order come from `animeMangaPagePreferences`, edited through `AnimeMangaPageTabEdit` in a dialog.

## Platform status

- **Android:** primary, buildable. `applicationId` is `io.github.jica98`, namespace `com.teen.dailyanimelist`. Release signing reads the committed `android/key.properties.file` and `android/app/fdroid_keystore.jks`, both effectively public. `proguard-rules.pro` is referenced but missing (harmless, shrinking off). A dead duplicate `io/github/dailyanimelist/MainActivity.kt` exists. `android/app/.cxx/` build output is tracked despite the ignore rule. Deep links cover `myanimelist.net` paths for anime, manga, forum, character, news, featured and people.
- **Linux:** maintained, CI builds an AppImage (`linux/packaging/package.sh`). Needs system libs at runtime (webkit2gtk, libayatana-appindicator). Duplicate stray sources exist in `linux/` and `linux/runner/`.
- **Windows:** maintained, CI builds MSIX (unsigned or self-signed) and zip. `Runner.rc` still says "com.teen".
- **iOS:** stale scaffold, will not build (iOS 9 target, no `Podfile`, no URL scheme for OAuth, missing usage strings).
- **macOS:** scaffold. The Release entitlements lack `network.client`, so a sandboxed build would have no network. OAuth callback needs `network.server`. Not built in CI.
- **Web:** bare scaffold, unsupported (uses `dart:io` Platform, `window_manager`, `tray_manager`).

## Known bugs (confirmed against code unless marked)

- `lib/screens/generalsearchscreen.dart:371-372`: manga genre lookup indexes `Mal.animeGenres.values`, so it uses the wrong id or throws `RangeError`.
- `lib/pages/explorepage.dart:388-391`: the selected Manga button's `onPressed` is `onAnimePressed`.
- `lib/screens/contentdetailedscreen.dart:1243-1248`: "Customize tabs" item added under both `isAnime` and `!isAnime` (harmless duplication). `TabType.Related_Anime => null` (line 449) is probably intentional.
- `lib/api/dalapi.dart:94-98`: `max_load_random` filter is inverted (`maxLoad < load`) and `nextInt(0)` throws on an empty list. Only triggers if the remote config sets that strategy.
- `lib/api/dalapi.dart:64-79`: config body is not validated (see Architecture).
- `lib/api/malapi.dart:55-61`: `searchForContent` with empty `fields` builds `...&offset=0?fields=...`.
- `lib/api/auth/auth.dart:62-71`: `refreshToken` swallows all errors and does not check the status code. `malconnect.dart` keeps sending the stale token. In three header builders the `Authorization` assignment can throw.
- Dead-backend failure modes: `getSignedImageUrl` throws (its caller `side_bar.dart` catches it, so the background just doesn't show). `autoCompleteAnime` returns `[]` with no feedback. `getReviewsSummary` returns null (whether `reviewpage.dart` handles null was not checked).
- `lib/notifservice.dart`: `setupScheduledNotifications` runs on all platforms after login, but plugin init runs only on Android and Linux. `if (_node != null)` is always true.
- Locale: `lib/user/user.dart:80` and `langsettings.dart:39` pass strings like `"tr-TR"` or `"en_US"` as `languageCode` (Turkish probably falls back to English; (unverified) whether Intl normalizes the others). `main.dart:176` hardcodes `languageCode: "en_US"` so Material and Cupertino delegates are always English.
- Jikan: no 429 handling. `retryGet` retries only on `SocketException` or `TimeoutException`, up to 8 attempts. Non-200 yields empty results. `jikahelper.dart:174` writes an empty cache entry on failure, which is never served but can overwrite a good entry.
- Rust backend (`anime_link_service.rs:86`): `min(0, (page-1)*size)` always gives page 1, and `page=0` underflows. `handlers.rs` and `model.rs` `unwrap()` user input in several places and panic on bad requests.
- Preferences (`userpref.dart`) (unverified): some fields fall back to the boolean `false` for a null string field (`dubLanguage`, `dubIconStyle`, `dubMinSourceCount`), and `ContentCardProps.fromJson` casts `height as double`. Either could throw.
- Backup restore (`cachemanager.dart:164-183`) writes every key from the file into SharedPreferences with no whitelist. The backup file itself holds no OAuth tokens (verified), but it does contain cached MAL list responses (contents not inspected).
- `lib/pages/side_bar.dart:109-128`: `_userActions` labels go stale after a language switch (minor; the language screen already asks for a restart).
- Unused: `MalHtml` (`malhtml.dart`), Supabase getters in `credmal.dart`, `notifPref.onDailyAnimeReleases` has no UI.
- `test/widget_test.dart` is the default counter template and fails. There is no other Dart test. CI runs no tests and no analysis.

## Scraping fragility

Highest risk (positional indices and `nextElementSibling` chains in `dal_commons/.../html_parser.dart`): clubs (detail, members, topics, comments), forum topics, character and staff pages, character and people home (`.genre-link`[4]), stacks, user history, the `Brook` pics hack. Medium: anime detail extras, reviews, recommendations, news. livechart.me (schedule) is a third-party DOM. No User-Agent is sent on any scrape, so a Cloudflare block is possible. MAL pages are unauthenticated GETs.

## Build, release and dependencies

- Setup: `flutter pub get`, then `intl generate` and `build runner` (see `.vscode/tasks.json`). The README's `update_gradle.sh` step is stale; that script does not exist.
- Run: `flutter run`. Release: `flutter build apk|linux|windows --release`.
- Versioning: `pubspec.yaml` `version: YYYY.M.N+build`. Pushing a tag starting with `20` triggers `.github/workflows/release.yml` (Android APK, Linux AppImage, Windows MSIX and zip, SHA1 files, GitHub release).
- CI gaps: Flutter is unpinned (`stable`), `softprops/action-gh-release@v1`, no tests or analysis.
- `.fdroid.yml` is stale (2024.2.2, Flutter 3.16.9, old commit). Changelogs stop at build 103, so there is no `107.txt`.
- `analysis_options.yaml` includes `flutter_lints`, which is not in `dev_dependencies`, so `flutter analyze` reports a missing include.
- pubspec SDK floor (`>=3.2.6`) is far below what the lock needs (Dart 3.10 or later, Flutter 3.38.4 or later). `add_2_calendar` is a git dependency on `JICA98/add_2_calendar` at `ref: HEAD`.
- Dependencies likely behind or stale (unverified, no `pub outdated` run): `flutter_html`, `fl_chart` (0.68), `share_plus`, `device_info_plus`, `permission_handler`, `file_picker`, `flutter_secure_storage`, `flutter_displaymode`, `translator_plus`, `webviewtube`, `infinite_scroll_pagination` (v4).
- Localization: 11 locales (en plus de, es, fr, pt_BR, id, ja, ko, ar, ru, tr). The English source is `lib/l10n/intl_en.arb` (about 1032 keys). Others are machine-backfilled (`python/init.py`, googletrans alpha, often broken).
- Rust: `Dockerfile` uses 1.90, `versions` says 1.93. `push.sh` scripts (both Dart and Rust) push to the upstream author's Docker Hub.

## Fork-maintenance TODOs

1. Register own MAL API app, move `MAL_CLIENT_SECRET`, `API_SECRET` and the Android keystore out of git, and rotate. Use a gitignored `.env` locally and GitHub Actions secrets in CI.
2. Repoint `APP_CONFIG_URL`, `CredMal.webAssetsUrl`, the `add_2_calendar` dependency, Discord and Telegram links, `.fdroid.yml` and the Docker Hub names to the fork. Harden the config fetch against a non-JSON response.
3. Decide on the 4 dead features: disable them, replace them with direct MAL or Jikan calls, or self-host `dal-rust-api`.
4. Fix `flutter_lints`, pin Flutter in CI, add `flutter analyze` and tests to CI, and replace the broken widget test.
5. Change `applicationId` and signing if releases must install alongside upstream's. Update MSIX publisher and `Runner.rc`.
6. Add Jikan rate limiting and 429 handling, plus a User-Agent for scrapes. Fix the confirmed bugs above.
7. Decide whether iOS, macOS and web stay in the repo.

## Conventions

- No Jira ticket numbers in code or comments. Avoid excessive comments.
- Keep commit messages short. Check for a PR template before writing a PR description.
- Do not add a `Co-authored-by: Claude` trailer to commits (user rule, overrides the harness default).
