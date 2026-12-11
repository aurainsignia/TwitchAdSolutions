# Debugging TwitchAdSolutions

## Opening the Browser Console

### Chrome / Edge
1. Press `F12` or `Ctrl+Shift+J` (Windows/Linux) / `Cmd+Option+J` (Mac)
2. Click the **Console** tab
3. Change from `Default` to `INFO` only to just show our Twitch logs and nothing else.
4. Copy 20+ lines of these debug lines, paste in the Github report. More debug info the better.

### Firefox
1. Press `F12` or `Ctrl+Shift+K` (Windows/Linux) / `Cmd+Option+K` (Mac)
2. Click the **Console** tab
3. Change to `INFO` only to just show our Twitch logs and nothing else.
4. Copy 20+ lines of these debug lines, paste in the Github report. More debug info the better.

### Safari
1. Enable Developer Tools: Settings > Advanced > Show Develop menu
2. Press `Cmd+Option+C`
3. Click the **Console** tab
4. Copy 20+ lines of these debug lines, paste in the Github report. More debug info the better.

## What to Look For

### Startup (should appear on every page load)

```
[AD DEBUG] TwitchAdSolutions vaft v44 loading
[AD DEBUG] Config: ReloadPlayerAfterAd = true, ForceAccessTokenPlayerType = popout, PinBackupPlayerType = true
[AD DEBUG] Window fetch hook installed
[AD DEBUG] GQL headers captured — DeviceId: yes, Auth: yes, Integrity: no
[AD DEBUG] Worker intercepted — injecting ad-block hooks
[AD DEBUG] New stream session — channel: <channel>, API: v2
```

If you don't see `vaft v<number> loading`, the script isn't running. Check your userscript manager or uBO resource override.

### Normal Ad Break (served from a backup, most common)

```
[AD DEBUG] Ad detected — type: midroll, channel: <channel>, signifiers: stitched, stitched-ad, X-TV-TWITCH-AD
Blocking midroll ads (embed) — backup found in 137ms
Finished blocking ads — stripped 0 ad segments
[AD DEBUG] Ad break with ad segments in the playlist (stripped 0; served from backup) — clearing backup, reload follows (backup was committed)
[AD DEBUG] End-of-break reload: embed — flushing MediaSource to prevent A/V desync accumulation
```

This is the ideal case. No reload, no drift correction, no disruption.

### Normal Ad Break (SSAI, segments stripped)

```
[AD DEBUG] Ad detected — type: midroll, channel: <channel>, signifiers: stitched, stitched-ad, X-TV-TWITCH-AD
Blocking midroll ads (embed) — backup found in 773ms
[AD DEBUG] All segments stripped — restoring 1 recovery segments
Finished blocking ads — stripped 16 ad segments
Reloading Twitch player
[AD DEBUG] Post-reload live drift correction: 2.9s behind
[AD DEBUG] Drift correction: catching up at 1.1x
[AD DEBUG] Drift correction complete — resumed normal playback speed
```

Real ad segments were removed. Player reloads after the ad break and catches up to live.

### CSAI Fast Path (no backup switch)

```
[AD DEBUG] Ad detected — type: midroll, channel: <channel>, signifiers: stitched, stitched-ad, X-TV-TWITCH-AD
[AD DEBUG] CSAI fast path — all segments live, skipping backup search
Finished blocking ads — stripped 0 ad segments
[AD DEBUG] Ad break with no ad segments in the playlist (stripped 0; any ad was client-side) — clearing backup without player action
```

Best case — no backup stream switch, no rebuffer gap. The main stream plays uninterrupted.

## Common Issues

### Script not loading

| Console message | Meaning |
|---|---|
| No `[AD DEBUG]` messages at all | Script not injected. Check userscript manager is enabled for twitch.tv |
| `Failed to fetch worker JS — falling back to unmodified worker` | Sync XHR blocked (iOS Safari). Stream plays but ads won't be blocked |
| `CONFLICT: vaft v<X> skipped — another script already active (v<Y>)` | Duplicate scripts installed. Remove one |

### Ads leaking through

| Console message | Meaning |
|---|---|
| `No ad-free backup stream found` | All backup player types also have ads. Ads may show briefly |
| `Ads will leak due to missing resolution info` | Stream resolution not found. Rare edge case |
| `signifiers:` (empty after signifiers:) | Ad detection mismatch. Update to latest version |
| `Ad detected — ... pod: 2 ad(s), 21s filled (1 of 2 marked so far, 15.2s)` | Twitch marks a pod's ads one at a time; the pod's full length (21s here) is known from the first one, so expect the break to run at least that long |
| `CSAI ad request ... with NO break detected — vaft never saw this ad` | A client-side ad was requested for the player with no stream break seen. These play outside the playlist, so vaft cannot block them |
| `CSAI page ad DIRECTORY_BANNER ... outside the player, not a stream ad break` | A banner or browse-page video ad on the directory/following pages (`OUTSTREAM_BROWSE_PAGE_VIDEO` too). Not a stream ad and not something vaft missed |

### Player issues

