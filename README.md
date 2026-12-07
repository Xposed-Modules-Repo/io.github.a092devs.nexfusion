# NexFusion

**NexFusion** is an open-source runtime patch manager and LSPosed framework featuring both **Material 3** and **Miuix** interfaces. It applies in-memory bytecode hooks dynamically using **libxposed** and **DexKit** to popular Android applications without modifying the original APKs, breaking Play Store signatures, or losing official update paths.

---

## What Makes NexFusion Different?

Unlike traditional patching tools that require compiling and repacking modified APKs:
- **Zero APK Repacking**: Modifies bytecode purely in RAM at app startup via LSPosed. Original apps stay untouched and can be updated normally through Google Play.
- **Modular Patch Bundles (`.nxb`)**: Patches and hooks are distributed as lightweight, independently updatable bundles. Update patch features without reinstalling the manager app.
- **Dynamic Target Discovery**: Only targets applications supported by your installed patch bundles—no hardcoded app clutter.
- **Automatic Background Updates**: Optionally checks for and installs patch bundle updates in the background for a seamless set-it-and-forget-it experience.
- **Built-in Stealth Cloak**: Shields target apps from detecting root or Xposed module presence.

---

## Supported Applications Matrix

NexFusion pairs with two official patch bundle repositories:
- **`a092devs/Nexfusion-Patches`** — **9 core targets** (YouTube, YouTube Music, Google Photos, Gboard, Gmail, Google Discover, Google Maps, Reddit, Spotify).
- **`a092devs/NexFusion-Extras`** — **20 app families** (45 package targets including Telegram + 22 clients, WhatsApp, TikTok, TikTok Lite, Instagram, X, LinkedIn, Pinterest, Discord, Truecaller, Prime Video, JioHotstar, CapCut, Crunchyroll, and more).

### 1. NexFusion Patches (`a092devs/Nexfusion-Patches` — 9 Targets)

<details>
<summary><b>🎥 Video, Audio & Social (4 Targets)</b> — <i>YouTube, YT Music, Spotify, Reddit</i></summary>
<br>

| Application | Package Identifier | Key Patch Capabilities |
|---|---|---|
| **YouTube** | `com.google.android.youtube` | Ad-free playback, SponsorBlock, background audio, DeArrow replacement, custom speed/quality dialogs, swipe volume/brightness, miniplayer, ambient mode, Litho node bypass, channel search fix. |
| **YouTube Music** | `com.google.android.apps.youtube.music` | Background playback, audio ad removal, exclusive audio stream playback, hide upgrade buttons, suppress promotional banners, SoundProof AI blocker, playlist tags, offline fullscreen player, mark downloaded songs, third-party lyrics enhancement. |
| **Spotify** | `com.spotify.music` | Disable ad breaks, mute audio ads, hide ad sections/views/upsells, hide Premium tab, show unavailable tracks, sanitize sharing links, fix third-party launcher widgets. |
| **Reddit** | `com.reddit.frontpage` | Feed and comment ad removal; guest browsing mode; sanitize shared URLs; suppress screenshot sharing bottom sheet; unmute Redgifs streams; custom feed sorting. |

</details>

<details>
<summary><b>🛠️ Google Suite & Utilities (5 Targets)</b> — <i>Google Photos, Google Maps, Gboard, Gmail, Google (Discover)</i></summary>
<br>

| Application | Package Identifier | Key Patch Capabilities |
|---|---|---|
| **Google Photos** | `com.google.android.apps.photos` | Device spoofing for unlimited original-quality Google Photos cloud storage backups; DCIM folder backup control. |
| **Google Maps** | `com.google.android.apps.maps` | Sponsored pin and search ad suppression, high refresh rate unlock (90/120 Hz), telemetry blocking, hide AI clutter, AMOLED black theme. |
| **Gboard** | `com.google.android.inputmethod.latin` | Rounded keycaps; Google Sans Flex typography & GM3 Expressive styling; proactive post-correction undo controls; Quick & Magic Emoji (Emojify); expanded AI writing tools; spellchecker chips UI; scan text OCR; spacebar cursor trackpad. |
| **Gmail** | `com.google.android.gm` | Suppress sponsored promotional and advertising cards in personal inboxes. |
| **Google (Discover)** | `com.google.android.googlequicksearchbox` | Filter sponsored cards, shopping ads, and promotional recommendations in the Discover feed. |

</details>

### 2. NexFusion Extras (`a092devs/NexFusion-Extras` — 24 App Families)

