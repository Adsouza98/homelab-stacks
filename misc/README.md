# Misc Stack

A collection of utility and monitoring services for the homelab, including music streaming, disk health monitoring, and IPTV streaming.

## Services

### Muse
**Discord Music Bot** — Music streaming for Discord with support for YouTube and Spotify.

- **Image**: `ghcr.io/museofficial/muse:2.11.5`
- **Restart Policy**: Always
- **Config Path**: `/mnt/Starlink/Stacks/homelab-stacks/misc/configs/muse`

#### Required Environment Variables
- `DISCORD_TOKEN` — Discord bot token for authentication
- `YOUTUBE_API_KEY` — YouTube API key for music search/streaming
- `SPOTIFY_CLIENT_ID` — Spotify application client ID
- `SPOTIFY_CLIENT_SECRET` — Spotify application client secret

#### Setup
Ensure credentials are configured in `misc.env` or your environment before starting.

---

### Scrutiny
**Disk Health Monitoring** — Real-time monitoring and tracking of disk health using SMART data.

- **Image**: `ghcr.io/analogj/scrutiny:v0.9.2-omnibus`
- **Container Name**: `scrutiny`
- **Restart Policy**: No automatic restart (manual restart required)

#### Ports
| Port | Service |
|------|---------|
| 9090 | Web UI |
| 8086 | InfluxDB Admin Interface |

#### Monitored Devices
Monitors all 12 drives in the system:
- `/dev/sda` through `/dev/sdm` (excluding `/dev/sdl`)

#### Volumes
- `./config:/opt/scrutiny/config` — Configuration files
- `./influxdb:/opt/scrutiny/influxdb` — Time-series database for historical data
- `/run/udev:/run/udev:ro` — Udev rules for drive detection

#### Capabilities
- `SYS_RAWIO` — Required for SMART data access

#### Access
Visit `http://<host>:9090` to view disk health dashboards and alerts.

---

### Threadfin
**IPTV/TV Streaming Server** — M3U/XMLTV-compatible streaming server for IPTV playlists and EPG.

- **Image**: `fyb3roptik/threadfin:1.2.37`
- **Container Name**: `threadfin`
- **Restart Policy**: Unless stopped

#### Ports
| Port | Service |
|------|---------|
| 34400 | Web UI & API |

#### Environment
- `PUID=568` — Process user ID
- `PGID=568` — Process group ID
- `TZ=America/Toronto` — Timezone

#### Volumes
- `/mnt/Starlink/Stacks/homelab-stacks/misc/configs/threadfin/conf` — Configuration and playlist data
- `/mnt/Starlink/Stacks/homelab-stacks/misc/configs/threadfin/temp` — Temporary files and cache

#### Access
Visit `http://<host>:34400` to configure playlists and access the IPTV interface.

---

### Tesla Take The Wheel