| Console message | Meaning |
|---|---|
| `Attempt to fix buffering position:X bufferedPosition:Y bufferDuration:Z` | Buffer monitor detected a stall and is attempting pause/play |
| `Video state: readyState=2 networkState=2 ... paused=true` | Player stalled with insufficient data. May self-recover |
| `Position jumped Xs — starting drift correction` | Player jumped ahead. Drift correction speeds up to catch live edge |
| `Downgraded reload to pause/play to preserve PiP` | PiP mode active. Using lighter recovery to keep PiP open |
| `Reloading Twitch player (hard) (FFZ loaded, audio compressor on)` | FrankerFaceZ is running in the page, and whether its audio compressor holds the player. `FFZ loaded` still appears after FFZ is switched off on the extensions page until the Twitch tab is closed or reloaded. Without FFZ there is no note |
| `FFZ audio compressor replaced the player element on reload — set it to resume` | The compressor swapped the `<video>` during the reload, and vaft set the new one to resume so it does not sit paused |
| `Post-reload resume — element landed paused after reload (new element, readyState 1, muted, Twitch player reports paused)` | The stream came back paused 3s after a reload and vaft resumed it. The bracket says why: `new element` means something replaced the player (FFZ, or Twitch's hard reload); `Twitch player reports paused` means Twitch itself chose to pause; a low `readyState` means the stream had not loaded yet |
| `Drift correction rate 1.05x was not applied (the player reads back 1x)` | Another script controls the playback speed and refused vaft's catch-up rate. Usually FFZ with "Allow the player to speed up" turned off, which only accepts 1.1x or more: remove `twitchAdSolutions_driftCorrectionRate` (default 1.1), set it to 1.1 or higher, or turn that FFZ setting on |
| `Post-reload resume play() resolved — playing` / `... rejected: NotAllowedError` | Whether that resume worked. `NotAllowedError` is the browser's autoplay policy refusing it, so click play once on the page |

### Twitch API issues

| Console message | Meaning |
|---|---|
| `Access token HTTP 403 for embed (integrity: missing)` | Twitch may be enforcing Client-Integrity. Report this issue |
| `Access token HTTP 403 for embed (integrity: present)` | Twitch rejected the token despite having integrity. Report this |
| `Usher HTTP 403 for embed` | Twitch rejected the stream URL request |
| `GQL response format changed — missing data.streamPlaybackAccessToken` | Twitch changed their API. Script needs updating |
| `FetchRequest timed out` | GQL request took >15s. Network issue or Twitch outage |

## Reporting a Bug

When reporting an issue, include:

1. **Script version** — the `vaft v<number>` from the first console line
2. **Browser and install method** — e.g. Chrome + Tampermonkey, Firefox + uBO
3. **Console log** — copy the full `[AD DEBUG]` output. Use a paste service like [logpasta.com](https://logpasta.com) for long logs
4. **What happened** — describe what you saw (loading circle, video pause, ad shown, etc.)
5. **Channel** — which Twitch channel you were watching

## Capturing a Playlist for a Test Fixture

The strongest strip-path tests run against a **real** captured ad break rather than hand-written
playlists (`tests/fixtures/preroll-stitched-ad-2026-11-08.json`). Captures are renewable, two ways.

### Unattended, with `tools/capture-har.js`

Waiting fifteen minutes in front of DevTools for a midroll is how the bundled midroll fixture
nearly didn't happen. This drives headless Chrome over CDP instead and stops on its own once a
break is captured:

```
google-chrome --headless=new --no-sandbox --disable-gpu --mute-audio \
  --autoplay-policy=no-user-gesture-required --remote-debugging-port=9222 \
  --user-data-dir=/tmp/tas-capture about:blank &

node tools/capture-har.js <channel> --time=15m capture.har
node tools/fixture-from-polls.js --break --har capture.har > tests/fixtures/<name>.json
```

**Hunting prerolls.** Midrolls depend on the streamer, and a logged-out session gets few: three
channels watched for 26 minutes each on 2026-12-03 served none. A cold first visit is when Twitch
most often serves an ad, so `--reload-every=3m` reopens the channel every 3 minutes as a brand-new
viewer, each visit in a fresh browser context (no cookies, no storage):

```
node tools/capture-har.js <channel> --time=30m prerolls.har --reload-every=3m --inject=vaft/vaft.user.js
```

It never reloads while a break is running: it waits until ad-laden playlists have stopped for a
minute, and for two minutes after a request to Twitch's ad host (`edge.ads.twitch.tv`, matched by
host exactly as vaft does), because a client-side ad never marks the playlist and a reload would
otherwise cut it off. That two minutes is a guess sized to a few 30s ads, and the guard has not
yet been seen firing on a real client-side ad. Each visit's line counts those requests.

It runs to the deadline rather than stopping at the first break, and prints a line per visit plus a summary of which visits drew an ad. Every saved playlist carries `_load`, the visit
that fetched it. It closes any page already open in that browser first, because auto-attach would
capture it too and credit its playlists to the current visit -- a tab left playing by an earlier
run doubled every visit's count in testing -- and closes its own tab when it finishes. With
`--inject`, the console log marks each visit (`load N (fresh profile)`), so vaft's handling of
each preroll can be read visit by visit. The minimum interval is 45s.

**Testing vaft's blocking, not just its prevention.** vaft rewrites the player's access token to
`popout` by default, and for a logged-out viewer that alone stops Twitch serving ads: on
2026-12-03, 30 fresh visits with vaft injected got none, against 5 of 30 without vaft. So an
injected scan never reaches vaft's backup search, stripping or break-end logic. Turn the rewrite
off for the scan with a localStorage preset, which is set in every page before anything else runs:

```
node tools/capture-har.js <channel> --time=30m test.har --reload-every=3m --inject=vaft/vaft.user.js \
  --local-storage=twitchAdSolutions_playerType=site
```

vaft's config line then reads `ForceAccessTokenPlayerType = site` and no `Replaced ... player
type` line appears. `--local-storage=KEY=VALUE` can be repeated for any of the keys in the
localStorage section below.

`--break` is what makes that second step produce something committable: a 15-minute capture holds
~1400 polls across several rotating signed variant URLs, and feeding all of them in yields a
fixture tens of megabytes wide. It narrows to **one** variant's run through the break — one only,
because splicing two rotating URLs together would fabricate a poll sequence that never existed.
When more than one variant carried ad markers -- a HAR can hold a second, short playback session
with its own pod -- it keeps the one with the most ad-laden polls, lists the others on stderr with
a label each, and takes `--variant <label>` to choose another. The master is the one that lists
the kept variant, not merely the last one fetched before it.

It uses a throwaway profile, so the session is logged out and no credentials are involved. That
also means ad treatment differs from a signed-in viewer. Only `m3u8` responses are saved, never
video, which is what keeps the HAR to tens of megabytes.

#### Capturing a whole pod on one variant, with `tools/capture-pod.js`

`capture-har.js` watches the player, and Twitch's **signed variant URL rotates at the break** — so
the player's own requests can never span a pod on a single URL. All five multi-ad pods captured
that way with `capture-har.js` stop at their first ad, and that truncation was briefly mistaken
for Twitch never disclosing a pod's later ads. (Its complete captures, `fulltail` and
`longmarker`, are one-ad pods.) The one whole multi-ad pod, `midroll-2adpod`, came from the
in-page `twitchAdSolutions_capturePlaylists` flag, contiguously on one variant -- one capture, so
not yet evidence that the flag reliably spans a pod.

`capture-pod.js` learns a variant URL from the player, then polls **that one URL** every 2s via
`fetch()` from inside the page (same origin and cookies as player traffic), straight through the
break, stopping only after 45 clean polls (~90s) past the last ad-laden one:

```
node tools/capture-pod.js hiimsky 9251 25 pod.har
node tools/fixture-from-polls.js --break --har pod.har > tests/fixtures/<name>.json
```

It reports a **re-learn count**; anything above 0 means the signed URL expired mid-run and the
sequence has a discontinuity, so do not commit it as contiguous. In practice it rarely does:
across fifteen 12-minute captures the poller stayed on **one** variant URL every time, 0 re-learns,
including straight through both ad breaks it caught. So "rotates at the break" above means the
*player* abandons that URL, not that the URL stops being served — which is precisely why polling
it yourself spans the pod. It captures only the variant, so
the fixture has no `master` and cannot exercise variant selection.

This produced `midroll-fulltail-2026-12-02.json` — 168 contiguous polls, 0 re-learns, and the only
fixture with trailing context, hence the only **positive** tail measurement in the set (+31.0s,
about one playlist window).

**Budget for this: breaks are rare and most of them are one ad.** A retry run of 5 rounds × 12
minutes × 3 channels (`hiimsky`, `ludwig`, `pikabooirl`, fresh profile each round) — 180
channel-minutes of 2s polling — caught **2 breaks**, both on `hiimsky`, both `POD-LENGTH="1"`.
`ludwig` and `pikabooirl` each saw zero ad-laden polls in a full hour, ~345 polls per round. So a
capture spanning **positions 0…1 on one contiguous variant is still unmeasured**: the method is
sound (0 re-learns on both hits) and the pod simply has to cooperate. The passive scans that did
see pods of 2–6 declared those lengths on their *first* ad and were cut off by the URL rotation,
which is the hole this tool exists to fill.

Those two hits did add one thing: `POD-LENGTH="1"` with `FILLED-DURATION="30"` and
`DURATION=30.241`, against the committed long-marker fixture's `1`/`15`/`15.241`. A one-ad pod is
therefore 15s **or** 30s, so `FILLED-DURATION` is read, never derived — confirming v68.5.42 on a
second channel-day rather than on the single capture it shipped with. Both also ran ~60s of
ad-laden polls for a 30.2s ad, the growing-window behaviour again.

#### Watching several channels at once

A midroll fires when the streamer runs one, so the cheapest way to catch one is to watch several
channels. Use **one browser and one capture per channel**, each on its own port and profile:

```
for i in 0 1 2; do
  ch=$(echo "aspen pgl someone" | cut -d' ' -f$((i+1)))
  google-chrome --headless=new --no-sandbox --disable-gpu --mute-audio \
    --autoplay-policy=no-user-gesture-required \
    --remote-debugging-port=$((9222+i)) --user-data-dir=/tmp/tas-cap-$i about:blank &
  sleep 5
  node tools/capture-har.js $ch --time=30m cap-$ch.har --port $((9222+i)) --all-breaks &
done
wait
```

The window is `--time=40m`, and `--time=90s` / `--time=1h` / `--time=0.5h` all work. A bare
`--time=40` means **minutes**, since that is the unit a scan is planned in; a *positional* window
is still **seconds** for scripts that pass one, so the script always echoes what it resolved
(`up to 2400s (40.0 min)`) rather than leaving you to infer it.

For a long deliberate scan add **`--all-breaks`**. Without it the capture stops 120s after the
first break, which is right for a short wait but wrong for a long one: every channel in a
20-minute five-way scan exited within ~5 minutes, so the extra window bought nothing. With it the
capture runs to the deadline and collects every break — more pod shapes per channel, and the only
way an anonymous session might catch a full multi-ad pod playing out. Budget ~3.2 MB of HAR per
minute per channel.

**If a capture reports zero playlists, the attachment failed — it is not a quiet channel.** Seen
live: one instance of a five-way 40-minute scan collected nothing while its browser played at
`readyState 4` and `currentTime 1790s`, and the other four worked. The script now warns after 60s
of total silence (the player needs ~20s to start) and distinguishes `FAILED: zero playlists` from
`no ad break in this window, but N playlists were captured`. On that warning, restart that one
capture; the browser is usually fine.

**Do not use several tabs in one browser.** Focus is exclusive, so only one tab stays active and
every other stops polling within seconds. Measured: two tabs flatlined at **2 and 3 playlists over
three minutes**, while the focused tab ran at 1.5/sec. Forcing `Emulation.setFocusEmulationEnabled`
rescues one tab — not two. This is the same hidden-page behaviour the buffer monitor works around
(CLAUDE.md, *Hidden pages decode no video*): a hidden MSE page stops decoding and Twitch stops
polling. The capture script sets focus emulation on its own tab for that reason, which also lifted
a single capture from ~1.1 to ~2.2 playlists/sec.

One channel per browser also means **one channel per HAR**, which is what keeps a capture's master
and its polls unambiguously paired — mixing channels into one HAR would let the master auto-pick
cross streams.

Two things in that script are not obvious, and each cost a run to find: Twitch fetches playlists
inside a **Web Worker**, which is its own CDP target, so enabling `Network` on the page session
alone returns **zero** playlists; and Chrome returns those bodies **base64-encoded**, so testing
`content.text` for ad markers finds nothing and silently reports an empty capture on a run that
actually caught a whole midroll. Both are commented in the file and asserted in the test suite.

### By hand from DevTools, with `tools/fixture-from-polls.js`

This needs nothing working in the page, so it is the route to use when the in-page flag captures
nothing. In Firefox: `F12` → **Network**, filter `m3u8`, and let a break happen. **Clear the panel (the bin
icon) when the break starts and export right after it ends** — almost all the weight of a HAR is
video segment bodies, and ten minutes of waiting at source quality produces one too large to read
(the tool refuses it and says so). A 90-second break is around 120MB, which is fine. `Persist Logs`
is only needed if the page itself navigates; our own post-break reload is a player reload, not a
navigation, so it does not clear the panel. The media playlist is re-requested every ~2s; you want the ad-laden polls plus two or three
clean ones either side, not all of them.

Then either save each response (**Response** tab → copy) as `poll1.m3u8`, `poll2.m3u8`, … in order:

```
node tools/fixture-from-polls.js poll1.m3u8 poll2.m3u8 ... > tests/fixtures/<name>.json
```

or export the whole log (right-click → **Save All As HAR**) and let the tool pick the media
playlists out of it, in timestamp order, skipping the master and the segments:

```
node tools/fixture-from-polls.js --har capture.har > tests/fixtures/<name>.json
```

**The HAR route also picks up the master playlist**, which is the one input no capture has ever
had. It is the `usher.ttvnw.net` response carrying `#EXT-X-STREAM-INF`, and it is what
`getStreamUrlForResolution`, the codec-family tiering and the `VIDEO`-group name matching read —
the paths where a bad pick splices codecs and produces Twitch error 4000. The in-page flag cannot
see it, because usher is fetched before the worker's m3u8 hook is in play. A session can fetch
several masters (quality changes, channel switches); the tool takes the last one at or before the
first poll, since a master fetched afterwards never served these polls, and says so on stderr when
there was more than one. Override or supply one by hand with:

```
node tools/fixture-from-polls.js --master master.m3u8 poll1.m3u8 poll2.m3u8 ...
```

If no master is found the field is **omitted** rather than written empty, and the tool says on
stderr that those three functions cannot be exercised without one.

**A HAR contains your cookies and `Authorization` header. Never attach one to an issue** — it is
safe only as local input to this tool, whose output carries neither. The same goes for the raw
`.m3u8` files: until the tool has redacted them they hold your `X-TV-TWITCH-SESSIONID`, `USER-IP`
and signed segment URLs, so redact before pasting anything anywhere.

The tool runs the **shipped** worker functions, pulled out of `vaft.user.js` by `tests/extract.js`
with `postMessage` stubbed, so redaction, leak counting and the `expect` block are identical to the
in-page path by construction. A test rebuilds the committed fixture from its own playlists and
requires the same `expect`. Two limits: it reconstructs the **strip** path, so a break served from
a committed backup will not look the same as it did live; and raw files carry no timestamps, so
`maxPollGapMs` is `null` rather than `0` — unknown, not contiguous. A HAR does carry them.

### From the page, with the capture flag

1. On a Twitch page, in the console:
   ```js
   localStorage.setItem('twitchAdSolutions_capturePlaylists', 'true')
   ```
2. Reload. You should see `[AD DEBUG] Playlist capture ENABLED`.
3. Watch until an ad break starts **and finishes**. Enable it whenever you like — retention is keyed on the break, not on page load, so a midroll twenty minutes later is still captured. Nothing is kept while the stream is clean beyond a few polls of lead-in context, and capture goes quiet again a few polls after the break ends.

   You should then see `[AD DEBUG] Playlist capture armed` on the first poll that is kept. **If `ENABLED` appeared but `armed` never does, nothing was captured** and `tasCaptureFixture()` will return `null`. Before v68.5.38 that was the expected outcome of a CSAI-only break: the trigger was the m3u8's own ad markers, which a CSAI break does not have. Both break types arm the capture now — SSAI from the playlist, CSAI from the ad request the main thread sees — so `armed` not appearing on v68.5.38 or later means no break was detected at all.
4. Dump it:
   ```js
   copy(JSON.stringify(window.tasCaptureFixture(), null, 1))
   ```
5. Turn it off — it is not meant to be left on:
   ```js
   localStorage.removeItem('twitchAdSolutions_capturePlaylists')
   ```

**It is redacted before it leaves the worker**, not afterwards: `USER-IP` is zeroed, session and ad
tokens (`X-TV-TWITCH-SESSIONID`, RADS token, ad session id, click beacon id and `ADVERIFICATIONS` in
either ad namespace, `SERVING-ID`, `VIDEO-SESSION-ID`, `C=`, `E=`) become `REDACTED`, query strings
are dropped whole, and any path
segment over 32 characters becomes a stable `R<hash>` token keeping its extension. Host and path
shape survive, because that is what makes a capture diagnosable. Skim it before posting anyway.

Check **`maxPollGapMs`** before anything else. Polls are about 2s apart, so a value much above
that means the capture has holes and its polls are not the consecutive run a fixture implies. The
CSAI arm covers a window of polls around each ad request, so a break whose ad requests are sparser
than that window is captured in patches; the poll cap can also truncate one mid-break. A gapped
capture is still useful as a record, but do not commit it as a sequence.

Since v68.5.64 `tasCaptureFixture()` splits the capture wherever two polls are more than 10s apart
and keeps only the run with the ad break (or the last run, if no poll had ad markers), logging
`Capture held N separate runs of polls ... leaves out M` when it drops any. Gaps under 10s, such as
a missed poll, are still reported in `maxPollGapMs` and still mean the run is not a clean sequence.

Three things to fix by hand before committing a fixture:

- **`description`** is a placeholder. Say what it is: roll type, logged in or out, pod length, and
  what makes it worth keeping.
- **`expect`** records what the script *did* on that run, not what it *should* do. Review it. If the
  run was buggy, committing it as-is locks the bug in as the expectation.
- **`capturedAt`**, but only when built from raw `.m3u8` files — those carry no timestamp, so it
  falls back to the day the tool ran, which is the day you *built* the fixture, not the day you
  captured it. Set it to the capture date. A HAR timestamps its entries, so `--har` gets this
  right on its own and needs no edit.

**The in-page flag does not capture the master playlist**, so a fixture built from it carries the media playlists only and cannot exercise backup variant selection — `getStreamUrlForResolution`, the codec-family tiering, or the `VIDEO`-group name matching. Use `tools/fixture-from-polls.js` with a HAR, or pass `--master`, to get one; the bundled fixture's was added by hand before the tool existed.

A CSAI capture has no ad markers in any poll — that is what CSAI means — so `trigger` is
`'csai'` and `pollsWithAds` is `0`. It cannot drive the strip path, and it is worth keeping anyway:
it records what the player was actually served while an unblockable ad ran, which no hand-written
playlist can tell you.

Shapes still missing, if you want to help. The repo has eight fixtures now — one preroll and
seven midrolls — so what follows is what they still do not cover, and each is code that runs in
the field against input no test has ever seen:

- a **preroll with a multi-ad pod** — several midrolls have one, but the only preroll is a
  single-ad pod, so the preroll path has never been seen with a real pod.
- a capture spanning **`POD-POSITION` 0 and 1** on one contiguous variant. Twitch does disclose
  later ads (see CLAUDE.md), but all eight fixtures carry position 0 only, so the pod-end
  arithmetic has never been validated end to end. `capture-pod.js` is the right tool and the
  odds are poor — see the note under it.
- a **CSAI-only** break — capturable since v68.5.38, and the playlists are clean by
  definition, so it records what the player was served while an unblockable ad ran.
- anything carrying **`#EXT-X-PART`** or **`#EXT-X-PRELOAD-HINT`** — the code handles both and
  neither has ever appeared.

Three entries came off this list on 2026-12-02, having been disproved rather than filled:
`twitch-maf-ad` (`midroll-fulltail` carries one, so `removeClientSideAdSlotMarkers` has real
input), `#EXT-X-TWITCH-PREFETCH` (in seven of the eight fixtures — it is on essentially every
real poll, about two per playlist, not a rarity) and `#EXT-X-TWITCH-LIVE-SEQUENCE` (same seven).

For a **preroll**, use a fresh tab on a channel you neither follow nor subscribe to; Twitch
tends to skip prerolls otherwise.

Two layers a capture cannot reach at all, so don't expect a fixture to cover them:

- **The backup variant flow.** The tool reconstructs the strip path, so a break served from a
  committed backup will not look as it did live, and `expect` has no way to express what a
  backup player type returned.
- **GQL (`PlaybackAccessToken`) responses**, which drive backup selection. A HAR holds them,
  but they carry auth tokens and `redactPlaylistForCapture` only understands playlists — so
  capturing them safely would need new redaction rules, which is not something to add
  casually to a file whose output gets pasted into public issues.

## localStorage Configuration

You can change settings via the browser console:

```js
// Disable reload after ads (use pause/play instead)
localStorage.setItem('twitchAdSolutions_reloadPlayerAfterAd', 'false');

// Change reload cooldown (seconds, default 30)
localStorage.setItem('twitchAdSolutions_reloadCooldownSeconds', '60');

// Disable drift correction
localStorage.setItem('twitchAdSolutions_driftCorrectionRate', '0');

// Disable reload cap (allow unlimited reloads)
localStorage.setItem('twitchAdSolutions_disableReloadCap', 'true');

// Hide the "Blocking ads" banner
localStorage.setItem('twitchAdSolutions_hideAdOverlay', 'true');
```

Refresh the page after changing settings.

## Fork build (aurainsignia): vaft-testing 715.4.4

This fork's `vaft_testing.user.js` is ryanbr's vaft-testing 715.0.96 plus six features of its own. Everything above applies to it unchanged. Each fork feature has its own switch, so one can be turned off on its own to see whether it is involved in a problem. The playlist splice is **off by default** in 715.1.0 (its `Playlist splice` lines only appear once it is turned on); the others are on. The release scripts (`vaft.user.js`, `vaft-ublock-origin.js`) carry none of this.

| Console message | Meaning |
|---|---|
| `Player paused during an ad break with no user interaction — ad-owned pause, resuming through the player (1/3 this break, 180ms check)` | Twitch's own ad-transition pause (no click or key within 1.2s), resumed where it happened through Twitch's player, checked 180ms and 650ms after the pause. `right after an ad break` and `at ad start` are the same check inside the 15s after a break and just after an ad is detected. At most 3 resumes per break. Only on a visible tab: on a hidden tab upstream's background resume handles the pause |
| `Twitch paused the player during an ad break again after 3 resumes this break — leaving it until the break ends (ad-end edge / post-break watchdog)` | Twitch kept pausing after each resume. The pause is left for the resume at the end of the break. If this shows on most midrolls, report it with the lines above it |
| `Pause Nms before ad detection had no user interaction — treating it as the ad transition pause, not user intent` / `… but is older than the 5000ms ad-transition window — keeping it as user intent` | Twitch can pause for a midroll a few seconds before the ad shows up in a playlist. A pause with no interaction up to 5s before detection is taken as Twitch's and resumed. An older one stays a user pause: unpause by hand if it was not yours |
| `Player still paused after the ad break and the pause did not come from the user — resuming` | The resume at the end of the break (`(watchdog)`: its retries, at most 3, 1.5s apart). Not run for 3.5s after a player reload, which resumes on its own |
| `Post-break resume watchdog: player still paused after 3 resume attempts — giving up until the next break or a user action` | The browser or Twitch refused every resume. Look for a `play() rejected` line above it, and click play |
| `Playlist splice #N native → backup:embed: skipped K already-served segment(s) (new source picks up +Xms from the served edge), DISCONTINUITY before seq S (window A-B, 1920x1080)` | The playlist handed to the player changed source (native → backup, one backup → another, or backup → native). K segments the player had already been offered were left off the new playlist, and the first one kept is marked with `#EXT-X-DISCONTINUITY`. `+Xms` is how far past the served edge the new source starts; a negative figure is that much overlap, kept so no gap is left. One line per switch |
| `… the new source has nothing past the served edge yet … — kept that segment only` | The backup's newest segment is no newer than what the player already has. Only that segment is listed until the backup moves on |
| `… the new source ends Nms behind the served edge — served untrimmed (expect a replay)` | The new source is more than 6s behind, too far to line up. It is served whole, as upstream does |
| `Playlist splice: backup:embed answered late, from before the cut (window A-B, cut at seq S) — repeating the last served playlist (1/4)` | The same source answered with an older playlist than its last one (a stale server), and all of it lies before the cut. The player is given the last served playlist again, not one that starts before the cut. After 4 in a row the playlist goes out as it came, as upstream serves it |
| `Playlist splice FAILED — …` | The splice threw. It is off until the page is reloaded and playlists go out as upstream produces them. Please report the line |
| `7TV Next audio compressor found — its on/off is per <video> element and resets on every player reload; …` | 7TV Next's compressor button is present. 7TV replaces the `<video>` on every player reload once the compressor has touched it and resets the compressor to its "enable by default" setting. vaft remembers your toggle and clicks the button again once 7TV has adopted the new element |
| `7TV audio compressor was on before a player reload and 7TV reset it on the new <video> — re-enabling it (synthetic click on the 7TV button)` / `… re-enabled after a player reload (click 1)` | The keeper at work. `still off after 3 clicks … toggle it by hand` means 7TV never accepted the click: report it with the lines above |
| `[AV TRACE] (worker) <channel> <resolution> \| SPLICE native → backup:embed \| prev last seg A ≈ new seq B by PDT (Δseq …, ΔPDT …ms) \|\| window seq …` | Diagnostic only. Each change of the playlist source handed to the player, and where the new timeline picks up. `MEDIA-SEQUENCE went BACKWARDS` or `sequence GAP` in one of these lines is worth reporting |
| `[AV TRACE] (worker) BLANK_MP4 served #N for …` | An ad segment was answered with a blank segment |
| `[AV TRACE] (main) video timestampOffset 5.000 → 7.500 (Δ 2.500s)` / `[AV TRACE] (main) t=… video [..] audio [..] A−V skew: …` | What the player did with its buffers during a break and for 30s after it. Type `avSyncMark()` in the console when audio and video drift apart, to mark the moment in the log |
| `Twitch's player is in a play/pause loop on a <video> that has not played yet (40 play events in Nms, break #K) — keeping play events from it for 300ms, then resuming through the player` | The play-loop safety net (fork build, 715.3.1). In Firefox, a `play()` on a `<video>` that has never played sends Twitch's player into a loop of thousands of pause/play cycles a second, with a frozen picture until the page is reloaded. This line means the loop was caught and stopped. vaft's own post-reload resume no longer starts it (it resumes through the player while the element has never played). Seeing this line means something else started the loop: report it with the lines above |
| Field log (no console line; `twitchAdSolutions_fieldLog`, on by default) | vaft's `[AD DEBUG]` lines, page and worker, are also kept in localStorage `twitchAdSolutions_fieldLogData` (150K characters, oldest first, kept across reloads; URLs cut to their host). So are `[BANNER]` lines (the ad card's text whenever it changes) and `[V]` lines (a once-a-second `<video>` sample through each ad break and for 60s after it, and through any stall of 2s or more in a visible tab). A sample gives the playhead `t`, `readyState`, `PAUSED`, the new frames since the last sample (`f+0` while unpaused is a frozen picture), the seconds buffered ahead and the picture height. Copy it with `copy(tasFieldLog())` and clear it with `tasFieldLogClear()`. `localStorage.setItem('twitchAdSolutions_fieldLog', 'false')` turns it off |
| `VOD stand-in: recording 1080p60 ready 1.1s after it was needed, starting 14.0s before its end` | The VOD stand-in (fork build, 715.4.0; `twitchAdSolutions_vodStandIn`, on by default). Every backup stream had the ad, or the player is being handed blanked ad segments (the banner says `stripping`), so there is no live picture to show. The broadcast is also being recorded as a VOD, and that recording has no ads. vaft plays its newest part in a separate `<video>` laid over the player. Nothing is fetched with your login, and Twitch's player is not touched |
| `VOD stand-in: the recording is MPEG-TS, which the browser cannot play from a MediaSource: repackaging each segment as fMP4 in the page (the first, 7.3 MB with 600 frames, took 10ms)` (715.4.2) | Normal on most channels: their recordings are MPEG-TS (`N.ts`), klean's is fMP4. Each 10s segment is repackaged in the page, H.264 and AAC copied as they are, which took 5 to 19 ms in tests. The closing line then ends `MPEG-TS repackaged in at most 19ms a segment`. On 715.4.0 and 715.4.1 these channels gave `gave up — media error 4 (Failed to open media)` with `0 segment(s)` and a black break |
| `VOD stand-in: covering the player 2.0s after it was needed, about 25s behind the broadcast` | The recording is now what you see and hear, at the player's own volume and mute. Its sound is the recording's: a streamer can keep audio sources out of VODs (music, another stream's sound), and those are missing here though the live stream had them. On klean the recording was silent for 32.5 of 50 seconds in which the live stream never was. It also does not pass through 7TV's audio compressor. The ad card gains the line `Showing the stream from its recording, about 25s behind live`. Chat runs ahead of the picture by that much until the break ends. It covers the player only while the player shows no new frames (2s), and uncovers it after 1s of frames. In a background tab, where a browser may stop decoding video, the player's moving playhead is the sign instead, and the stand-in is silenced in the tick the player's own playhead moves |
| `VOD stand-in: ended — the player is playing again (shown 181.0s, 20 segment(s), 180.4 MB, 0 stall(s), first shown 5.6s after it was needed)` | The break is over and the live picture is back, so the stand-in was removed. The picture jumps forward by the delay at that moment. `the break is over` instead means the player showed no frames for 20s after the break: the stand-in was removed anyway, so that vaft's usual recovery is not hidden |
| `VOD stand-in: ended — not needed: the player has a stream without the ad (shown 0.0s, …)` | A backup without the ad was found, and for 10s the stand-in was neither needed nor on screen, so it stopped fetching the recording. It starts again if the break turns blank |
| `VOD stand-in: gave up — this broadcast is not being recorded (the channel keeps no VODs), so there is nothing to show` | The channel has VODs switched off. The break stays blank, as before 715.4.0. Asked again after 10 minutes. `HTTP 403 (restricted, for example to subscribers)` is the same for a channel whose VODs are not public |
| `VOD stand-in: gave up — media error …` / `… no new part of the recording for 30s` / `… the recording has ended` | The stand-in failed and was removed; the break stays blank. It may start again after 30s. Report the line with the ones above it |
| `VOD stand-in: gave up — the recording's video is not H.264 (MPEG-TS stream type 0x24)` / `… sound is not AAC in ADTS …` / `… packets do not give every frame a timestamp …` / `… first segment carries no AAC sound` (715.4.2) | An MPEG-TS recording in a form the repackaging does not handle. It handles H.264 with AAC, one timestamp per frame. The break stays blank. Report the line and the channel |
| `VOD stand-in: the recording's clock jumped between two segments; the new one is placed right after the last` (715.4.2) | The timestamps inside an MPEG-TS recording jumped by more than a second. Expected right after `fell behind, skipping N segment(s)`, which leaves out 10s or more of the recording. Otherwise a broadcast that reconnected, or the 33-bit clock wrapping after 26.5h. The picture carries on; nothing to do |
| `VOD stand-in: the tab is in the background and the player has stopped fetching its playlist, so the break's end cannot be seen: keeping the recording on until the tab is shown again` (715.4.3) | A player that a blanked break has left paused can stop fetching its playlist in a background tab (about a minute after the tab was hidden in most simulated breaks; not in a real 188s one). vaft then cannot see the break end, and the player stays paused until the tab is shown. The stand-in keeps playing the recording meanwhile: about 25s behind, with the recording's sound. Show the tab and the live stream is back in 4 to 7s. Before 715.4.3 the stand-in ended here with `the stream's playlists stopped arriving` and the tab stayed silent. It still does when the page is not the channel's own (the stream in the mini player), when the player's `<video>` is gone, or when the player had been silent for more than 6s as the tab was hidden (715.4.4): a stream that was left must not play on. The closing line then carries `kept on for Ns after the player's last playlist fetch in a background tab` |
| `VOD stand-in: sound on at 48%, the player's own volume` / `VOD stand-in: sound off — the player's own sound is running again` (715.4.1) | The stand-in's sound follows the player's volume and mute, and these lines say when it changed and why. `sound off` reasons: `it is not on screen`, `the player's own sound is running again`, `the browser allows no sound before a click on the page`, `the player is muted`. A stand-in that is on screen with no `sound on` line was silent: report the lines around it. At most 12 a break |
| `VOD stand-in: the browser would not start it with sound (no click on the page yet) — playing muted` | The browser's autoplay rule. Sound comes on with your first click or key press on the page |
| `VOD stand-in: fell behind, skipping N segment(s) to stay near live` / `… a 10s segment (9.6 MB) took 9.1s to fetch — the connection is barely keeping up at 1080p` | The recording arrives in 10s pieces at the stream's own bitrate. Falling behind (a throttled background tab, a slow connection) is made up by skipping ahead |
| `[S] shown t=29878.9 rs=4 f+60 ahead=13.2 h=1080 behind=25 vol=48` (field log only) | A once-a-second sample of the stand-in's own `<video>`, beside the player's `[V]` lines: `shown` or `hidden`, its playhead, `readyState`, new frames, seconds buffered ahead, picture height, seconds behind the broadcast, and its volume in percent (`muted` in its place while it is silent). `ranges=2` at the end (715.4.2) means its buffer has a hole, which would stall it there: report it |

```js
// Turn the VOD stand-in OFF: a break with the ad on every backup stays blank until it ends
localStorage.setItem('twitchAdSolutions_vodStandIn', 'false');
// Turn the playlist splice ON (off by default): trim already-served segments at a source switch and mark it with DISCONTINUITY
localStorage.setItem('twitchAdSolutions_disableSpliceDiscontinuity', 'false');
// ...and back to the default (served exactly as upstream does: nothing trimmed, no DISCONTINUITY added)
localStorage.removeItem('twitchAdSolutions_disableSpliceDiscontinuity');

// Treat every pause on a visible tab as the user's again (no ad-owned resume)
localStorage.setItem('twitchAdSolutions_disableAdOwnedResume', 'true');

// Do not re-enable the 7TV Next audio compressor after player reloads
localStorage.setItem('twitchAdSolutions_keep7tvCompressor', 'false');

// Silence the [AV TRACE] lines
localStorage.setItem('twitchAdSolutions_avSyncTrace', 'false');
```

A black screen or frozen picture on a midroll: if you turned the splice on, remove `twitchAdSolutions_disableSpliceDiscontinuity` first and reload the page. It is the only fork feature that changes what the player is given to play. With it off (the default) the playlists are upstream's, so a black screen that stays is worth reporting upstream as well.