<details>
<summary><b>🎥 Streaming & Video (4 Targets)</b> — <i>Prime Video, JioHotstar, CapCut, Crunchyroll</i></summary>
<br>

| Application | Package Identifier | Key Patch Capabilities |
|---|---|---|
| **Prime Video** | `com.amazon.avod.thirdpartyclient` | Skip ads, disable AI (Alexa+ chat & companion mode), block analytics & tracking, disable auto-updates, hide device identifiers. |
| **JioHotstar** | `in.startv.hotstar` | Premium unlock, remove live/pre-roll ads, enable screenshots (`FLAG_SECURE` & `SurfaceView`), force HDR10, bypass signature check, enable screen mirroring, disable notification prompt. |
| **CapCut** | `com.lemon.lvoverseas` | Unlock Premium/VIP/Pro gates, remove export watermark & outro, bypass signature checks, neutralize Play Billing, block telemetry & trackers. |
| **Crunchyroll** | `com.crunchyroll.crunchyroid` | Onmitsu runtime suite: Picture-in-Picture, ASS subtitle style & margin override, player gestures, playback speed, auto-skip segments, seek interval, screen & orientation lock, hide maturity rating/Cast/promos, allow screenshots, skip splash, background service & offline playback fixes. |

</details>

<details>
<summary><b>💬 Social & Communication (12 App Families / 35 Packages)</b> — <i>Instagram, X, LinkedIn, Pinterest, Discord, Truecaller, Telegram (+22 clients), WhatsApp, TikTok, TikTok Lite, Facebook, Messenger</i></summary>
<br>

| Application | Package Identifier | Key Patch Capabilities |
|---|---|---|
| **Instagram** | `com.instagram.android` | Media downloader (posts, carousels, Reels, Stories, Highlights, profile pictures) with custom save paths; ad removal; anonymous Story, Live, DM, and disappearing media viewing; always show full captions; hide Notes/repost/community notes; fake GPS spoofing; link sanitizer; ghost mode & block screenshot detection. |
| **X (Twitter)** | `com.twitter.android` | Promoted post and ad removal; video and GIF download unlock; sanitize share links; disable timeline auto-refresh; bypass Compose sensitive media blur; block outdated-app prompts; telemetry blocking; Premium upsell removal. |
| **LinkedIn** | `com.linkedin.android` | Anonymous profile viewing; 1-tap media downloader; sanitize share links; bypass `safety/go` redirects; hide suggested posts, promoted jobs, and Premium upsell banners; feed filters; Material You dynamic palette; suppress telemetry. |
| **Discord** | `com.discord` | Revenge client mod loader (`revenge.min.js`) with non-blocking cached startup, JS-to-Native `RevengeBridge`, custom themes, custom fonts, Material You system colors, and React Native developer support. |
| **Truecaller** | `com.truecaller` | Enable Premium, disable banner/interstitial/V2 ads, disable telemetry, disable update prompts, disable call button haptics. |
| **Telegram & Clients** | `org.telegram.messenger` (+22 clients) | Local Premium, in-app NexFusion settings, disable sponsored messages, allow content & story saving, hide seen/typing/story views/online status, prevent secret media self-destruct, dimmed deleted message markers, boost download/upload speed, hide update prompts. Supports Telegram, Web, Beta, Plus Messenger, Cherrygram, exteraGram, exteraGram Beta, AyuGram, Forkgram, ForkClient, Nekogram, NekoX, Nagram, Nagram X Fork, Momogram, iMe, Nicegram, Telegraph, Turrit, OctoGram, OwlGram, Telega, and X Plus. |
| **WhatsApp** | `com.whatsapp` | In-app NexFusion settings, Ghost mode, freeze last seen, hide typing/recording/read receipts/status view/delivered ticks, disable view once, anti-disappearing & anti-revoke messages/statuses, edited message history, DND & block calls, download view once/status/profile photo, HD media, translate chat/messages, Material You & AMOLED theming with floating navigation bar and JSON theme import/export, block ads, anti-ban & Play Store installer spoofing. |
| **Pinterest** | `com.pinterest` | Download highest-quality images and videos; remove sponsored pins and ads; sanitize share & copied links; disable tracking & advertising ID; suppress email prompts; hide comments and search history. |
| **TikTok** | `com.zhiliaoapp.musically` / `com.ss.android.ugc.trill` | Download videos & images without watermark, Feed Ad Blocker & Content Filter, SIM & Region Bypass, Clean Share Links, Bypass Mandatory Login, Allow Screenshots, Show Seekbar, Remember Playback Speed, Stop Video Looping, Auto-Pause First Video, Force Auto Scroll, Video Fit Mode, Custom Offline Videos Limit, Show Exact Counts & Author Region, Remember Clear Display, High Refresh Rate Playback, System Font, Hide Coin & Rewards. |
| **TikTok Lite** | `com.tiktok.lite.go` | Download without watermark, Feed Ad Blocker & Content Filter, SIM & Region Bypass, Clean Share Links, Bypass Mandatory Login, Show Seekbar, Remember Playback Speed, Stop Video Looping, Auto-Pause First Video, Force Auto Scroll, Video Fit Mode, Suppress Popups & Prompts, Disable Watch History & Telemetry, Hide Coin & Rewards. |
| **Facebook** | `com.facebook.katana` | Facebook-styled in-app NexFusion settings, hide sponsored posts/reels/stories/Marketplace/search/profile ads, disable Audience Network & ad telemetry, hide suggested/AI posts, download photos/videos/Reels/Stories, anonymous story viewing & no reel watch history, hide typing & read receipts, sanitize links, external browser, AMOLED black theme. |
| **Messenger** | `com.facebook.orca` | Hide read receipts & typing indicator, anonymous story viewing, save stories & voice messages, keep unsent messages, allow screenshots & block screenshot detection, keep chat pop-ups, fix chat head videos, original quality photos, disable analytics, hide People You May Know/stories/Meta AI/badges, longer notes, AMOLED dark theme, high refresh rate. |