YouTube and Plex media relay with per-user accounts and a canvas/WebCodecs player. The NAS remuxes both sources into one fragmented MP4 so the Tesla browser can keep drawing on a canvas after the car leaves Park. It does not play through a `<video>` element, which the car pauses in Drive. 2.0.0 adds Cast: the car shows a six-character code, and a phone signed in as the same account can send a video file, a link, or the camera. Nothing extra is installed on the phone. 2.1.0 adds a Cabin player layout beside the original Classic bar. Classic stays the default. Cabin is chosen under Settings → Player layout, uses larger touch targets, and moves the picture settings behind More when the browser window is shorter than 640px. 2.2.0 browses YouTube as rows and opens a row's name — Plex or YouTube — as a vertical category that keeps loading as you scroll. 2.3.1 keeps the right-hand clock on the full duration while a scrub moves the left-hand clock, and playback starts there on release. 3.0.0 adds Twitch and Kick. Twitch sign-in shows followed channels that are live. Kick has no follow list, so sign-in unlocks the live directory and channel lookup. 3.1.0 adds Home, Popular, and Categories on both. Twitch Home lists followed channels, with latest broadcasts and clips when they are offline. Kick still has no follows, clips, or past streams, so its Home is the most-watched live channels. 3.2.0 can shuffle every episode of a Plex show, or one season, and keeps playing the shuffled queue. Each movie or TV library lists Collections directly under Recently added. 3.2.1 fits the five home tiles in the windowed and fullscreen Tesla browser, ignores a tap that is not a drag on the progress bar, and keeps YouTube audio with the picture after a seek. 3.3.0 adds a Shorts tab and leaves Shorts out of the other YouTube pages unless Settings → YouTube account → Show Shorts on YouTube pages is on. Search still mixes Shorts with longer videos. 3.3.1 logs the account, the page, play, pause, seek, quality, and player errors. The stack sets `TTW_LOG_LEVEL=debug`, so API timings are included too. Thumbnail and static-file requests stay quiet. 3.3.3 resumes an H.264 file by seeking it directly. A saved position no longer waits on Plex's transcoder, which is what timed out on VisionQuest while The Body played from the start. 3.3.4 reads a subtitle track out of the file instead of waiting for Plex to convert it. 3.3.5 clears the subtitle line when captions are turned off, including after that cue ends and after a seek. 3.3.6 uses the YouTube video's own captions and hides CC when a video has none. Twitch and Kick do not show CC. 3.3.7 keeps the player bar inside the screen, so the duration and More are not cut off on the right. A short window folds picture controls behind More instead of clipping them. 3.3.8 keeps the pitch the same when playback speed changes, instead of shifting it and warning that it will. 3.3.10 adds YouTube Premium's Skip button: on a Premium account it appears on the picture for a few seconds over a stretch most viewers skip, then goes away. Turn it on under Settings → YouTube account if the account menu does not say Premium. 3.3.11 uses YouTube's own Jump ahead marker, so the button shows at the same moment as on the phone and lands on the same second. 3.3.12 drops the YouTube Premium checkbox. The marker is public, so Jump ahead shows on any YouTube video. 3.3.13 puts that button in the bottom-right corner and leaves it up until the jump point, or for 30 seconds, whichever comes first. 3.3.14 makes one tap on Jump ahead skip immediately, without bringing the controls up. A tap anywhere else still does. 3.4.0 adds the same button to Plex, labeled the way Plex prompts (Skip Intro, Skip Credits, Skip Commercial) and only for a Plex Pass account. 3.4.1 actually shows that button during Plex playback. 3.5.0 adds Prev and Next on a Plex episode, including one started from the home screen. The first and last episode say so. 3.5.1 writes the Plex playhead back to the server so another Plex app can resume. YouTube does not allow an app to do that. 3.5.2 keeps the picture centered when the Tesla browser is expanded to full screen. 3.6.0 suggests titles while a Plex or YouTube search is typed, and keeps that list above the on-screen keyboard. 3.7.0 remembers the Plex or YouTube video that was playing, and a refresh opens it again a few seconds back. Back clears it. Live streams are not remembered. 3.8.0 adds Release notes on the Settings version block. The list opens over the page, covers this major version and the one before it, and loads older versions as you scroll. 3.8.1 is test-only. 3.8.2 adds Plex request timeouts and friendly error messages. 3.8.3 fixes Plex search results overflowing the page and enlarges Settings touch targets. 3.8.4 fixes the YouTube idle page in the windowed browser. 3.8.5 is test-only. 3.8.6 is a CI-only optional release webhook, using GitHub Actions secrets in the Tesla Take The Wheel repository only, with no app, compose, or env changes. Nothing in 3.8.1 through 3.8.6 adds env vars, ports, volumes, or runtime config since 3.8.0. 3.9.0 adds chapter selection on YouTube and Plex: the seek bar splits at chapters, the chapter name shows while scrubbing, a Chapters button and a horizontal chapter strip appear, and a tap on a chapter jumps there. The -30s and +30s buttons are removed on every source. Double-tap left or right still seeks 10 seconds. Plex progress write-back and resume still work. 3.9.1 is CI-only: a hardened flaky headless Chrome test, and GitHub Actions moved to Node 24, with no app change. 3.9.2: Plex now gets the paused state as soon as you pause, including while the video is still starting (TTW-7). 3.9.3: Adds live-smoke tests for chapter selection and double-tap seek (TTW-8); the app itself is the same as 3.9.2. 3.9.4: test-only (TTW-8 and TTW-9). The live check for a video with no chapters now uses Big Buck Bunny because 'Me at the zoo' gained chapters, and the double-tap ±10s checks now pause first so normal playback isn't mistaken for a seek; the app itself is unchanged from 3.9.3. 3.9.5: tapping the picture to close the Chapters strip no longer resumes a paused video or moves the playhead (TTW-10). A paused video stays paused and a playing one keeps playing. Unlike 3.9.4, this is an app fix. Nothing in 3.9.0 through 3.9.5 adds env vars, ports, volumes, or runtime config. 3.10.0: dragging the YouTube seek bar shows a preview of the frame you'll land on (the frame, the target time, and the chapter name). Chapter thumbnails are larger, 160x90 instead of 64x36, and Plex chapter thumbnails grow too. Videos with no storyboard (livestreams, some uploads) show just the time and chapter name. The Tesla Take The Wheel repository also gained GitHub issue forms, which has no runtime effect. Nothing in 3.10.0 adds env vars, ports, volumes, or runtime config. 3.11.0: in-app bug reports via a four-finger 4-second hold, and feature requests via Settings > Version > Request. Reports are written on the existing data volume under `reports/<id>/` and deleted after 90 days. Optional `TTW_REPORT_WEBHOOK_URL` is where a short notice is POSTed when a report is stored. Optional `TTW_REPORT_WEBHOOK_KEY` is sent as `Authorization: Bearer` and used to sign the body with `X-Hub-Signature-256`. Both are optional and set in the Portainer stack env. No new volume and no new ports. 3.11.1: test-only patch (the live check now waits for the home screen before the four-finger hold), no runtime change. 3.11.2: own logo and favicon (a red steering wheel with a play button) for the browser tab and the home-screen icon, served at /icon.svg, /icon-192.png, /apple-touch-icon.png and /favicon.svg; the image carries a dev.dozzle.icon label so Dozzle shows the icon automatically, with no config changes. 3.12.0: Settings > People who can use this relay lets the owner manage users and a per-person report quota. Bugs and feature requests share one 24-hour quota (Unlimited, 0, or a number); new users start at 3. The owner is always unlimited and is excluded from the relay-wide cap, which defaults to 10. Remove confirms and warns that Plex, YouTube, Twitch, and Kick links are deleted. Add and Reset password set a temporary password of at least 6 characters; reset signs the user out and forces a password change. Rename keeps the account. Disable and Enable turn sign-in off and on without deleting those links, and the owner cannot disable or remove their own account. The publish step now computes the version bump from every pull request merged since the last tag. No new env vars, ports, volumes, or config. 3.13.0: two-finger pinch zooms videos from 1x to 4x, drag pans, and a double-tap resets. The volume slider moves into the player's More sheet. No new env vars, ports, volumes, or config. 3.14.0: an in-app picture-in-picture player. A PiP button shrinks the video into a small window that keeps playing while you browse Home, Plex, YouTube, Twitch, Kick, search, a library, or Settings; drag to move (snaps to the nearest corner), pinch to resize, tap to return to full screen; works for Plex, YouTube, Twitch, and Kick. PiP position and size are stored in the browser only (no server storage). No new env vars, ports, volumes, or config. 3.14.1: Opening a Plex smart collection (for example Christopher Nolan Collection or Newly Released Collection) used to show an empty page saying "Nothing in here." It now lists its titles. Hand-made collections are unchanged. No new env vars, ports, volumes, or config. 3.15.0: Tapping a Plex poster now opens a detail sheet (art, title, season and episode, summary, time left) instead of playing right away. Resume, Start over, or Play starts it; Close or a tap outside dismisses it. Partly watched posters show a red progress bar, and posters without art show the title. A show with one season opens straight to its episodes, and the extra Shuffle button on that season is gone. No new env vars, ports, volumes, or config. 3.15.1: In a windowed Tesla browser, the report sheet (Report a bug or idea) now keeps Send and Cancel on screen, and the form scrolls if it is taller than the window. Before, Send could sit below the edge. Also includes test-only fixes to the live smoke suite (the volume check after Back and the one-season check); the app itself is unchanged by those. 3.15.2: Player polish. More opens a solid sheet with Sound (volume) and Picture (quality, speed, display, brightness, black & white) sections. On live streams, LIVE is a status and Back to live appears only when you're behind. Readability is better (a top fade, a lighter Picture label, easier-to-grab sliders and seek bar), there's a zoom reset hint, the main controls are icons, a Starting state shows while a video loads, and the captions menu is clearer. Pinch zoom, the four-finger report hold, and double-tap skip are unchanged. Register `https://ttw.juniorchange.com/api/twitch/oauth/callback` and `https://ttw.juniorchange.com/api/kick/oauth/callback` on those apps, then set the four `TTW_TWITCH_*` and `TTW_KICK_*` variables and redeploy. 3.15.3: Choosing a Plex subtitle in the CC menu now checks that row right away, even while Plex is still loading the lines, and reopening CC shows the same row. If the lines don't load, the check reverts and the error still shows; a slow response is retried once before that error. 3.15.4: Picture-in-picture opens at about 480x270 with a border and shadow. Pages scroll so the last row stays clear of it, and when snapped to the top it sits below the title. The Plex header shows the server name and connection type, with the address moved under Settings. Posters in a row share a top edge (Twitch and Kick too), the Plex home banner is about half the screen, and in-progress titles show episode, year, minutes left and a red bar. Navigation targets are bigger, with a red underline on the current page. Twitch and Kick match YouTube margins. Search is one wide field with at most four suggestions and no spellcheck. Offline channels are round pictures in one row, and empty searches give a hint. Cast puts the code beside the picture with a pulsing dot while it waits. No new env vars, ports, volumes, or config. 3.15.5: Disconnect is no longer in the side menu and stays in Settings under each account, asking before it unlinks (Cancel is the default; Plex says Unlink). The side menu closes when you open a page, scrolls if taller than the window, and keeps Settings at the bottom. Home is first and marked only on Home, and Plex, YouTube, Twitch, Kick and Cast use the same icons as the Home cards. Twitch and Kick menus list Home, Popular and Categories like the page. In the small windowed view, pinch makes the picture-in-picture window bigger again. No new env vars, ports, volumes, or config. 3.15.6: Release notes open with the running version expanded and older versions collapsed until tapped, and the list fades at the top and bottom. The button says "You're on the latest version" when the page matches the running relay, otherwise "Load the latest version". Each version shows its publish time in the browser's local time, and Settings > Version shows it for the running version. The publish time is saved into the image at build time, so the car makes no GitHub calls. The feature button now says "Request a feature". No new env vars, ports, volumes, or config. 3.15.7: Playback, Accounts, Diagnostics and You jump links sit under the title and stay on screen while scrolling. Diagnostics stays collapsed until opened, its checks share one button style, Kill sessions is last under a divider and asks first, and one line says Server tools OK or names the missing tool. Setting descriptions are larger, the buffer slider is wider, and tapping an option card selects it. The video method is under Advanced: video method. Change password is a button. YouTube notes it is read-only, and the Shorts note says where Shorts stay visible. Saved settings keep the same names and values. No new env vars, ports, volumes, or config. 3.15.8: When you choose a subtitle, the player waits for the lines even when Plex is slow the first time. Before, a cold Plex subtitle load was cut off at 8 seconds and showed "Plex took too long to answer", then worked on the next try. The subtitle row stays checked while the lines load. Signed out, a four-finger hold still does not open Request. No new env vars, ports, volumes, or config. 3.15.9: Kick live cards show their pictures again. They had shown a broken-image mark since 3.15.7 because Kick's list now returns the thumbnail as an object. If a card picture can't load, Plex, YouTube, Twitch and Kick cards show the channel picture or a plain placeholder instead of a broken image. Search suggestions close when you search, stay closed while results are on screen, and open again when you type. No new env vars, ports, volumes, or config. 3.15.10: The picture-in-picture window now starts at about 480x270 on a full screen and smaller in a windowed browser, at most about a third (roughly 35%) of the width. A larger size the browser had saved comes back down. Pinch still grows it, up to about 60% of the width, and a drag still moves it. Snapped to the top left, the window moves to a free corner when it would cover the title, the summary, or Resume and Start over. No new env vars, ports, volumes, or config. 3.15.11: The side menu has a Close button at the top. Close, a tap on the dimmed page, or Escape dismisses it. It overlays the page the same way in a windowed browser and on the full screen, so the page no longer shifts aside on the full screen. Opening it starts at the top. Rows are named All sources and YouTube, Twitch, Kick, and Plex home, so there are no longer two rows named Home, and each row has its own icon. Playlists show five, then Show all. A section name stays put while the list scrolls. In a windowed browser the menu is a bit narrower. Twitch and Kick channel pages use the same menu. No new env vars, ports, volumes, or config. 3.15.12: A Plex title opens on its artwork with Close on the picture. Under the name are the year, the rating, the running time, and a short summary. Resume, showing the time you left off, and Start over appear when you've already started it; otherwise Play is the only button. A red progress bar shows on the title and on the poster. Nothing plays until you tap a button. Season episodes use their own picture, or the show poster if that picture is missing. Cards read E1 · Title, with the running time and a progress bar when started. No new env vars, ports, volumes, or config. 3.15.13: More fits the window, scrolls, and fades at the bottom so Black & white stays reachable. Volume stays in More. Bright is a longer slider on the bar and full width inside More. Back is a button and Info is labelled. The Settings chip for the current section fills in white, and Version is one of the chips. Diagnostics, Advanced, and Server address show a chevron and rows are easier to tap. "You're on the latest version" is a status line with a check, not a button. Setting descriptions line up with their labels. An offline channel's name sits on its picture. A report with an empty summary says "Add a summary to send", and Close is an icon. No new env vars, ports, volumes, or config. 3.15.14: Plex Movies and TV Shows load more titles as you scroll (small pages, until the library ends), with one shared loader under Plex, YouTube, Twitch and Kick lists and a Retry for a failed page. No new env vars, ports, volumes, or config. 3.15.15: Adds a Go to series button on a Plex TV episode's title sheet (next to Play, Resume, Start over) that opens the show so you can pick another season or episode. Movies and the show page don't show it. No new env vars, ports, volumes, or config. 3.15.16: YouTube videos that hit YouTube's "confirm you're not a bot" check can play when an optional cookies file is mounted. The cookies file stays in the existing TTW config dir (`configs/tesla-take-the-wheel/uTubeCachedCookies/youtube-cookies.txt`, git-ignored by the existing `misc/configs/` rule; use a spare Google account; the app copies the file to a temp path and does not write it). 3.15.17: If a video never starts, the player says Can't start this video. The stream didn't start. You can try again, or go back ([Adsouza98/teslatakethewheel#128](https://github.com/Adsouza98/teslatakethewheel/issues/128)). 3.15.18: YouTube cookies are re-enabled (rollout step 2) ([Adsouza98/teslatakethewheel#138](https://github.com/Adsouza98/teslatakethewheel/issues/138)). A missing, bad, or expired cookies file now falls back to playing without cookies. The startup log shows `mode: cookies` or `mode: no cookies`. Removing the `TTW_YOUTUBE_COOKIES` env line turns cookies off. The cookies file stays on disk. 3.15.19: While the controls are up, the current YouTube chapter name shows next to the elapsed time. Jumping to a chapter keeps the picture instead of showing Starting. The chapter list is easier to read ([Adsouza98/teslatakethewheel#130](https://github.com/Adsouza98/teslatakethewheel/issues/130)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. Rolled back to 3.15.18 while 3.15.19 live-smoke failures were investigated. 3.15.20 is pinned: Twitch, Kick, and YouTube HLS playback works again. 3.15.19 broke those streams because ffmpeg 9.1 rejected `-thread_queue_size` before `-i` (exit 234, HTTP 502) ([Adsouza98/teslatakethewheel#144](https://github.com/Adsouza98/teslatakethewheel/issues/144), [Adsouza98/teslatakethewheel#145](https://github.com/Adsouza98/teslatakethewheel/pull/145)). This replaces the 3.15.18 rollback. YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.21 is pinned: the Plex title sheet now shows a short summary and runtime, plus Resume (with time left) and Start over buttons ([Adsouza98/teslatakethewheel#131](https://github.com/Adsouza98/teslatakethewheel/issues/131), [Adsouza98/teslatakethewheel#143](https://github.com/Adsouza98/teslatakethewheel/pull/143)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.22 is pinned: a build-only fix with no playback change. The Docker base image is pinned by version and digest (Node 22.23.5 on Alpine 3.25, the same base 3.15.20 was built from), so a rebuild can't swap ffmpeg the way it did in 3.15.19. ffmpeg stays 9.1. CI checks the image's node/ffmpeg/yt-dlp versions against docker/tool-versions.json and runs the ffmpeg tests with the image's own binary. The startup log now names the ffmpeg version, so after deploy the `tools:` line should read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#146](https://github.com/Adsouza98/teslatakethewheel/issues/146), [Adsouza98/teslatakethewheel#144](https://github.com/Adsouza98/teslatakethewheel/issues/144), [Adsouza98/teslatakethewheel#147](https://github.com/Adsouza98/teslatakethewheel/pull/147)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.23 is pinned: a test-only release with no playback change. The post-release Twitch check can start any live channel, not only followed ones, and waits for the next run if nothing is live. Kick does the same when its live list is empty. Each Tesla screen is checked on its own, inside a 15-minute limit. The 3.15.22 ffmpeg pin (ffmpeg 9.1) carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#148](https://github.com/Adsouza98/teslatakethewheel/issues/148), [Adsouza98/teslatakethewheel#149](https://github.com/Adsouza98/teslatakethewheel/pull/149)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.24 is pinned: a Plex fix. Stretch now fills the screen. Wide movies stored in a 16:9 frame with black bars used to keep about 77px bars on a windowed Model 3/Y (773x601); Stretch now uses the picture inside the bars and fills top to bottom. Letterbox and Zoom are unchanged. Stretch measures the bars on a small 32x180 copy a few times when a video opens or after a seek, not on every frame. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#150](https://github.com/Adsouza98/teslatakethewheel/issues/150), [Adsouza98/teslatakethewheel#151](https://github.com/Adsouza98/teslatakethewheel/pull/151)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.25 is pinned: a test-only release with no playback change. The live-smoke YouTube chapter check no longer waits for a chapter card named Overlook (which timed out on all four Tesla profiles); it reads the chapter list the player loaded and measures the longest title in that list. It still opens the chapter list and jumps to a chapter on every Tesla screen. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#156](https://github.com/Adsouza98/teslatakethewheel/issues/156), [Adsouza98/teslatakethewheel#157](https://github.com/Adsouza98/teslatakethewheel/pull/157)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.26 is pinned: a test-only release with no playback change. The live-smoke YouTube chapter check now waits up to 20 seconds for the tapped chapter's name to appear beside the clock after a seek, instead of reading it while the restarted stream is still loading. It still requires that exact chapter on all four Tesla profiles. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#156](https://github.com/Adsouza98/teslatakethewheel/issues/156), [Adsouza98/teslatakethewheel#159](https://github.com/Adsouza98/teslatakethewheel/pull/159)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.27 is pinned: a CI-only release with no playback change. Nothing changes in the app; a video plays the same way. Failed live-smoke and browser-test runs now keep only failure screenshots and the summary JSON, for 1 day, instead of the full HTML report, trace zips, and videos. Profile and combined live summaries are kept for 3 days. This keeps GitHub Actions storage from filling up. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#160](https://github.com/Adsouza98/teslatakethewheel/pull/160)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.28 is pinned: a YouTube video no longer jumps to Finished a few seconds after starting when the same video is open in more than one place. The relay now shares one playback for simultaneous opens instead of stopping the oldest. If the picture drops out well before the end, playback retries once from that moment, and if it drops again the player says the video stopped early. A normal ending still says Finished ([Adsouza98/teslatakethewheel#164](https://github.com/Adsouza98/teslatakethewheel/pull/164), [Adsouza98/teslatakethewheel#161](https://github.com/Adsouza98/teslatakethewheel/issues/161), [Adsouza98/teslatakethewheel#156](https://github.com/Adsouza98/teslatakethewheel/issues/156)). CI records yt-dlp 2026.12.12 as the expected version so the release could publish ([Adsouza98/teslatakethewheel#165](https://github.com/Adsouza98/teslatakethewheel/pull/165)). The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1`. YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.29 is pinned: a title or chapter name that doesn't fit its line now scrolls slowly back and forth so the whole thing can be read, and a name that fits stays still. This covers the player title for every source, the chapter name next to the time, and the names in the chapter list. It pauses before moving and at each end. With reduced motion on, the name stays cut off as before ([Adsouza98/teslatakethewheel#169](https://github.com/Adsouza98/teslatakethewheel/pull/169), [Adsouza98/teslatakethewheel#158](https://github.com/Adsouza98/teslatakethewheel/issues/158)). The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1`. YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.30 is pinned: a CI and build-only release with no change to how video plays. The image now installs the yt-dlp version recorded in `docker/tool-versions.json` instead of pip's latest at build time. ffmpeg still comes from Alpine and is checked after the build, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1`. A weekly workflow opens a patch PR when PyPI has a newer yt-dlp. Test artifacts upload only on failure, and a full artifact store no longer fails a run ([Adsouza98/teslatakethewheel#170](https://github.com/Adsouza98/teslatakethewheel/pull/170)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.31 is pinned: the player's zoom line ("Zoom 2× · tap to reset") used to stay on the picture; it now fades about two seconds after the last pinch or drag, the picture stays zoomed, and Display still says Zoomed. Another pinch or drag brings it back; tap it before it fades or double-tap the picture to return to fit. Same for Plex, YouTube, Twitch, and Kick. With reduced motion it disappears without a fade. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#171](https://github.com/Adsouza98/teslatakethewheel/pull/171)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.32 is pinned: a test-only release with no playback change. Nothing changes in the app and playback is the same. The live Twitch e2e checks (the pause check and the LIVE-status check) used to fail whenever no followed channel was live; they now report skipped instead. A Twitch error still fails them, and when a followed channel is live they run the same as before. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#172](https://github.com/Adsouza98/teslatakethewheel/pull/172)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.33 is pinned: Play, captions, and the seek bar now respond while a video is still loading: the loading screen stays on the picture, and a tap on a control reaches that control. If the video never starts, Retry and Back still work, and a tap on another control is no longer lost on that screen. Frontend only. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#173](https://github.com/Adsouza98/teslatakethewheel/pull/173), [teslatakethewheel issue 162](https://github.com/Adsouza98/teslatakethewheel/issues/162)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config. 3.15.34 is pinned: Jumping inside a video (a chapter jump, or a 10 second double-tap while paused) keeps the picture instead of flashing Starting, and a paused double-tap now seeks from the time shown on screen (it was landing 5 seconds off). Starting still shows on first open, title change and failed start. A small spinner shows on the round button while a jump catches up. The live-site tests for the Twitch LIVE badge and the Plex Guest start now wait for the picture and still fail on errors. The ffmpeg pin carries over, so after deploy the `tools:` line should still read `ffmpeg=ok 9.1` ([Adsouza98/teslatakethewheel#177](https://github.com/Adsouza98/teslatakethewheel/pull/177)). YouTube cookies stay enabled. No new env vars, ports, volumes, or config.

