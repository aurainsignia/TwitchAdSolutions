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

### Normal Ad Break (CSAI-only, most common)

```
[AD DEBUG] Ad detected — type: midroll, channel: <channel>, signifiers: stitched, stitched-ad, X-TV-TWITCH-AD
Blocking midroll ads (embed) — backup found in 137ms
Finished blocking ads — stripped 0 ad segments
[AD DEBUG] CSAI-only ad break (stripped 0) — clearing backup without player action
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
[AD DEBUG] CSAI-only ad break (stripped 0) — clearing backup without player action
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

### Player issues

| Console message | Meaning |
|---|---|
| `Attempt to fix buffering position:X bufferedPosition:Y bufferDuration:Z` | Buffer monitor detected a stall and is attempting pause/play |
| `Video state: readyState=2 networkState=2 ... paused=true` | Player stalled with insufficient data. May self-recover |
| `Player paused during an ad break with no user interaction — ad-owned pause, resuming through the player (1/3 this break, 180ms check)` | Testing v683+: Twitch's own ad-transition pause (no click/key within 1.2s), resumed where it happened through Twitch's player, checked 180ms and 650ms after the pause. The `right after an ad break` / `at ad start` variants are the same check inside the 15s post-break window / 180–650ms after ad detection. Up to 3 resumes per break |
| `Twitch paused the player during an ad break again after 3 resumes this break — leaving it until the break ends (ad-end edge / post-break watchdog)` | Twitch kept re-pausing after each resume: the per-break budget is spent, so the pause is left for the break-end resume and the post-break watchdog. If this shows up on most midrolls, please report it with the lines above it |
| `Pause Nms before ad detection had no user interaction — treating it as the ad transition pause, not user intent` / `… but is older than the 5000ms ad-transition window — keeping it as user intent` | Twitch's page can pause for a midroll a few seconds before the worker sees the ad in a playlist. A no-interaction pause up to 5s before detection is reclassified as Twitch's and resumed; an older one stays a user pause (unpause by hand if it was Twitch's) |
| `7TV Next audio compressor found — its on/off is per <video> element and resets on every player reload; …` | Testing v684+: 7TV Next's compressor button is present. 7TV replaces the `<video>` element on every player `setSrc()`/`load()` once the compressor touched it and resets the compressor to its "enable by default" setting, so a manually enabled compressor drops on every vaft reload. vaft remembers your toggle and clicks the button again once 7TV has adopted the new element. Opt-out: `twitchAdSolutions_keep7tvCompressor=false` |
| `7TV audio compressor was on before a player reload and 7TV reset it on the new <video> — re-enabling it (synthetic click on the 7TV button)` / `… re-enabled after a player reload (click 1)` | The keeper doing its job. `still off after 3 clicks … toggle it by hand` means 7TV never accepted the click (its button stayed off): please report with the lines above it |
| `Player still paused after the ad break and the pause did not come from the user — resuming` | Break-end / watchdog resume of an ad-owned pause. If the watchdog gives up after 3 attempts, look for a `play() rejected after …` line (browser refused the call) |
| `Playlist splice #N native → backup:<type>: skipped K already-served segment(s) (new source picks up ±Xms from the served edge), DISCONTINUITY before seq S, disc-seq offset O (window …)` | Testing v682+: the playlist handed to the player switched source (native → backup, backup rotation, or backup → native). K segments the player was already offered were dropped, an `#EXT-X-DISCONTINUITY` marks the splice and discontinuity numbering stays continuous — the signal the player needs to append a different encoder's segments without draining its buffer. ±Xms is how far the first retained segment starts from the served edge (negative = that much replay, positive = that much skipped); a few hundred ms either way is normal. `served untrimmed (expect a short replay)` means the backup window was entirely behind the served edge; `no usable PROGRAM-DATE-TIME` means the overlap could not be measured (discontinuity only). Opt-out: `twitchAdSolutions_disableSpliceDiscontinuity=true` |
| `Playlist splice alignment failed — serving the unaligned playlist: …` | The v682 splice rewrite threw; the raw playlist was served instead (pre-v682 behaviour for that poll). Please report the line |
| `Respecting user pause intent — skipping auto-resume` | The pause followed an explicit play/pause interaction; vaft leaves it alone |
| `Position jumped Xs — starting drift correction` | Player jumped ahead. Drift correction speeds up to catch live edge |
| `Downgraded reload to pause/play to preserve PiP` | PiP mode active. Using lighter recovery to keep PiP open |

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

// Testing v682+: serve backup playlists raw again, with no DISCONTINUITY at the source switch (A/B isolation)
localStorage.setItem('twitchAdSolutions_disableSpliceDiscontinuity', 'true');

// Hide the "Blocking ads" banner
localStorage.setItem('twitchAdSolutions_hideAdOverlay', 'true');
```

Refresh the page after changing settings.