</details>

<details>
<summary><b>📄 Productivity, Reading & Utilities (8 Targets)</b> — <i>NokoPrint, WPS Office, ReadEra, Adobe Scan, 1DM, Proton VPN, 1.1.1.1, Pydroid 3</i></summary>
<br>

| Application | Package Identifier | Key Patch Capabilities |
|---|---|---|
| **NokoPrint** | `com.nokoprint` | Block ads & trackers, remove extra files/stores, stop background sync, printer-compatible connections, skip welcome screen. |
| **WPS Office** | `cn.wps.moffice_eng` | Unlock Premium & VIP, MicroG Auth & Play Services bypass. |
| **ReadEra** | `org.readera` | Remove Premium upgrade nags and keep TTS background listening active. |
| **Adobe Scan** | `com.adobe.scan.android` | Remove ads, tracking, and attribution; bypass Adobe Auth/IMS sign-in gates; use system font. |
| **1DM: Browser & Video Download** | `idm.internet.download.manager` | Remove ads, Appodeal SDK, consent gates, and 1DM+ promotional banners; rename to IDM+. |
| **Proton VPN** | `ch.protonvpn.android` | Suppress upgrade prompts, unlock NetShield UI toggles, enable Guest Mode, disable telemetry and observability workers. |
| **1.1.1.1** | `com.cloudflare.onedotonedotonedotone` | Spoof WARP+ Unlimited account tier in UI, disable telemetry, and optionally bypass SSL certificate pinning. |
| **Pydroid 3** | `ru.iiec.pydroid3` | Unlock Premium features, disable Firebase Analytics tracking, and apply AMOLED dark theme. |

</details>

---

## Getting Started

1. **Install Module:** Download and install `NexFusion.apk` from the [Releases](https://github.com/Xposed-Modules-Repo/io.github.a092devs.nexfusion/releases) tab or LSPosed Manager.
2. **Enable in LSPosed:** Enable the NexFusion module in your LSPosed framework.
3. **Open NexFusion:** Launch the app, go to the **Patches** tab, and install **`NexFusion Patches`** (`a092devs/Nexfusion-Patches`) and/or **`NexFusion Extras`** (`a092devs/NexFusion-Extras`).
4. **Configure Scope & Hooks:** Return to the **Home** tab to configure options for your installed apps. Grant LSPosed scope when prompted.
5. **Restart Target Apps:** Force-stop and reopen target apps for the in-memory hooks to take effect.

---

## Links & Community

- **Source Code**: [github.com/a092devs/NexFusion](https://github.com/a092devs/NexFusion)
- **Core Patch Bundle**: [github.com/a092devs/Nexfusion-Patches](https://github.com/a092devs/Nexfusion-Patches)
- **Extras Patch Bundle**: [github.com/a092devs/NexFusion-Extras](https://github.com/a092devs/NexFusion-Extras)
- **Telegram Channel**: [@nexfusion](https://t.me/nexfusion)
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/a092devs/NexFusion/issues)