Source: [Adsouza98/teslatakethewheel](https://github.com/Adsouza98/teslatakethewheel), a fork of [rafiknassif/teslatakethewheel](https://github.com/rafiknassif/teslatakethewheel). The image is published by this fork's GitHub Action, not the upstream repository.

- **Image**: `ghcr.io/adsouza98/teslatakethewheel:3.15.34` (linux/amd64). Do not use `latest` in this stack.
- **Container name**: `tesla-take-the-wheel`
- **User**: `568:568` (Compose `user`; the image has no `PUID`/`PGID`)
- **Restart**: unless stopped
- **Port**: `${TTW_BIND_IP:-0.0.0.0}:${TTW_PORT:-8096}:8080`
- **Data**: `/mnt/Starlink/Stacks/homelab-stacks/misc/configs/tesla-take-the-wheel` mounted at `/app/data`. In-app bug reports and feature requests are stored on this existing volume under `reports/<id>/` and deleted after 90 days. No extra volume.
- **Memory limit**: 2 GiB, so a last-resort libx264 session cannot exhaust the 32 GB host

The tag is pinned for Portainer Git polling. Renovate's Misc Stack rule includes `teslatakethewheel`. The fork bumps `package.json` on every merged pull request and publishes that version; this stack follows the tag, not `latest`.

#### Portainer

1. Prepare the data directory. For a new directory without a custom ACL:

   ```bash
   mkdir -p /mnt/Starlink/Stacks/homelab-stacks/misc/configs/tesla-take-the-wheel
   chown 568:568 /mnt/Starlink/Stacks/homelab-stacks/misc/configs/tesla-take-the-wheel
   chmod 700 /mnt/Starlink/Stacks/homelab-stacks/misc/configs/tesla-take-the-wheel
   ```

   On an existing directory, stop the container first and apply 568:568 to the files inside as well (`users.json` and `users/<id>.json`), or grant the same access through the dataset ACL.

2. Update the Git-backed **misc** stack from `misc/compose.yaml`. Optional environment:

   | Variable | Default | Purpose |
   |----------|---------|---------|
   | `TTW_PORT` | `8096` | Published host port |
   | `TTW_LOG_LEVEL` | `debug` | `error`, `info`, or `debug`. `info` is sign-in, pages, playback, and errors. `debug` adds API timings. Thumbnail requests stay quiet. Recreate the container after changing it. |
   | `TTW_BIND_IP` | `0.0.0.0` | Host interface. NPM is another stack, so do not bind only `127.0.0.1`. |
   | `TTW_BEHIND_PROXY` | `0` | Set to `1` only after port 8096 is reachable solely from the proxy. |
   | `TTW_YOUTUBE_CLIENT_ID` | Empty | Google OAuth Web client ID |
   | `TTW_YOUTUBE_CLIENT_SECRET` | Empty | Matching client secret |
   | `TTW_TWITCH_CLIENT_ID` | Empty | Twitch application client id from dev.twitch.tv |
   | `TTW_TWITCH_CLIENT_SECRET` | Empty | Matching Twitch secret |
   | `TTW_KICK_CLIENT_ID` | Empty | Kick application client id from the Developer tab |
   | `TTW_KICK_CLIENT_SECRET` | Empty | Matching Kick secret |
   | `TTW_OPENSUBTITLES_API_KEY` | Empty | OpenSubtitles.com API key. CC still works for tracks already on the file without it. |
   | `TTW_OPENSUBTITLES_USERNAME` | Empty | OpenSubtitles account, needed to download a searched subtitle |
   | `TTW_OPENSUBTITLES_PASSWORD` | Empty | That account's password |
   | `TTW_REPORT_WEBHOOK_URL` | Empty | Optional. Where a short notice is POSTed when an in-app bug report or feature request is stored. Set in the Portainer stack env. |
   | `TTW_REPORT_WEBHOOK_KEY` | Empty | Optional. Sent as `Authorization: Bearer` and used to sign the body with `X-Hub-Signature-256`. Set in the Portainer stack env. |

   The GHCR package is private. In Portainer, add a `ghcr.io` registry for `adsouza98` with a token that has `read:packages`.

3. Open `http://<NAS-IP>:8096` and create the admin account before exposing the hostname. Each person links their own Plex account and YouTube account. Back up `/app/data` and do not commit it. Keep the host path stable across image pulls; credentials are not in the image.

#### HTTPS

The Tesla browser will not open a private address. In Nginx Proxy Manager, proxy the public hostname with HTTP to the NAS LAN IP on port 8096 and enable SSL. Forward `Host`, `X-Forwarded-Host`, and `X-Forwarded-Proto`. After the firewall limits 8096 to the proxy, set `TTW_BEHIND_PROXY=1` and redeploy. Until then leave it at `0`, or a client that can reach the port can spoof those headers.

Disable response buffering or the car sits on a black screen:

```nginx
proxy_buffering off;
proxy_request_buffering off;
proxy_read_timeout 3600s;
```

#### YouTube

Search works without Google OAuth. For subscriptions and liked videos, enable YouTube Data API v3, create an OAuth **Web application** client, add test users if the consent screen is in Testing, and register:

```text
https://<your-public-hostname>/api/youtube/oauth/callback
```

Set both YouTube variables in Portainer and redeploy. Sign in from Settings on that same hostname. The callback must match the value the app shows.

The health check calls `/api/auth/state`, which does not require a session, so a new container is healthy before the admin account exists.

#### Logs

Use the container Logs panel in Portainer. This stack leaves `TTW_LOG_LEVEL` at `debug`. That records who signed in, which page they opened, what they played, where they seeked, quality changes, player errors, and API timings. Thumbnail and static-file requests are not logged. Query strings, bodies, and authorization headers are not logged. If Portainer already sets `TTW_LOG_LEVEL`, change that value to `debug` or the default in the compose file is ignored. Set it back to `info` when a request trace is no longer needed. Docker rotates at 10 MB and keeps three files.

Playback cost on this host: stream copy and audio-only AAC re-encode are cheap on the i7-4790K. Full `libx264` is the path to avoid.

---

## Quick Start

1. Configure environment variables in `misc.env` (Discord token, API keys)
2. Start all services:
   ```bash
   docker-compose up -d
   ```
3. Access the services:
   - Scrutiny: `http://<host>:9090`
   - Threadfin: `http://<host>:34400`
   - Muse: Runs as Discord bot (invite to server via Discord)

## Configuration

All service configurations are stored in `./configs/`:
```
configs/
├── muse/              # Muse bot data
├── threadfin/
│   ├── conf/          # Playlists and settings
│   └── temp/          # Temporary cache
```

Scrutiny stores its configuration locally in `./config` and time-series data in `./influxdb`.

## Notes

- **Scrutiny** requires privileged access (`SYS_RAWIO`) to read SMART data from all drives
- All services persist their data in mounted volumes for configuration and state preservation
- **Threadfin** and **Muse** use non-root user IDs (UID/GID 568) for security
