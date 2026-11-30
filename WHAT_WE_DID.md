# WHAT_WE_DID.md

Reverse-chronological changelog, grouped by milestone/theme; older granular
entries collapsed. Content boundary held throughout: no ROM bytes, copyrighted
sprites/audio/maps, patches, extraction outputs, or reference captures ever
committed — only numeric metadata, code, docs, and scripts.

## 2026-11-30 — Restore the release image pull

- Verified the official Node index digest at the Google mirror after the
  AMD64 release build was rate-limited by ECR Public. Updated the Dockerfile to
  pull that mirror and kept the Node version, digest, and signed OS snapshot.

## 2026-11-27 — Production image security and dependency admission

- Moved the exact Node runtime pin to Debian 13 and applied signed, age-eligible
  snapshot packages; kept runtime Node and production modules only.
- Added a checksum-pinned CI image scan and real non-root startup/static-serving
  check. Secret matches stay out of logs; unfixed advisories remain visible.
- Verified the real image boots and serves static content on GitHub; advanced
  the signed snapshot to include the age-eligible libzstd1 disclosure fix.
  Recorded 50 remaining high advisories with no vendor fix, no criticals or
  secrets, and completed the independent supply-chain review.
- Made Docker pruning noninteractive, passed the source revision into container
  builds, and made missing scanner results fail closed.
- Repaired the image check's missing admission guard with a failing-before,
  passing-after regression; aligned its window with the three-day repo policy.

## 2026-11-26 — Talk mode: the scroll of ancient wisdom is papyrus

- The History picture's scroll is now old papyrus: crossed fibre strips, browned
  and ragged edges, age stains, faded ink and a faded capital. The columns, rods,
  wax seal and glints are unchanged.
- The palette lost the parchment colours nothing uses any more.

## 2026-11-26 — Talk library: check the signs at build time

- Laying out every slide's sign moved out of talk mode into `talk-signs.ts`, which
  needs no Phaser. Talk mode builds its rooms from it as before.
- `regular-mario/talk-script` exports `checkTalkSigns`, plus the errors it throws
  (`TalkOverflowError`, `TalkArtError`, `UnsupportedTalkCharacterError`). A deck's
  build can now refuse a talk whose text overflows a sign. Until now, Mario mode only
  found that out when someone pressed Play, and then refused to start.
- Test: the signs laid out without the game match talk mode's own.

## 2026-11-24 — Talk mode: a backdrop of its own for every slide

- Each room draws its own backdrop, one room wide, seeded by its theme and room:
  the theme's scenery laid out afresh, its fixed pieces (sun, moon, far isle,
  sky islands, pillars, banners) moved, and one of three landmarks per theme in
  front, in the theme's colours, never the same as the room before's. The ground
  stays one strip per theme, sliced per room.
- Only the castaway's room and its neighbours hold a backdrop canvas; talk mode
  stages them on arrival (and before a jump) and drops the rest, so a 75-slide
  talk keeps three canvases instead of some 90 MB of them.
- Tests: every room's drawing is unique (30 rooms per theme) and stable; every
  room starts with its theme's sky and shares the theme's core colours;
  neighbouring rooms never share a landmark.

## 2026-11-24 — Talk mode as a library

- `src/lib/talk.ts` (`mountTalk`, re-exporting the talk format) and
  `src/lib/talk-script.ts` (the format alone, Phaser-free). The talk controller
  now takes a host element and an `onSlideChange` callback and exposes `goTo`.
- `src/shell/content-pack.ts` (pack decoding, shared with `main.ts`) and
  `src/shell/game-canvas-accessibility.ts` moved out of `main.ts`.
- `scripts/build-talk-library.mjs` builds `lib-dist/`: ES modules with Phaser as
  a peer dependency, declarations, and the skin pack (379 sprite files; no levels).
  Vite rewrites the skin's `new URL(…, import.meta.url)`; the script restores it
  so consumers' bundlers copy the pack. Verified in a fresh Vite consumer
  installed from the packed tarball: mounts on slide 12, `goTo`, `dispose`.
- `.github/workflows/release-talk-library.yml`: `v*` tag → check, build, pack,
  GitHub Release asset (refuses to overwrite an existing release).
- `LICENSE` now holds the full AGPL-3.0 text from gnu.org (it said to add it
  before any release).

## 2026-11-23 — talk mode: a look, a song and platforms for every world

- Each world of a talk now has its own theme (`src/shell/talk/talk-themes.ts`),
  picked from the world's name (plains, ruins, cave, ghost house, forest, island,
  sky, palace, valley, castle; unknown names take the next theme in turn). The
  slides before the first world are on the plains.
- Original scenery per theme (`talk-backdrop.ts`): rolling hills and bushes; desert
  dunes and broken columns at dusk; a cave wall with stalactites, stalagmites and
  crystals; boarded walls, moonlit windows and candles; a misty night forest with
  fireflies and mushrooms; a beach with palms and waves; a floor of clouds with
  floating islets; a palace of tiles, columns and gems; a valley of spires over a
  lava glow; a castle of stone with banners and torches. Drawn once per theme into a
  canvas wider than a room; each room shows a seeded slice, so neighbouring rooms
  differ. A themed ground strip covers the walkway's tiles. The talk level no longer
  places hill and bush tiles of its own.
- An original chiptune loop per theme (`talk-music.ts`), composed from scratch in a
  small step notation: a bouncy plains walk, a desert air, a walking cave bass with
  bell drips, a creeping ghost-house line, a lilting forest song, a beach skip, a sky
  waltz, palace arpeggios, a driving valley riff, a tense castle climb. Talk mode no
  longer plays the level-theme music; `GameAudio.setSongOverride` swaps the looping
  song in place when the castaway enters a new world (the mute toggle still governs
  it). New hook: `TalkSceneHooks.bindMusic`.
- Floating platforms vary per room (`talk-platforms.ts`): one to five blocks as a
  row, a staircase, a single or a cloud, from the world's materials (crates, used
  crates, planks, stone, clouds), at a seeded place and height. They keep clear of
  the stand point, the props, the sign, the walkway, the herd on the mounts slide,
  and of stairs, pipes and the gate. `makeTalkLevel` takes them per room and checks
  each lands on empty sky in the allowed rows.

## 2026-11-22 — talk mode: a presentation played as a level

- `#talk=<url of a talk.json>&slide=<n>` loads a talk script (slides exported from
  a Markdown deck) and boots it as one long original level: one 640-px room per
  slide, its text on a sign in the sky drawn with a new original 5×7 bitmap font
  (`src/shell/talk/talk-font.ts`). Short slides are drawn at 2×.
- What stands between two rooms comes from the next slide's transition: crates
  (`run`), a beetle (`ouch`), a pipe down to the next room (`pipe`), a staircase
  (`card`), or nothing. The ground is unbroken and god mode is on, so a talk cannot
  be lost mid-sentence.
- The castaway walks between rooms with the normal controls; PageDown/PageUp (what
  clickers send), Home and End jump between rooms. The camera frames the room, not
  the player. A polite live region reads each slide, links included.
- BootScene gained one optional bootstrap field, `talk` (`TalkSceneHooks`), called
  after the level's objects are built, after each render, and once with a
  teleport; `teleportPrimaryPlayer` is shared with the debug API. The score HUD
  hides in talk mode.
- A talk that overflows a sign, or uses a character the font lacks, fails before
  it boots, naming the slides.
- Presenter controls: a slide bar (previous, a list of every slide, next, a
  speaker icon), and a typed slide number then Enter. M mutes everywhere in the
  game: all sound now reaches the speakers through one master gain
  (`src/shell/audio-mute.ts`), remembered in localStorage.
- Slide art: every slide names its graphics (`art`): a scene ("mounts", "email")
  or one to four props from an original 87-prop pixel-art library
  (`talk-props.ts`), joined by "+". Props stand or float in the room, animate,
  and the first is drawn large on the sign when the text leaves room. A talk
  whose slides lack art, or share it, fails before it boots.
- Two more sign scenes: "world-map" draws the talk's worlds as islands on a sea,
  joined by a path, built from its section slides; "egress" draws one request
  leaving a VM through the egress proxy and the credential broker, with two
  envelopes animated over the sign (one gets the real key, one is stamped
  "denied"). A slide whose text leaves too little room for its scene fails to
  prepare.
- The boss's message renders as an email window (title bar, From/To/Date/Subject
  headers), and section slides show a one-line bridge from the previous world.
- Talk tables keep a column at least as wide as its longest word (up to 12
  characters), taking the space from wider columns, so "Windows" no longer wraps
  as "Window / s".
- A section slide with `numbered: false` shows its name and bridge line without
  "WORLD n"; the world still sets the HUD and the room.
- A slide's links are hyperlinks on its sign: each link's text, wherever it is drawn
  (capitalised kickers included), is a run of its own in a blue link tone, underlined
  in the gap under its line; a click opens its page in a new tab, and the pointer
  turns to a hand over one. A link must be an http or https address. A link that
  names its `context` (the text it sits in) is drawn only there, so the same words
  elsewhere on the slide stay plain.
- A table row can open with an icon (`table.icons`, prop ids): the prop is drawn
  before the row's first cell, at its own size: the icon column is as wide as the
  widest icon, each row as tall as its icon. A `dialogue` slide sets its bullets as a script, the
  speaker before ": " in its own accent-coloured column. The world map labels each
  island with its name only.
- Every sign has a copy button in its top-right corner (`talk-copy.ts`): a click
  puts the slide's text on the clipboard, in the order the sign shows it, then each
  link's address once, and a short notice over the slide bar says so (or why it
  could not: the clipboard needs https or localhost). The layout keeps that corner
  clear (`reserveTopRight`): a line that starts beside the button wraps short of it.
- A section or content slide can carry a picture (`picture`, an id from
  `talk-pictures.ts`), drawn under its text as big as the height left allows (up to eight sign pixels per
  pixel; the sign picks the zoom that draws it biggest): original pixel art up to
  288×64, whose colours may carry an alpha byte for see-through parts (the ghost
  forest's trees). An unknown picture id fails the script's parse.
- A slide whose props are all switch blocks keeps swapping them (`talk-shuffle.ts`):
  each step two neighbours trade places, the right-bound one hopping over the other,
  alternating pairs, so three blocks visit all six orders and come back.
- A content slide can carry a diagram (`diagram`), drawn on the sign in place of its
  list (`talk-diagram.ts`), from the same text runs, boxes and prop icons as the rest
  of the layout. A sequence: actors in columns (icon and name), lifelines, arrows with
  their words over them (replies dashed), shaded notes. A flow: nodes on a grid (icon,
  words wrapped under it) joined by right-angled arrows, dotted edges dashed. Words
  sit on a patch of paper so lines never run through them. A diagram whose words do
  not fit the sign's width overflows, so the sign zooms out. The script's parse
  refuses an edge or message to an unknown id and two nodes on one grid place. New
  box tones: `line`, `note`, `paper`.

## 2026-10-11 — keep container image pins current

- Nothing compared the pinned image digests with what Docker Hub serves, so a
  pin would only move when someone remembered to move it.
- `scripts/check-image-pins.mjs` (`pnpm run check:image-pins`) finds every
  `public.ecr.aws/docker/library` and `mirror.gcr.io` pin in the tracked tree.
  It fails when Docker Hub has served a newer digest for the tag, or a newer
  release of the same variant and major version, for at least three days, and
  when the mirror serves a different digest than the pin. ECR Public requests
  are spaced a second apart to stay inside its anonymous rate limit.
- The new `Image pins` workflow runs it on pull requests, pushes to `main` and
  daily. Unit tests cover pin discovery, release ordering and the quarantine.

## 2026-10-09 — fix PR #39's pre-existing CI dependency failures

- CI's browser suites passed; Gate stopped at four advisories in the existing
  ESLint/minimatch and Vite/PostCSS dependency graph.
- Updated the brace-expansion override to 5.0.12 and added source-map-js 1.2.2.
  Only these two transitive packages changed in the lockfile; direct dependency
  versions and vulnerability thresholds are unchanged.
- Verified the latest patched releases, publication dates (both older than
  three days), MIT/BSD-3-Clause licenses and maintainer repositories from npm.
  Recorded the evidence in `docs/dependencies/README.md` and closed the BUGS
  entry instead of leaving a pre-existing blocker for later maintenance.
- Validation: the frozen install, every full pre-commit gate (including all
  unit tests and the vulnerability audit), and the production release build
  pass. The audit reports no known vulnerabilities.

## 2026-10-09 — small-phone layout and touch play

- The menu uses viewport and safe-area bounds, a scrollable panel, one column on
  the narrowest phones and three in short landscape. Its header no longer puts
  Tutorial over the title; all menu actions and paused-session tabs remain
  reachable. Native selects use 16px text on touch devices.
- Menu/editor spotlights are disabled below 601px wide and on short touch
  screens (540px tall or less), without saving a tutorial-seen preference.
  Larger screens retain a measured, bounded card; relaunching replaces the
  previous walkthrough and leaving its container removes listeners.
- Portrait navigation is available: the rotate prompt belongs to gameplay and
  has a Back-to-menu action. Online portrait play offers Back to lobby.
- The touch deck reserves less width, sizes its contents to its panel and
  replaces unused SELECT with PAUSE. HUD text fits the actual canvas width and
  long feedback/start cues wrap. Pause controls scroll within the viewport.
- Actual pointer IDs drive held controls: move/run/jump can be held together,
  fingers can roll across the D-pad, and cancellation, blur, hide, rotation,
  pause and session switches clear held state.
- Online touch controls previously rendered without ever sending a command.
  They now use the existing prediction/heartbeat/server input path; START opens
  a touch menu with pause, chat, revive and leave actions. Chat has a Close
  action and stays open while tapping Send. Renderer handoffs remove old decks
  synchronously, and focus loss publishes one neutral input edge.
- Browser coverage exercises 320×568, 390×664 and 568×320 menus, real multi-touch
  commands, cancellation/focus loss, pause/retry/session resume, the retained
  desktop tutorial and a real online touch journey through death and revival.
  Screenshots are kept locally under ignored `playwright_adhoc/mobile-layout/`.
- Validation: 73 targeted local Chromium browser cases (the input-only case
  uses an enemy-free play-test to separate release from knockback), five online
  cases including pixel parity, and five WebKit navigation cases pass. The
  WebKit run skips the Chromium-CDP multi-finger case. Release/server builds
  and every pre-commit gate except the vulnerability audit pass, including
  all unit tests. The unchanged lockfile pins `brace-expansion@5.0.9` and
  `source-map-js@1.2.1`; their audit reports three high and one moderate
  advisory. Dependency maintenance is recorded separately in BUGS/DO_NEXT.

## 2026-09-29 — the login limiter counts players, not the proxy

- Deployed behind a reverse proxy, the login limiter saw one client, so five
  wrong passwords from anyone locked every player out. `TRUSTED_PROXIES`
  names the proxies whose `X-Forwarded-For` names the client
  (`src/server/client-address.ts`); a list entry that is not an address or a
  CIDR range stops startup.
- Admin login is throttled like player login, and a throttled login answers
  429 with `Retry-After` instead of 401.

## 2026-08-14 — bug and UX sweep

Two audits (engine/content, and the real user journeys) plus the WebGL default
left open by the previous round.

- **The campaign is a run again.** Clearing a level booted the next as a fresh
  game and discarded lives, coins, score and power tier; it also left the old
  level alive and suspended, stacking audio contexts until sound died around
  the sixth. Totals now cross the boundary and the cleared level is destroyed.
  Destroying it exposed a stale global: a torn-down scene kept answering
  through the debug handle.
- **A public course nobody could finish.** `enemy-stomp-route` drew a gate
  with no goal tile behind it — finishing is tile-driven, the Exit actor is
  just the picture. Fixed, with a test asserting every public course has one.
  `pipe-route`'s warp pipe was invisible for the same class of reason (pipes
  are drawn from tiles; it had only the actor).
- **A culling regression** from the previous pass: a whole-level backdrop is
  one wide image, and keying it on its origin column hid it three tiles in.
- **The renderer default stays Canvas**, having been tried as `auto` and
  measured worse _for this game_: the thumbnail and diagnostic-screenshot
  readbacks force `preserveDrawingBuffer`, which is exactly what costs WebGL
  its advantage. Two clients: watcher 40+/s → ~30/s. One client: 103 fps vs
  Canvas's 120. Culling to visible columns was the real win and is
  renderer-agnostic.
- **UX**: multiplayer had no entry point at all; the lobby never refreshed; a
  lost connection stranded the player on a frozen canvas with Escape disabled;
  a defeated player was never told about R; the editor's Play could fail
  silently; the controls were never taught; menu labels sat at ~1.3:1
  contrast; and the page had no favicon, description or background.

## 2026-08-13 (later) — render culling, and a wire format left alone on evidence

- **The wire format was measured, not rewritten.** Per-message deflate landed
  in the previous pass, and it collapses exactly the repetition a path
  dictionary or float quantization would target: a sixteen-player keyframe is
  11.4 KB raw but **1.6 KB compressed**, a delta 1376 → **346 bytes**, and one
  client-second of traffic 38 KiB → **8 KiB**. Quantizing floats would have
  bought ~19% of the raw bytes — almost nothing after deflate — at the cost of
  the "the wire state is exactly the simulation state" invariant that
  `game-runner.test.ts` pins. The measurement is now a committed budget test
  (`wire-budget.test.ts`) so a new per-frame field cannot quietly blow it.
- **Off-camera level art is culled.** The Canvas renderer does no frustum
  culling: it walks the whole display list every frame. On a 224-column course
  that is ~1000 objects of which about a tenth are on screen. Art outside a
  column window either side of the camera is hidden, updated only when the
  camera crosses a tile boundary. Art whose visibility something else owns is
  excluded — breakable bricks, spent-block swaps, castle bridge planks, and
  the cutscene-managed flagpole flag and ball.
- **Enemy actor lookup is indexed** per motion state (built once, remembered
  against a state that is replaced whole each frame) instead of a linear scan
  across five arrays, two to four times per enemy per frame.
- **The level build no longer snapshots the display list per tile cell** —
  ~3,400 cells against a list approaching a thousand objects, on the order of
  a million insertions per build, paid at every multiplayer course handoff.
- **Presenting happens once per frame**, not additionally on every receipt and
  every input send.
- **Co-op players get their own bonk shouts** in shabby mode; only slot 0's
  reaction was ever drawn.

Two culling defects were caught by the browser gates rather than by review:
the window was computed from `camera.scrollX`, which on a zoomed camera is not
the world-left edge (four screenshot regressions), and the flagpole ball was
being culled while a test reads its visibility as "still crowning the pole"
(both cutscene tests).

## 2026-08-13 — collision correctness and a measured netcode/render sweep

Measured first, on real World 1-1 with sixteen players: the simulation steps
in 0.21 ms/frame, the keyframe is ~11.5 KB and a 20 Hz delta ~1.7 KB. So the
step was never the problem — moving the same state through JSON was, and a
finished course was flooding the network.

- **Player collision**: walking into a team-mate now shoves them along instead
  of pinning you (an idle friend was an impassable wall — the runner's speed
  was cancelled every frame, leaving them crawling at 0.028 px/frame, which on
  a shared screen stalls the whole party). Separation pushes are re-resolved
  against terrain (two players squeezed at a wall used to shove each other
  inside the tiles), a rider rides exactly one carrier (straddling two doubled
  their carry), a stack carries bottom-up so slot order cannot change the
  result, a player who was above another lands on their head however deep the
  overlap became, and no push crosses the world's left edge.
- **Server**: the wire form of the world is produced on demand rather than
  every 60 Hz frame (the transport publishes at 20 Hz); the lobby reads the
  live world instead of decoding that wire form back every frame; a completed
  course announces itself once instead of forcing a full keyframe at 60 Hz to
  every party on the server for seven seconds; keyframes are scheduled per
  game rather than from one global timer; the debug byte counters stopped
  serialising each message a second time; WebSocket per-message deflate is on;
  input-queue expiry sweeps once per moment instead of once per player.
- **Client**: the world is decoded once per receipt instead of three times
  (one decode existed purely to read a player count already on the snapshot);
  delta application no longer clones every value through JSON; sound events
  answer "anything new?" without building sets over lists that grow all level;
  co-op sprite resolution reuses one view object instead of copying the whole
  state per player per frame; a stalled frame catches up 50 ms rather than
  250 ms (which took long enough to cause the next stall); remote
  interpolation is built only when a player has no predicted slot; unchanged
  depth writes no longer queue a display-list re-sort; and held-key
  auto-repeat no longer sends ~30 socket messages a second per player.
- **Fixed along the way**: the broken-brick / spent-block / revealed-hidden-
  block scans were gated on the authoritative render lane, which during play
  is always suppressed by the pending prediction — so in multiplayer they
  never ran. They now run in whichever lane painted, keyed on a change count.

## 2026-08-11 — co-op parity completion (second sweep)

- **Enemies see the whole party**: chasers, Bloopers, Hammer Bros, Lakitu and
  piranha plants react to their nearest active player instead of slot 0, and
  enemy activation follows the party's furthest-advanced member.
- **Projectile systems see the whole party**: any player's stomp defeats a
  Bullet Bill or frenzy entity (per-slot rebound, party-wide score), cannons
  gate and aim per nearest player, and cheep/aerial frenzy regions follow the
  leader. Shared targeting helpers live in `player-targeting.ts`.
- **Pipes, vines and castle mazes work for everyone**: any active player can
  start a warp or vine/fall-exit transfer (the entry records the riding slot,
  who freezes in the mouth as the primary always did) and the completed warp
  carries the whole party; maze checkpoints follow the party's leader, and a
  failed crossing loops everyone back together.
- **Per-player reactions and sound perspective**: co-op head-bonk reaction
  state ticks from each player's own bumps, and `resolveSoundEvents` takes a
  perspective slot so a multiplayer guest hears their own jump/land/bonk/
  defeat/finish instead of the host's.

## 2026-08-11 — multiplayer bug sweep: solidity, names, lifecycle, parity

- **Players are solid online.** Removed the network opt-out from
  player-player collision: online players collide, stand on each other's
  heads, and stacks ride the bottom player, exactly as local co-op bots do.
- **Joiners spawn at the party checkpoint** (the grounded position a revive
  uses) instead of an unvisited camera-centre coordinate that could sit past
  the goal or beyond a short course's edge, where the joiner fell out of the
  world.
- **Every player wears their name.** The slot-0 player had no nickname label
  on any client; the primary nickname now travels with the authoritative
  presentation and floats like the rest. Labels sit a constant five pixels
  above each player's own head (the per-slot stagger floated later slots'
  labels tiles too high) and render above the player sprites.
- **Creator-leave no longer freezes the server.** A completed course whose
  creator had left threw inside the shared authoritative frame loop and froze
  every game; the next course is now hosted by whoever remains (host-first,
  so a rejoined creator's party no longer silently drops a member), and the
  frame loop re-arms even when a tick throws.
- **Client reconciliation holes closed**: a remote player's authoritative
  death/revive now forces reconciliation (a dead teammate used to keep
  running as a locally simulated ghost forever on an idle client's screen);
  prediction no longer advances through a pause; the prediction baseline
  rebuilds on any roster identity change, not just a count change; relayed
  commands are game-id checked.
- **Client robustness**: held keys release on window blur/hide, spectators
  follow the party camera instead of their corpse, a booted player returns to
  the lobby instead of freezing as a ghost, a failed leave/cancel lands in
  the lobby rather than a dead disposed shell, error banners clear after six
  seconds, chat toasts dedupe by server message id, and one presentation
  throw can no longer end all rendering for the session.
- **Engine parity for co-op players**: tiered damage (big shrinks into the
  blinking recovery window; star/god/recovery protect; only small unprotected
  players die), per-player fresh-contact damage edges (no second hit without
  genuine separation, and no insta-death when spawning beside an enemy),
  firebars/podoboos/hammers/Bullet Bills/frenzies/hatched spinies now damage
  every player (stomp-shaped bullet landings exempt), revealed hidden blocks
  are solid for everyone, springboards honour a held jump, a co-op flag grab
  pays the time bonus and grab-height score, and co-op 1-UP mushrooms/coin
  1-UPs count. A teammate's enemy touch no longer reads as the primary being
  hit, nor inoculates the enemy against the primary.
- Also fixed: the asset-coverage unit test compared levels against whichever
  content bundle globbed first (the local-only ROM dev bundle on a developer
  machine) instead of the released bundle named by the content-sets index.

## 2026-08-07 — frontend-designed multiplayer lobby

- Installed and applied the `frontend-design` skill to the trusted-friends
  lobby. The resulting co-op field-house treatment has a deliberately small
  game-world palette, a tide-line heading, grouped controls, explicit labels,
  readable run cards, and an actionable empty state instead of unstructured
  controls and raw text nodes.
- Replaced inline button presentation with a shared multiplayer button class,
  retaining visible keyboard focus and respecting the existing compact mobile
  landscape rules. Typecheck and an isolated real-browser 568×320 journey pass.
- A full browser run revealed that the existing recorded World 1-1 completion
  no longer reaches World 1-2 and leaves state for later tests; recorded in
  BUGS.md rather than misattributing it to the lobby work.

## 2026-08-07 — mobile landscape multiplayer layout

- Made multiplayer panels and gameplay overlays border-box, preventing padded
  chat/menu surfaces from exceeding their viewport-derived widths.
- Added compact landscape rules for the short lobby, chat, Escape menu, and
  error surface, with a real 568×320 production-browser no-horizontal-overflow
  regression.

## 2026-08-07 — multiplayer transport/performance sweep

- Cached the immutable authoritative snapshot receipt until the simulation or
  lifecycle actually changes. Input enqueue and repeated status/debug reads no
  longer encode the same world JSON repeatedly.
- Restricted keyframes and deltas to the sockets of the relevant game's
  current members; a lobby user or member of another game no longer receives
  unrelated world state.
- Replaced browser delta application’s full JSON deep clone with copy-on-write
  patches, preserving unchanged branches between 20 Hz receipts.
- Made leave return and broadcast the changed authoritative receipt immediately
  to remaining members, including an automatic empty-party pause.
- Passed focused runner/transport/service tests, typecheck, and the 13-test
  production multiplayer Playwright suite.
- Replaced the client-selected P pause/resume endpoint with one
  server-authoritative toggle. This makes delayed clients request an action,
  not guess the current phase from an old receipt.

## 2026-08-06 — revive lifecycle sweep

- Removed stale client phase/menu gating from R; the server decides whether a
  player is defeated.
- Allowed revival in a paused authoritative game without implicitly resuming
  the party, with a focused runner regression.

## 2026-08-06 — exclusive multiplayer renderer teardown

- Made a game mount own exactly one renderer/session; re-entry tears down the
  predecessor before a replacement canvas can boot.
- Explicitly silenced BootScene audio during renderer disposal.

## 2026-08-06 — multiplayer completion presentation and Escape menu

- Held a finished authoritative course for a protocol-defined seven-second
  interval; the shared BootScene now plays its established flagpole or castle
  completion sequence locally while server simulation remains frozen.
- Avoided rendering both a server receipt and its predicted successor in the
  same browser paint, removing an unnecessary full-scene redraw at snapshot
  cadence.
- Added an Escape menu with deliberate Leave and all-members Cancel actions;
  cancellation removes the game and returns every connected member to lobby.

## 2026-08-06 — corrected multiplayer pipe arrivals and revive-key routing

- Preserved each authoritative cross-level pipe's declared destination tile
  through runner replacement, so party members arrive at the connected pipe
  exit rather than the destination area's ordinary player-start tile.
- Made R a reliable live-game request: it is never silently gated by a stale
  client spectator flag, while server authority still permits revival only for
  defeated players. The browser surfaces rejected active-player requests.
- Added exact pipe-arrival and physical-key browser regressions; focused core
  tests and the six-journey real-browser multiplayer suite pass.

## 2026-08-06 — completed a multiplayer UI and browser-proof sweep

- Deleted the unmounted legacy game drawer and its obsolete waiting-room
  controls; no gameplay path can construct a menu over the full-viewport
  canvas. The only gameplay interaction surfaces are the T chat overlay and a
  concise network-error notice.
- Retained the typed server semantic tree as hidden, inspectable DOM data, so
  JSON/debug automation survives without affecting rendering or input.
- Rebased real browser assertions on authoritative canvas attributes and
  semantic state rather than retired drawer text. Recording, stress, and
  visual-parity fixtures now creator-end their own games, and the
  administrator journey creates its own target game in an isolated browser
  context.
- Passed the full eleven-test production multiplayer browser suite, focused
  pure multiplayer/server mechanics tests, type checking, formatting, lint,
  and release/server builds.

## 2026-08-05 — corrected multiplayer prediction and recovery contact semantics

- Adopted the standard local-prediction/server-reconciliation split: input
  edges, lifecycle transitions, and state baselines reconcile; held-key
  heartbeats maintain server input without periodically resetting local paint.
- Enforced one active game WebSocket per player session; a replacement socket
  supersedes its predecessor rather than duplicating ordered input traffic.
- Made live-game joining a transport lifecycle edge: it broadcasts the new
  player-slot keyframe immediately rather than relying on a later delta.
- Kept the damage source debounced through enlarged-to-small blinking. Small
  form only dies after it has separated and makes a fresh damaging contact.
- Added pure reconciliation/contact regressions plus real-browser checks for
  heartbeat stability and superseded socket lifecycle.

## 2026-08-05 — fixed stale client prediction after revive

- Confirmed revival was already server-authoritative and preserved the shared
  level/frame; the client incorrectly waited for a new input acknowledgement.
- Made the spectator-to-active lifecycle transition a mandatory prediction
  reconciliation, so `R` restores the player at the party checkpoint without
  restarting the game or leaving a stale dead presentation on screen.
- Added runner and client-prediction regressions, then rebuilt and ran the
  real two-browser multiplayer lifecycle journey.

## 2026-08-05 — fixed authoritative entry-pipe handoff

- Kept public level selection restricted to main courses while registering all
  linked bundled areas with the multiplayer server for pipe destinations.
- The lobby records a valid target during the fixed pipe-entry animation and
  atomically starts the target area's authoritative runner for the current
  party when that animation completes.
- Added regressions for cross-level pipe handoff and World 2-1 piranha
  emergence in the authoritative simulation.

## 2026-08-05 — proved live multiplayer pipe rendering

- Confirmed that the shared World 1-1 data and release asset bundle contain
  the pipe tiles; the first pipe is simply beyond the opening camera.
- Added a physical-key multiplayer browser journey that reaches the first
  pipe, proves its solid collision, pauses the live game, and writes a
  diagnostic canvas capture of the authored pipe cap and shaft.

## 2026-08-05 — restored input after rejoining an empty game

- Distinguished an automatic pause caused by every member leaving from a
  deliberate member P pause in the authoritative runner.
- The first member to reclaim a dormant slot now resumes the retained running
  world and can advance it with ordinary keyboard input; joining never
  overrides a deliberate pause.
- Passed focused server lifecycle tests, type checking, production builds, and
  the real two-browser Playwright journey that leaves, rejoins, and proves the
  authoritative frame advances after a physical ArrowRight input.

## 2026-08-05 — fixed recovery contact re-arm and removed the game drawer

- Re-armed an enemy's damage debounce on the exact recovery-to-small boundary.
  The regression carries a real prior-contact map through recovery and proves
  that continued contact defeats the now-vulnerable player.
- Removed the in-game menu drawer from the mounted gameplay UI. Escape leaves
  unless chat is active, T opens the chat overlay, P toggles pause/resume, and
  R requests an authoritative revive. Paused play shows the frozen game view,
  not a control screen.
- Passed the 84-test mechanics suite, type checking, production build, and
  the real multiplayer browser journey.

## 2026-08-05 — added server-authoritative revive, pause, and usable game chat

- Added a core retained-slot revival operation: it resets only the defeated
  player's runtime at the furthest active party position while preserving the
  shared world. The server exposes it as a player action and sends an ordered
  keyframe to every connected client.
- Added a game-member pause endpoint; it is not restricted to the creator or
  admin. In-game chat is now a readable scrollable log and multiline composer;
  Enter sends and Shift+Enter creates a newline.
- Passed focused core tests, type checking, and the real three-browser
  multiplayer journey. The all-left game persistence and measurable remote
  desync journeys remain explicitly open rather than claimed complete.

## 2026-08-05 — preserved games on leave and added gameplay shortcuts

- A final departure no longer deletes a running party. The runner keeps a
  disconnected dormant slot, reports zero public members, pauses the game,
  and lets the next joiner reclaim the authoritative world state.
- Escape leaves gameplay unless chat is active; T opens the in-world composer;
  P pauses/resumes for any current member. Received messages appear in a
  translucent gameplay feed for ten seconds.
- Extended the real browser journey to cover T chat, Escape's chat-first and
  leave-second behavior, shared P pause/resume, final-member persistence, and
  a new player's join of the paused public game.

## 2026-08-05 — fixed standalone multiplayer content loading

- Found the actual browser request behind `not found (HTTP 400)`: a normal
  `pnpm run build` had overwritten the release client with one that requested
  development-only `/__user-level-cache/` content, which the standalone
  service must not expose.
- Made the normal production build emit static release-content URLs. Rebuilt
  and restarted the service; an actual browser now loads the required manifest,
  presents login, and reaches the lobby by submitting the password form.

## 2026-08-05 — restored client-owned multiplayer death presentation

- Wired authoritative-render presentation into the existing client-local
  death-effect lifecycle, so a reconciled defeated player dismembers locally
  instead of remaining without a death sequence.
- Opened the in-game control drawer automatically for a defeated spectator,
  exposing Leave game; leaving releases the one-game membership and rejoining
  the live party creates a fresh active player in its current screen.

## 2026-08-05 — separated authoritative world commits from predicted paint

- Split the multiplayer Phaser scene's server-receipt and client-prediction
  lanes. Persistent tiles commit only from ordered server state, while moving
  world simulation continues to present at the client's fixed prediction rate.
- Paused and finished snapshots explicitly block stale queued prediction,
  preserving one canonical debug/parity frame for every connected browser.
- Strengthened the two-client visual gate to require each canvas to have
  actually rendered the paused authoritative frame, not merely received its
  WebSocket metadata.

## 2026-08-05 — made stomp presentation client-owned

- Kept the deterministic stomp outcome authoritative, but removed server
  reaction coordinates and remaining-frame values from the painted effect.
  Each browser now derives the effect position from its rendered actor and
  advances an independent fixed-duration visual timeline.

## 2026-08-05 — reran real multi-client acceptance after presentation work

- Ran the four independent, recorded browser journey and eight-client stress
  journey against the rebuilt production client/server. Both passed; the
  recorded first-level and post-handoff frames remain ignored under
  `playwright_adhoc/multiplayer-full-run/`.

## 2026-08-05 — corrected delayed-network cadence evidence

- Made the live browser cadence observation window depend on the intentional
  injected snapshot delay. A 3 s delayed transport cannot produce packets in
  a two-second sample; the updated gate samples after delivery and passed the
  rebuilt real 3 s journey.
- Reran the full production browser suite at both 100 ms and 3 s injected
  snapshot delay. All scenarios pass, including recordings, stress, visual
  parity, local prediction and transport cadence.

## 2026-08-05 — restored strict repository quality checks

- Rebuilt missing lockfile-pinned pnpm store metadata so the transitive-license
  check could execute again, without changing dependencies.
- Extracted repeated multiplayer test setup after the zero-tolerance
  copy-paste gate reported it. The focused test and copy-paste check pass.

## 2026-08-05 — decoupled camera presentation from server receipts

- Kept server simulation authoritative but moved viewport presentation to each
  client's predicted local player with browser-frame smoothing, eliminating
  20 Hz packet-driven camera jumps.

## 2026-08-05 — made live world presentation and game entry immediate

- Multiplayer now presents the full client-predicted deterministic simulation
  every animation frame, not merely the local player transform. Coins, enemies
  and other dynamic world actors therefore use the same 60 Hz visual cadence.
- Re-baseline full-world prediction when an authoritative join changes player
  membership, so existing clients render newly joined players immediately.
- Converted password entry to a real form, so Enter logs into the lobby.
- Lobby Create now creates, starts, and enters the game in one action; browser
  journeys were updated to reject the obsolete waiting-room Start step.

## 2026-08-05 — corrected live multiplayer presentation cadence

- Fixed stomp/score effect durations to advance by authoritative simulation
  frames, so 20 Hz snapshot delivery no longer stretches short visual effects.
- Removed the redundant full Phaser display-list depth sort from every remote
  receipt while retaining the stable depth assigned during object construction.
- Added a real WebSocket-game browser gate that samples animation-frame timing,
  browser long tasks, and live state-keyframe/delta delivery for two seconds.
- Reclaimed only package-manager caches during QA; ignored ROM/reference
  content under `.cache/user-levels` and all requested recordings were kept.

## 2026-08-05 — verified Leave game in the live browser journey

- Identified a stale local server process as the source of an inherited Guest
  game after a manual start request; restarted it cleanly with no games.
- Strengthened the production browser journey so a guest actually leaves a
  running game, returns to the lobby, regains Create game, and leaves one
  authoritative member in the creator's game.

## 2026-08-05 — repaired the real four-player World 1-1 recording evidence

- Found that the prior trace had a controller checkpoint rollback hidden inside
  its recorded commands. That is invalid for a physical-key browser replay:
  playback cannot restore a simulation checkpoint.
- Re-derived a seed-56, small-player World 1-1 run with zero restarts and zero
  rollbacks, stored it compactly, and made the recorder decode that exact
  sequence. Added an authoritative four-player runner regression before the
  recorded browser test.
- Fresh separate Chromium recordings now move four real authenticated players
  from World 1-1 to World 1-2. The screenshots/videos remain ignored in
  `playwright_adhoc/multiplayer-full-run/`; 100 ms and 3 s browser parity
  checks also pass.
- Ran the complete `test:multiplayer-lag` production browser suite at both
  configured delays, covering journeys, administration, stress, visual parity,
  and recordings rather than only the focused replay test.

## 2026-08-05 — restored the complete repository quality gate

- Formatted the reported tracked files, made the catalogue list internal behind
  its validated lookup, and excluded the data-only physical-key replay trace
  from source-copy analysis without changing its zero-tolerance threshold.
- Verified dependency/content/license/vulnerability policies, formatting,
  lint, dead-code, copy-paste, typecheck, all 948 unit outcomes (947 pass,
  one intentional skip), and the production client build.

## 2026-08-05 — removed generic co-op reaction substitute art

- Co-op robot explosions now require the corresponding robot's head, torso,
  arm, and leg rasters; they no longer borrow generic body-part art. Burst art
  is required as well.
- Passed release build, eight independently connected real-browser players,
  and local/server plus two-client raw-pixel parity.

## 2026-08-05 — removed primary reaction-art substitutes

- Made rescue, burn, explode body-parts, husk, and smoke use required authored
  reaction images. Explosion no longer silently changes to a launch animation,
  and a missing husk no longer draws a tinted player texture.
- Production build, real multiplayer journey, and raw-pixel parity pass.

## 2026-08-05 — enforced raster-only tile rendering

- Removed the procedural tile, scenery, and pipe-mouth renderers. All visible
  level cells now require an explicit authored tile image; only `empty`,
  `sky`, invisible goal triggers, and hidden-until-revealed cells intentionally
  paint nothing.
- Passed release sprite coverage, release/server builds, actual mirrored-input
  local/multiplayer play, and local/server plus two-client raw-pixel parity.

## 2026-08-05 — deleted the obsolete procedural actor renderer

- Removed the disconnected geometric actor-renderer implementation and its
  associated actor-shape constants instead of retaining functionally dead
  fallback code. The remaining castle-clear timing and authored-rope constants
  remain as explicit presentation behavior, not substitute art.
- Passed typecheck, release build, real multiplayer journey, and both
  local/server and two-client raw-pixel parity browser checks.

## 2026-08-05 — enforced raster-only dynamic actor rendering

- Converted spawned actors, all projectile families, aerial/hatched/frenzy
  enemies, flame hazards, and moving platforms from optional-image drawing to
  required authored raster art. An unmapped runtime entity now raises its
  specific asset error rather than appearing as a coloured geometric shape.
- Verified the production two-player journey, eight-player WebSocket stress,
  and local/server and two-client raw-pixel browser parity suites.

## 2026-08-05 — enforced raster-only static actor rendering

- Removed the static-actor procedural rendering branch. The boot scene now
  requires the authored asset bundle and an explicit raster for each rendered
  actor, including the generic exit; missing coverage is a visible startup
  error rather than alternate vector art.
- Added a generator assertion that `open-gate` maps to the authored
  `public-exit-arch.png`, then passed release build and production raw-pixel
  local/server and two-client parity browser checks.

## 2026-08-05 — removed player-art rectangle substitutes

- Removed the coloured primary and co-op player rectangle presentation path.
  The existing rectangle is now invisible and serves only as the scene's
  physics/camera anchor; visible gameplay requires authored player sprites and
  fails loudly if they are unavailable.
- Re-ran the production two-player journey plus exact local/server and
  two-client raw-pixel parity checks after the removal.

## 2026-08-05 — tightened release raster coverage

- Changed release sprite validation so visible decorative Empty-collision tiles
  cannot silently use the procedural scenery path. The only tile exemptions
  are intentionally invisible cells.

## 2026-08-05 — replaced generic exit axe art

- Replaced the generated generic axe grid with an original raster signal-arch
  sprite and retained the same `open-gate` manifest contract.

## 2026-08-05 — completed the real four-player World 1-1 recording

- Replaced the fragile relative-delay course driver with a checked-in,
  zero-reset small-player input trace replayed as physical browser key edges
  against the production WebSocket server. Absolute 60 Hz deadlines prevent
  Playwright command overhead from accumulating into late jumps; `ShiftLeft`
  preserves the input layer's exact run-key semantics.
- Four isolated authenticated Chromium contexts now create/join one real game,
  complete World 1-1, render World 1-2 from every perspective, and save four
  ignored videos plus per-level screenshots in
  `playwright_adhoc/multiplayer-full-run/`. Production stress, journey, visual
  parity, and side-by-side lockstep regressions pass afterwards.

## 2026-08-05 — corrected authoritative shared-camera ownership

- Changed the multiplayer runner's camera selection from “first active slot”
  to the active runtime with the greatest forward world position. An idle
  creator therefore cannot pin a party's shared camera while a guest is the
  one actually playing.
- Added a pure runner regression for an idle creator plus moving guest.
  The fresh World-map recording remains deliberately marked open until it
  completes with four real browser videos.

## 2026-08-05 — replaced multiplayer fixture rendering with the release World maps

- The authoritative server parses the selected World map from the release
  content-set bundle, and the multiplayer Phaser scene receives that same
  bundle level input and metadata as normal play. The retired multiplayer-only
  fixture catalogue is gone.
- Deleted the procedural parallax world renderer rather than retaining it as a
  hidden substitute. Multiplayer validates authored sprite coverage before it
  boots a game scene.
- Retargeted visual parity and mirrored-keyboard browser tests to actual World
  1-1. The normal content-set route and a paused server frame produce identical
  1280×720 canvases (zero pixel difference); authenticated two-player journey
  and mirrored input checks pass.

## 2026-08-05 — made authored skins mandatory at startup

- Corrected local server startup to build the release-static client before
  serving it. The normal development bundle refers to a cache-only asset URL
  and cannot serve the required authored skin through the standalone server.
- Removed the silent default/custom boot paths that continued with an absent
  asset bundle. They now fail visibly instead of selecting placeholder/vector
  rendering.
- Rebuilt and restarted the standalone server; the real production
  multiplayer login/create/join/admin browser journey passes.

## 2026-08-05 — restored damage-tier test coverage after actor-spawn migration

- Replaced the hazard test's obsolete hard-coded spawn coordinate with the
  authored player-start actor footprint. This restores actual hazard contact in
  the fixture without altering collision or vitality code.
- The complete core test suite is green: 948 passing tests and one deliberate
  skip; production browser build also passes.

## 2026-08-05 — made delayed WebSocket prediction ordered and visible

- Added a server-monotonic snapshot sequence to the real authoritative
  protocol and to delta baselines. Frame numbers cannot order `waiting` versus
  `playing` at frame zero or a new course after a frame-clock reset.
- Broadcast an ordered state keyframe when an owner starts a game; a lifecycle
  notification alone is not a simulation baseline.
- Changed browser reconciliation to wait for acknowledgement progress. This
  preserves the actual local 60 Hz simulation during a delayed stream instead
  of rewinding it to a three-second-old server state every 50 ms.
- Strengthened the production side-by-side test to require at least two pixels
  of local predicted motion as well as a changed raw canvas. Full real-browser
  suites pass at injected 100 ms and 3 s delay; recordings remain ignored in
  `playwright_adhoc/`.

## 2026-08-05 — unified local and multiplayer course sources

- Added `publicOriginalLevels`, an engine catalogue whose exact source inputs
  are used by both local browser selection and multiplayer server validation;
  removed the parallel multiplayer onboarding map.
- Made profile-save lobby refreshes atomic so a newly selected course cannot be
  replaced by the old default between selection and Create. The side-by-side
  real browser test asserts the outgoing POST body and authoritative snapshot.
- Repaired the shared `pipe-route` source with its required goal tile. Four
  separately recorded browser processes now complete it with real keyboard
  input and all render `enemy-stomp-route`; exact raw canvas parity and the
  eight-client WebSocket stress journey also pass. Artifacts remain ignored
  under `playwright_adhoc/`.

## 2026-08-05 — removed castle-only exit art from the public opening route

- Prevented the generic simulation exit from consuming the bundle's legacy
  axe asset. Party Runway now uses the authored public exit arch, keeping the
  opening environment internally consistent.

## 2026-08-05 — removed multiplayer rendering stalls and populated the opening course

- Removed the duplicate forced Phaser frame, per-frame full-canvas readback,
  and recurring debug PNG encoding that stalled local prediction and audio.
  One bounded initial capture preserves the administrator screenshot workflow.
- Added a browser regression that detects any subsequent canvas encoding during
  normal play, and returned the renderer to Phaser's normal frame lifecycle.
- Added visible original pipe scenery and elevated enemy encounters to Party
  Runway without making the shared opening run a blind obstacle course.
- The four-player recording then exposed a rapid-handoff socket-close
  regression. Completion teardown now confirms against the current server
  snapshot and debug PNGs are downscaled, but the recording remains marked
  failed in `BUGS.md` until its close origin is measured.

## 2026-08-05 — corrected the live multiplayer game, not just a frozen canvas

- Replaced the waiting sidebar and blank control form with a purposeful game
  room: party count, chat, owner Start/End, and Leave are visible before play;
  the canvas is hidden but remains layout-sized for a clean Phaser handoff.
  The actual playing canvas owns the full browser viewport and the drawer
  remains hidden until `M` is pressed.
- Removed primary-sprite fallback rectangles and made remote players use their
  own authored images. Spawn labels stack cleanly for a same-screen party.
- Converted the three multiplayer routes to a canonical 15-tile playfield and
  fixed the deterministic initializer to honour the validated player-start
  actor rather than a stale six-row fixture coordinate.
- Reworked client reconciliation around the full authoritative simulation and
  the authenticated player's own slot, with local fixed-step prediction between
  snapshots. Added a guest-slot core regression.
- Strengthened real-browser proof to require a full waiting view, a full
  playing canvas, actual authored-sprite pixels, mirrored input, and production
  recordings. Exact pixel parity, the four-browser two-course recording, and
  eight-player stress pass; artifacts remain ignored under `playwright_adhoc/`.

## 2026-08-05 — hardened the lobby's one-game lifecycle

- Game creation now enters the authoritative waiting-game view directly,
  instead of making a follow-up lobby render the only path to entry.
- The lobby exposes a single Join action for each other public game; its owner
  Start action lives only in the waiting-game controls and matching semantic
  JSON tree.
- Extended the real production Playwright journey to prove direct entry,
  refresh resume, all three bundled course choices, guest joining, and start.

## 2026-08-05 — made live local/multiplayer comparison repeatable

- Reworked playing multiplayer so the canvas owns the whole browser viewport;
  controls are an `M`-opened drawer after start, with no game-pixel overlay.
- Updated exact raw-canvas parity to 1280×720 and added a real production
  side-by-side harness that mirrors Shift/Right/Space to isolated local and
  online sessions, captures before/after images, and asserts server movement,
  rendered movement, and changed PNGs.
- Added held-input resend/heartbeat and capped per-client debug screenshot
  upload at one image per second. Focused production browser checks pass.
- The four-browser recording exposed a post-level-handoff input failure: PNG
  debug captures exceeded the server WebSocket's 64 KiB limit and closed every
  gameplay socket with code 1009. A dedicated bounded 2 MiB payload budget and
  one-image-per-second capture rate retain debug screenshots without starving
  or disconnecting gameplay. The same recording now reaches Cavern Route with
  open sockets and acknowledged inputs from all four players.

## 2026-08-05 — added and closed an honest single-player/multiplayer lockstep harness

- Added a production Playwright harness that opens isolated local and
  authenticated multiplayer browser sessions at the same viewport, mirrors
  actual Shift/Right/Space keyboard edges, and writes before/after screenshots
  plus renderer receipts to ignored `playwright_adhoc/side-by-side-lockstep/`.
- It checks server movement and the remote BootScene's applied player object
  before comparing the actual canvas PNGs, so state-only success cannot hide a
  frozen or wrong canvas.
- The first honest run exposed a camera-coordinate defect: direct use of the
  protocol's world-left value as zoomed Phaser scroll started the actual
  viewport 403 pixels right. Converting that coordinate makes the real canvas
  change, and inspected captures show the player moving and jumping.

## 2026-08-05 — corrected the multiplayer completion scope

- Audited the live protocol rather than relying on its intended architecture:
  the server is authoritative and clients submit sequenced, expiring queued
  input, but the regular stream still sends full JSON simulation snapshots.
- Found that client prediction reconciles internally but is not applied to the
  canvas; the visible renderer uses the authoritative snapshot directly and
  the remote interpolation buffer is not rendered.
- Recorded the resulting required completion phase in `PLAN.md`: payload
  measurement, versioned keyframe/delta transport, explicit resync/coalescing,
  rendered prediction/interpolation, and recorded four-browser proof at
  100 ms, 500 ms, and 3 s delay. Prior documentation now distinguishes the
  initial feature delivery from this unfinished latency contract.

## 2026-08-05 — completed hybrid multiplayer transport and presentation

- Replaced routine complete-state WebSocket broadcasts with structural deltas
  between periodic full keyframes, plus baseline mismatch resync and stale
  frame rejection; complete snapshots remain available for debug/API use.
- Wired the reconciled deterministic local prediction and remote interpolation
  into the actual Phaser presentation loop, repaired the post-create snapshot
  handoff, eliminated stale multiplayer canvases, and used the server's shared
  camera in the exact-parity reference.
- Proved zero-pixel local/server canvas parity and recorded real four-browser,
  two-transition runs at 100 ms, 500 ms, and 3 s injected delay.

## 2026-08-05 — restored active multiplayer games after refresh

- Added the authenticated active-game summary to the lobby response and route
  restoration directly to the waiting or playing game instead of exposing
  impossible create/join lobby controls.
- Put Start game in the creator's waiting-game panel, which is now the normal
  post-create and post-refresh location, and surface action failures as alerts.
- Proved the full production flow with Playwright: create, reload, automatic
  game resume, second-player join, and creator start.

## 2026-08-05 — fixed the live first-frame multiplayer rendering race

- Waited for BootScene's explicit post-create render-ready signal instead of
  Phaser's earlier active-scene state, preventing an early authoritative frame
  from being overwritten by the scene's empty local seed.
- Re-ran the production standalone create/join/start journey and inspected its
  browser capture: Party Runway now visibly contains the local party and its
  collectible immediately after start.
- Retargeted exact local/server raw-pixel parity to Party Runway, the actual
  default public multiplayer course.

## 2026-08-05 — verified four-player, two-course multiplayer completion

- Strengthened the Playwright recording from isolated contexts to four separate
  Chromium processes: one recorded authenticated session per player. The test
  drives actual keyboard input, completes Party Runway, completes Coinbox
  Crossing, and verifies all four players' authoritative entry into Cavern
  Route.
- Corrected Coinbox Crossing so its visible exit includes an actual goal tile;
  server completion can no longer be blocked by an actor-only exit.
- Reset the client intended-frame clock on a server level transition, preventing
  the new runner from rejecting keyboard input as future-dated.
- Made the multiplayer Phaser shell reliable over repeated transitions: mount
  the host before boot, apply snapshots after explicit scene readiness, apply
  server camera position, tear down old canvases, and size from the rendered
  host rectangle. The acceptance test asserts one 1280×720 CSS/backing canvas
  for every session before taking ignored screenshots and videos.

## 2026-08-05 — multiplayer real-play, layout, and progression closure

- Reworked the game view into a full-height canvas with an optional controls
  drawer, so multiplayer controls do not cover or shrink gameplay.
- Replaced the punishing opening screen with a safe runway and ground-level
  goal. On completion, the same public game advances its existing party and
  chat into the next bundled level rather than tearing down immediately.
- Online co-op players now pass through one another. This avoids an idle
  player blocking the shared screen while retaining the local co-op collision
  implementation for modes that use it.
- Added a production-server, four-independent-browser Playwright journey. It
  records every browser, uses real login/create/join/start/key events, verifies
  movement, four authoritative members after transition, a non-overlapping
  layout, and captures all player views in ignored
  `playwright_adhoc/multiplayer-full-run/`.

## 2026-08-05 — multiplayer stress coverage and local diagnostics

- Added an eight-independent-browser-player stress journey: distinct sessions
  authenticate sequentially (preserving the login rate limit), join one game,
  start it, send keyboard input, verify eight server players, wait for every
  canvas to receive that eight-player snapshot, and save ignored local captures.
- Added optional `LOG_FILE` diagnostics: timestamped, redacted JSON request,
  WebSocket, and process/server errors. Passwords, cookies, chat text, and
  simulation snapshots are excluded. The local server writes
  `screenshots/server.log` for the pending Start-failure diagnosis.
- The stress capture found and fixed a visibility gap: absent optional sprites,
  local and remote primary/co-op players render as distinct pixel fallback
  bodies instead of disappearing.

## 2026-08-05 — corrected local/multiplayer visual proof

- Found that the prior “parity” check compared two multiplayer fallback
  renderers, not local play. Multiplayer now receives the same authored skin
  bundle as local `BootScene`; a missing bundle fails visibly rather than
  silently using placeholder art.
- Changed Docker and standalone browser QA to build the release static content
  required by that bundle. Added an actual local-`BootScene` versus paused
  server-frame test that checks every 1280×720 gameplay pixel exactly, plus
  ignored local and eight-player screenshots under `screenshots/`.

## 2026-08-05 — full authored multiplayer visual parity

- Replaced the reduced multiplayer canvas with the local authored Phaser
  `BootScene` in authoritative-render mode. The server snapshot now includes a
  JSON-safe complete simulation state, preserving map-backed engine state;
  the scene renders it without stepping an independent simulation.
- Bound each original multiplayer avatar to an authored player costume and
  supplied ordered nickname/costume presentation for all same-screen players.
  Two independently authenticated browser clients therefore render the same
  game frame, including different selected characters, rather than generic
  bot placeholders.
- Added an exact local-core/server two-player trace test (12 frames) and a
  real-server two-browser test that pauses an authoritative frame and compares
  all 921,600 raw 1280×720 RGBA pixels with zero differences. It excludes DOM
  controls by reading the canvas buffer itself, not by cropping or masking.
- Admin pause/step/resume now broadcasts its changed snapshot immediately.
  The complete real-server browser suite passes with injected 100 ms and
  3,000 ms snapshot delay.

## 2026-08-04 — multiplayer completion audit

- Replaced the temporary multiplayer canvas with a snapshot-only Phaser
  renderer that applies the authoritative shared camera, interpolated remote
  positions, predicted local position, and bounded screenshot capture. Its
  production-browser canvas output is asserted nonblank.
- Made game chat readable and live-refreshed for game members, cleaned up game
  WebSocket/input/polling resources on every leave/end/completion route, and
  exposed authenticated transport cadence/protocol-error plus per-player input
  acknowledgement-lag metrics.
- Found and fixed a deterministic-core gap: additional co-op players now get a
  finished outcome on goal contact, including the spawn-invincibility period.
  Runner coverage now includes the hard cap, late-camera spawn, spectator,
  and joined-player completion; browser coverage includes protocol mismatch,
  retained screenshot, admin boot/expiry, and visible cross-client game chat.

## 2026-08-04 — semantic browser rendering and hardened control boundary

- Shared the typed semantic UI-node definition between the server layout
  factory and the browser. Each multiplayer screen now fetches and recursively
  renders its exact server-owned tree with stable role, label, action, and
  value metadata, while the authenticated JSON endpoint remains the direct
  machine-readable representation. The administrator login has its own tree.
- Extracted protocol-version validation and the five-attempt-per-minute
  password limiter into deterministic modules with boundary/expiry tests.
  Added a protected admin input endpoint that validates the target player is a
  member of the named game, then routes the command through the same typed
  expiring input queue used by WebSocket players; it cannot mutate game state
  directly.
- Verified the final change with the full repository quality gate and the
  standalone two-browser journey at injected 100 ms and 3,000 ms snapshot
  delay; both desktop and mobile screenshots were captured by Playwright.

## 2026-08-04 — real-server multiplayer browser QA

- Added a separate Playwright configuration that launches the production-built
  standalone service, with no Vite preview substitution. The two-client journey
  proves password login, profile edits, level selection, create/join/start,
  keyboard input, game chat, semantic game-layout JSON, and a desktop capture.
  The administrator journey logs in separately, pauses/steps/resumes that game,
  and captures a 390×844 mobile view. Both journeys pass.

## 2026-08-04 — delayed multiplayer transport proof

- Added a validated test-only standalone-server snapshot-delay switch and ran
  the same two-browser journey at 100 ms and 3,000 ms. Once the WebSocket
  connects, the client renders that pushed stream rather than masking delay
  through polling; polling remains only the connection-establishment fallback.
  Both delayed journeys pass.

## 2026-08-04 — full quality gate restored

- Registered the standalone server and multiplayer browser test entrypoints in
  dead-code analysis, used the multiplayer frame-rate constants at their real
  scheduler/broadcast boundaries, and made implementation-only public types
  private. Refactored an existing duplicated spectator test setup into one
  helper. `pnpm run check` now passes end to end.

## 2026-08-04 — creator end-game control

- Added the creator-authorized end-game service and HTTP route, plus the
  matching browser action. Focused service/lobby tests, lint, typecheck, and
  the production client build pass.

## 2026-08-04 — protocol and password boundary

- Added protocol version 1 enforcement to every authenticated HTTP request and
  each WebSocket message; mismatches fail visibly. Browser QA now sends the
  required header for agent layout inspection. Failed login attempts are
  limited to five per address per minute in the intentionally ephemeral
  standalone process. Full repository and real-server browser gates pass.

## 2026-08-04 — multiplayer leave lifecycle

- Added a deliberate Leave game operation through browser, HTTP, service,
  lobby, authoritative runner, and deterministic simulation layers. Departing
  members are removed and remaining simulation slots are compacted coherently;
  the final departure clears its ephemeral game and releases the one-game
  membership restriction. Focused runner/lobby/service tests, lint, typecheck,
  and production server build pass.

## 2026-08-04 — live client prediction

- Connected the browser's keyboard commands to the same deterministic predictor
  used by its unit tests. A command is validated once, sent with its sequence
  number, applied immediately locally, then acknowledged server positions
  correct and replay only outstanding inputs. The initial screenshot send is
  also guarded until the WebSocket is actually open. Lint, typecheck, and the
  production browser build pass.

## 2026-08-04 — multiplayer completion and 20 Hz snapshot delivery

- The authoritative service continues stepping at 60 Hz but broadcasts normal
  WebSocket snapshots at 20 Hz. A final game frame bypasses that interval so
  every connected participant can render it before the lobby removes the game
  and releases all player memberships.
- The browser now listens for its pushed snapshot stream as well as retaining
  the HTTP polling fallback. On a final snapshot it stops polling, holds the
  completed screen briefly, then returns to the lobby. Focused runner/lobby/
  service tests, lint, typecheck, and production browser/server builds pass.

## 2026-08-04 — remote snapshot interpolation

- Added a small pure remote-player interpolator with a 100 ms render buffer,
  midpoint and late-packet-clamp unit coverage, and browser-canvas integration.
  Local prediction remains separate and authoritative positions still win on
  reconciliation. Lint, typecheck, focused tests, and production build pass.

## 2026-08-04 — local multiplayer audio

- Wired the existing original synthesized `GameAudio` shell to local
  prediction: it resolves sound events from predicted state transitions after
  user input, while the completion snapshot produces one local victory cue.
  The server never receives, stores, or streams audio. Existing audio and
  prediction tests, lint, typecheck, and production build pass.

## 2026-08-04 — shared bundled multiplayer catalogue

- Added three validated, original authored multiplayer levels: Shoreline
  Sprint, Cavern Route, and Coinbox Crossing. Production server configuration
  advertises this catalogue and the browser resolves the selected ID to the
  same deterministic level before creating its local predictor. Catalogue and
  service tests, lint, typecheck, and client/server builds pass.

## 2026-08-04 — dependency security maintenance

- Updated Vite to 8.2.0 and ESLint to 10.8.0 after recording their MIT-license,
  purpose, registry, and age evidence. The Vite update replaces the vulnerable
  nested PostCSS version.
- A scoped pnpm override pins the older TypeScript ESLint dependency edge to
  patched `brace-expansion` 5.0.9 (published 2026-07-30); the newest direct
  TypeScript ESLint release was still inside the project’s three-day adoption
  gate. Dependency policy, vulnerability audit, format, lint, typecheck, and
  browser/server production builds pass.

## 2026-08-04 — trusted-friends multiplayer design approved

- Recorded `PLAN.md` Milestone 9: a single password-gated public lobby;
  creator-started, public, one-level 16-player games; ephemeral lobby/game
  chats; shared current-screen spawning; spectator-on-death; completion when
  any player reaches the finish; and local-only audio.
- Selected a fool-proof first deployment: one standalone TypeScript/Node
  process in Docker Compose behind user-provided Caddy, with no database or
  broker. A bounded typed in-process input queue has sequence ordering and a
  three-second message TTL; the queue boundary remains replaceable should
  multi-instance hosting later require a broker.
- Defined authoritative 60 Hz simulation, 20 Hz snapshots, client prediction
  and acknowledgement replay, plus interpolation for remote players. The
  intended smooth case is ~100 ms latency; server authority and explicit
  correction remain safe through three seconds.
- Defined separate expiring anonymous player/admin sessions and authenticated
  semantic-layout JSON, state/network metrics, screenshots, pause, and
  exact-frame stepping so browser automation and remote agents can inspect
  and test the service. No implementation was included in this planning
  change.
- Reaffirmed the originality boundary: multiplayer avatar labels/art must be
  original, so third-party character identities cannot be shipped as selectable
  avatars.

## 2026-08-04 — multiplayer authoritative-server foundation

- Added original, typed multiplayer identities/avatar roster, a bounded
  per-player ordered input queue with a three-second TTL, 16-player
  authoritative runner, stable co-op spectator slots after death, and
  explicit admin pause/exact-frame-step/resume support. Unit tests pin queue
  rejection/expiry, join spawn, input acknowledgement, spectator retention,
  and game lifecycle.
- Added a single-process Node HTTP/WebSocket service with anonymous 24-hour
  player sessions, separate one-hour admin sessions, password-safe comparison,
  public one-game-per-player lobby, ephemeral rate-limited chats, profile
  changes, game start/join, redacted debug snapshots, and bounded client-sent
  PNG screenshot retention for admin inspection.
- Added a semantic UI-tree API and a real process smoke test (health, password
  login, authenticated layout JSON, profile, game creation). `ws@8.21.1` and
  `@types/ws@8.18.1` are documented against the license/freshness policy.
- Added `Dockerfile`, `compose.yaml`, `.env.example`, and deployment docs for
  a one-container service behind externally supplied Caddy. The first service
  exposes the initial authored bundled level while browser/client integration
  and full bundled-level catalogue remain in progress.

## 2026-08-04 — multiplayer browser route and prediction checkpoint

- Added `#multiplayer`: password entry, profile/avatar picker, public game
  cards, create/join/start controls, lobby/game chat, keyboard WebSocket input,
  a live common-screen canvas, and client PNG screenshot reporting for the
  authenticated admin debug endpoint.
- Added a pure same-core client predictor that applies local commands
  immediately, keeps sequence-numbered pending input, drops acknowledged input,
  corrects from authoritative position, and replays the remaining history.
  Focused unit tests plus lint/typecheck/client production build pass.

## 2026-08-04 — multiplayer level and mode selection

- Added the authenticated bundled-level catalogue endpoint and used it in the
  browser lobby's game-creation controls. Players can now choose a server-
  advertised bundled level and either regular or revenge mode rather than the
  previous hard-coded regular first-authored game. Service tests, lint,
  typecheck, and production client build pass.

## 2026-07-19 — fluid character animation: the drifting princess + Elvis koopa

- The princess (revenge mode) is redrawn at 32x32 (2x detail at the same
  world size) with procedurally composed cloth: profile poses whose gown
  and long hair trail OPPOSITE her motion, a 4-phase walk cycle, a swept
  profile jump, a front-facing flare for straight-up jumps, and a
  parachute-bell fall. Her physics drift to match — fall gravity and
  terminal speed x0.82, jumps x1.06 to compensate (test-pinned) — small
  enough not to change what's clearable. Profile art flips with her facing
  so the cloth always blows against the movement.

- Every playable character now walks with a real time-phased animation
  cycle (the per-speed static frames become alternating frames), and
  enemies support time-phased walk frames: the koopa got an Elvis
  pompadour that swings against his stride (green and red variants).

## 2026-07-19 — audit backlog finished: flowers, Lakitu, squash, sprout sound

- A power-up block bumped by an already-super player yields the STATIONARY
  fire flower (authored "fire bloom" art) instead of the walking mushroom —
  the ROM's size-dependent contents. Lakitu respawns ~10s after a kill
  while his stretch continues (aerial-thrower defeat frames tracked in the
  interaction state, replay-deterministic). The springboard flashes a
  compression squash on launch, and the beanstalk sprout plays a rising
  Sfx_GrowVine-style ratchet.

## 2026-07-19 — fidelity backlog cleared: vines grow, springs boost, blocks react

- Beanstalks GROW like the ROM's VineObjectHandler: the climbable sprouts a
  tile tall and rises ~0.5px/frame to 8 tiles (clamped under the HUD band);
  the climbable region, the cloud-bonus transfer gate, and the stretched
  render all follow the grown extent — you climb only as high as it has
  grown, and the warp waits for the vine to reach it.

- Springboards got the ROM feel: holding jump through the bounce launches at
  a boosted 480 px/s (JumpspringHandler's strong force) vs the passive 360,
  with a dedicated SpringBounce sound event and a synthesized "boing".

- Blocks react like 1985: a head-bonked block hops, a shattered brick bursts
  into four tumbling shards, and a fireball-killed keeper in worlds 1-7 is
  revealed as that world's disguise enemy (ROM BowserIdentities) tumbling
  off the bridge. Wrap-around elevators ride a full-height shaft cable;
  oscillating lifts move at constant speed (sine → triangle wave, the ROM's
  motion); the star's last second telegraphs itself with a slowed blink.

- ROM skin: Bowser's CHR composition rebuilt at the true 32x32 with the
  rear half's 8px drop (BowserGfxHandler's front/rear layout) — it was
  32x24 with both halves level, which scrambled him.

## 2026-07-18 — fidelity sweep: boss, cutscenes, enemies, items, effects

- The keep's boss finally LOOKS like a boss: authored 32x32 warden art (two
  walk frames + a maul-carrying hammer variant) replacing a 16px near-black
  blob, feet planted on the bridge (dropped render baseline). Behavior
  matched to the ROM: the fire variant turns at the bridge edge instead of
  strolling into his own lava, both variants hop on a low deterministic
  cycle, and his flames now pick their flight row near the player (four
  castles' decoded row-1 spawners used to sail every flame overhead).

- Castle-clear cutscene rebuilt as the ROM staged it: axe → plank-by-plank
  chop → boss falls → the hero walks right through the opened gate into the
  inner chamber (camera panning along, feet settled to the floor) → the
  freed friend stands ON the chamber floor with the message above; the
  "Gate reached" prompt no longer bleeds through, and the exit's goal
  column is invisible (an authored axe marks the gate) instead of painting
  a pale pole strip through the wall. Flag levels got the matching ROM
  order: slide → march to the little castle's actual doorway → the castle
  flag rises → THEN the timer-digit fireworks. The WORLD card (with
  decremented lives) now shows on every death retry, preceded by a TIME UP
  card when the clock ran out.

- Enemy fidelity (engine): Bloopers swim the ROM's pulse-up/drift-settle
  cycle and engage by horizontal proximity; Hammer Bros march at a player
  who camps or closes in; cannons fire Bullet Bills toward the player's
  side; Lakitu's eggs arc toward the player. Items: the star bounces away,
  the 1-up walks, block coins pop in a full up-down arc, coins score 200
  (ROM value) and mushroom/flower/star pickups award 1000.

- God-mode burning is now a real animated effect: two flame phases
  flickering at ~10Hz, tongues leaning behind the runner and flipping
  against the direction of movement, for all 8 costumes x 3 tiers.

## 2026-07-18 — 8-4 actually winnable + god-mode lava walking

- 8-4 was never winnable by real play: a day-one guard skipped any pipe
  whose target names its own level — all six 8-4 maze pipes do (in-level
  warps), so none accepted input and every walking route loops by design.
  Self-target pipes are now normalized to same-level warps. Two more gates
  fell in the same sweep: sideways pipe mouths (two tiles tall) only
  accepted entry on their bottom row — a bobbing swimmer at the water room's
  mid-wall exit practically never hit a 16px band (now the full mouth), and
  spent maze checkpoints re-armed on backtracking (now permanently passed).
  Proof chain: `pipe-maze.spec.ts` enters the column-81 pipe and swims the
  water-room exit with real input in the built game;
  `official-smb-hidden-block.test.ts` finds a frame-input window for the
  ROM's intended segment-2 route (hidden block at (150,9) → running-jump
  mount → floating-pipe cap); the disassembly's `L_WaterArea3` ("water area
  used in level 8-4") confirms the underwater passage is faithful content.

- God mode grew real fire-walking: lava is landable ground for an
  undamageable player (engine: lava tile ids join the downward collision),
  presented with per-character on-fire sprites (all 8 costumes × 3 tiers,
  flame-overlay art) and a looping steak-sizzle noise bed. Enemy-contact
  shoves no longer apply in god mode (they could push the player into a
  lava/pit death that god mode doesn't guard), while stomp rebounds and
  star-kill-on-touch behave exactly as in normal play — all three pinned by
  engine tests. Star invincibility remains its own mechanic, not god mode.

- Playthrough driver: cross-level detour pipes whose side room returns
  forward (8-4's water room) count as required in pipe-gated mazes, and a
  water walk-in mouth above the swim line is stroked up to instead of sunk
  onto. The debug snapshot now exposes live enemy actor positions
  (`enemyActors`) so browser tests can time moving-enemy interactions.

## 2026-07-18 — one-request content loading + fetch resilience

- The 503 "Could not start" class fixed structurally: a boot used to fire
  ~380 individual content fetches (sprites, level texts, metadata) — any
  transient Pages/CDN hiccup on any one failed the whole start. The bundler
  now writes a single `bundle-blob.json` per content set (all referenced
  files, base64); the runtime prefers it (a boot is now 3 requests) by
  rewriting the manifest's relative URL sources into in-memory file sources,
  with graceful per-file fallback when the blob is absent. All content
  fetches also retry transient 5xx/429/network failures with backoff.
  (The app code itself was already Vite-bundled — the fragility was request
  count, not bundle size: the whole content set is ~1.6MB.)

## 2026-07-18 — lift rows, 8-4 route verification, screenshot tooling

- All lifts were one row too low (walker "settle" correction misapplied to
  hovering platforms); 8-4's lava shuttle now rides the surface. Census
  regenerated.
- 8-4's pipe-gated maze verified completable end-to-end live (every correct
  pipe lands past its checkpoint; the water room swims through).
- New `scripts/find-map-pattern.mjs`: locate any screenshot structure in the
  committed pack (multi-row ASCII pattern search, `.` wildcard) — so a
  screenshot region is identified exactly instead of guessed.
- Playthrough driver: stall recovery now alternates a flat no-jump walk
  (one-tile crawls are walked, not jumped); default smoke drives 1-3
  directly instead of the flaky vestibule chain; default budget scale 3.

## 2026-07-18 — god mode (and real checkboxes)

- Revenge mode and God mode are now actual CHECKBOXES in the start menu
  (styled to match the select boxes, captioned "Play the stomper" / "No
  damage"), replacing the two-option dropdowns. Same URL mirroring
  (revenge=1 / god=1), autoplay restore, and tutorial spotlight.

## 2026-07-18 — god mode

- A GOD MODE toggle in the start menu (off by default, mirrored into the
  #menu/#play URLs as `god=1`): the player cannot be damaged or defeated by
  enemies, hazards or the timer — power-tier downgrades are discarded, and a
  defeat that coincided with a goal still counts as the finish. Pit falls
  still reset the level (a bottomless pit would soft-lock). Implemented as a
  `godMode` flag in MovementConstants so replay re-simulation stays
  deterministic; engine tests cover enemy contact, tier retention, hazard
  tiles, and the pit exception.

## 2026-07-18 — scrubbable death frames

- Contact deaths append their animation to the timeline as 180 real frames:
  seeks deterministically rebuild the effect at the frame offset, so the
  death sequence is steppable back and forth with the timeline controls
  (buttons/drag/keys); playback replays the death sound once at the death
  moment; the separate realtime finale machinery was removed. The auto
  instant replay is gated to defeats (finish pauses keep the live tableau —
  teleported runs do not re-simulate past the teleport).

## 2026-07-18 — death instant replay

- Every death now auto-plays an instant replay when the timeline opens: the
  final ~3 seconds of the run play back unprompted and contact deaths end on
  the full death animation (explosion, burn, impale, drown-float) as the
  finale. Stale held keys no longer cancel playback (scrub intent = keys
  pressed after the pause).

## 2026-07-17 — playability audit: water solidity, warp zones, cheep levels

- **Water terrain is solid again** (2-2/7-2 and the water rooms): the ROM's
  SolidMTileUpperExt is a lower bound (>= is solid) — an earlier reading
  made all water terrain swim-through, letting players swim past the exit
  pipes into a dead end. End funnels, coral pillars and sea floors block
  like the original; exits verified by live swim-in; BFS proofs green.
- **Warp zones made faithful**: 4-2's {-,5,-} zone warp restored (lone pipe
  = middle slot), piranhas culled from all warp pipes (the ROM's warp
  object kills them), banner shown for single-pipe zones, and destination
  world numbers drawn over each pipe.
- **Cheep-cheep bridge levels verified finishable** — the stochastic driver
  plays both 2-3 and 7-3 (files smb-2-4/smb-7-4) to a finish; the flying
  frenzy is authentically hard, not broken.
- Castle-clear messages confirmed ("another keep" tease vs the 8-4 finale),
  cutscene/Bowser coverage re-run green.

## 2026-07-17 — pipe-exit polish: feet-anchored arrivals, open mouths

- Warp/pipe arrivals are feet-anchored on the target tile (big Mario no
  longer exits half-buried; small players land identically to before).
- The parody skin's sideways mouths now draw a fully dark interior behind
  the rim ring instead of tube panels that read as a closed hatch.

## 2026-07-17 — spawn-faithful enemies: dead records, entry-page culling

- **1-2's exit no longer drops the player onto goombas.** The ROM never
  spawns enemy records already behind the screen: on mid-level entry at page
  P, everything before column (P+1)\*16 is consumed unspawned. Warp arrivals
  now apply that rule when building the target level (entering 1-1's tail at
  page 11 spawns zero enemies, exactly like the original).
- **Never-spawnable records are dropped at decode time** — 1-1's famous dead
  goomba at column 6 (behind the starting screen), a dead koopa in 6-2, and
  one per coin heaven.
- Group enemy records keep the ROM's 24px spacing (HandleGroupEnemies steps
  1.5 columns per enemy), anchored at the trigger column; a displaced enemy
  glyph can no longer overwrite a coin.
- Verified the 1-2 ledge red koopa and the rest of 1-2's roster against the
  raw enemy stream (E_UndergroundArea1) — authentic, unchanged.

## 2026-07-17 — big Mario ducks through one-tile crawls (ROM duck probes)

- **Crouching now shrinks the terrain collider** to the small one-tile box
  (feet-anchored), like the ROM's lowered duck probes — a running duck slides
  through 1-2/4-2's canonical one-tile crawls as big Mario (he was hard-stuck
  before; the map itself is VGLC-verified correct). Standing back up is gated
  on headroom (`playerHasStandingHeadroom`), so a ducked player under a low
  ceiling stays ducked; crouch resizes happen only on transitions
  (`applyCrouchResize`).
- Deliberate anti-soft-lock deviation: horizontal input stays live while
  covered by a low ceiling (a crawl); the original lets you stall mid-slide
  and soft-lock. Open-ground crouch still suppresses the walk exactly like
  the ROM.
- New browser debug hook `setPlayerVitality(kind)` for big-Mario-only test
  journeys; four new engine tests (shrink, pass-through, covered no-stand,
  stand-up).

## 2026-07-16 — sideways pipes render whole (the ROM's four-column layout)

- **Exit/intro pipes no longer render as "half a pipe."** RenderSidewaysPipe
  (disassembly) draws four columns — a two-column left-facing mouth (end
  tiles $1c/$1f + horizontal shaft $1d/$20), joint tiles ($1e/$21), and the
  vertical shaft's right half ($15) full height — where we drew a one-column
  shaft plus the mouth. The decoder now paints all four columns (`{}`/`dD`
  mouth, new `(`/`)` joint glyphs, `pP` shaft), so bonus-room exits read as a
  real pipe with a walk-in side opening.
- **Intro pipes cap at playfield row 7** (IntroPipe blanks the shaft above
  and writes a pipe end), standing on the floor instead of hanging from the
  ceiling.
- **Water pipes use the sideways end tiles** — the ROM's water pipe reuses
  those exact CHR tiles.
- Six new side-pipe tile ids in both skins: ROM CHR compositions in the
  extraction map, rotated-culm art in the parody skin.

## 2026-07-16 — bonus-room exit unsealed, ROM-size small player

- **The 1-2/4-2 shared bonus room no longer seals the player in.** Two
  ROM-verified decoder fixes: the sideways exit pipe's mouth sits at playfield
  rows length−1/length (was one row too high), and alter-attributes background
  switches take effect the column _after_ their position (AreaParserCore
  renders a column's terrain before its objects). The regenerated pack keeps
  every enemy and all completability proofs.
- **Small Mario now occupies one tile for terrain collision** (14×16,
  feet-anchored; powered stays 14×32). The corrected maps route 1-2/4-2's
  exits through the original's one-tile crawl, which a 24px box can't enter.
  The small sprite renders near its authored 16×16 instead of stretched. The
  unit suite (~60 placements/goldens) was migrated by preserving each
  scenario's feet position (+8 on player y); replay goldens were re-adopted
  only where the delta is exactly the collider change (the flying-route pit
  defeat now trips two frames earlier off the lower top edge).
- The stochastic playthrough driver got a stall-backoff (walk left, then
  re-jump) and per-reset sky-mode reroll, and clears 1-2/1-3 including the
  crawl.

## 2026-07-16 — the full flagpole finale, honest pole/pipe rendering, ROM-height pipes

- **Dev-cache freshness gate**: prepare:smb stamps the cache with a
  fingerprint of the content-pipeline scripts, and `pnpm dev` rebuilds the
  content sets automatically when the stamp mismatches — pulling a decoder
  fix no longer leaves a machine playing stale maps (which is how the flag
  fixes looked absent before this landed).

- **The complete end-of-level cutscene now plays**: any flag grab knocks the
  crowning ball off (it pops and tumbles out of the level), the flag lowers
  fully to the pole bottom, the player slides to the base, then **marches
  right and disappears into the castle doorway** — the original's exit walk —
  before the finish overlay arrives. A same-level Retry restores the hidden
  sprite, the ball and the flag (`resetFlagpoleFinishState`), and scrubbing
  the finish replay always shows the player.
- **The pole renders honestly.** The imported goal column no longer paints
  flagpole art from the sky through the ground: the importer extends the
  finish trigger over empty cells with an invisible `goal-reach` tile
  (internal `_` paint character — rejected loudly if authored by hand), so the
  visible pole is exactly the authored rows, the ball sits on its real tip,
  and the ground no longer shows a pole trench. Castle axe columns keep the
  old full-column paint.
- **Pipes finally look like pipes** (the previous castaway skin mapped all
  four pipe tiles to the same bamboo-lattice square): new mouth-ring +
  shaded-body bamboo sprites, and the enterable-pipe cue is a dark opening
  across the whole two-tile mouth instead of a lone teal box (side-entry warp
  shafts get no top cue). And **pipes stand on the ground now**: the decoder
  rendered every vertical pipe one row short (ROM-verified against SMBDIS:
  DrawPipe + RenderUnderPart draw size+1 rows), leaving them floating a tile
  above the floor.
- **Enemy placement survives the taller pipes**: the decoder no longer lets an
  enemy glyph punch a hole in structure (pipes/floors/blocks/hazards) — it
  shifts to the nearest open column, never merges onto another enemy, and
  falls back to the nearest open row above for patrollers authored inside
  raised slabs. Zero enemies lost across the whole pack (glyph-count checked
  against the previous committed maps).
- **Completability stays machine-proven**: 8-4's ROM route (bump the hidden
  block, hop onto the warp-pipe mouth) needed hidden blocks modelled as
  standable in the search; all 54 levels + sub-areas still pass. Committed
  maps, bundles and the census were regenerated in lockstep.

## 2026-07-15 (third pass) — replay shows the death; the flagpole cutscene fixed for real maps; cutscene + Bowser coverage

- **The timeline replay now shows the death on screen.** The replay bar
  reserves bottom space (shorter canvas), and the recorded camera scroll was
  restored top-anchored — the ground, where the death animation replays, was
  cropped out below the viewport, so the whole animation played out of sight.
  Camera snapshots now record the view's world-space BOTTOM edge, and
  scrubbing/replay re-anchor it (`cameraWorldBottom`/`setCameraWorldBottom`);
  `resizeToDisplay` keeps the bottom edge stable across the pause-time shrink
  too. Regression test: death-effects.spec "the timeline replay re-plays the
  death animation on-screen".
- **The flagpole slide cutscene was completely broken on the real SMB maps —
  fixed.** The imported pole column is goal tiles all the way down (the maps
  replace even the ground rows with pole), and `beginFlagpoleSlide` scanned
  only that column for a solid dismount base — never found one, and bailed.
  Any grab froze the player at the contact point: most visibly, jumping onto
  the pole's very top left him perched on the ball with no slide, no flag
  drop. Now: the pole column is the actually-contacted goal tile, the base
  falls back to the adjacent columns' ground, the flag lowers fully to the
  base regardless of grab height (and rests above the ground line), and **a
  grab at the very top knocks the ball off the pole** — it pops and tumbles
  away under gravity while the player slides. The finish overlay still
  arrives after (cutscene completes).
- Review-pass hardening: castle finishes (the axe imports as a goal column
  too) skip the pole furniture and slide entirely — the castle-clear cinematic
  owns that ending; the ball knock and flag drop fire even when the pole has
  no reachable dismount base; the level stays open long enough for the flag
  and knocked ball to land before the finish overlay freezes the scene; and
  `teleportPlayer` fails loudly when the game is paused or the run has ended.
- **Debug/test hooks**: `teleportPlayer(x, y)` on the browser debug API (jump
  straight to a level's end), and a `cutscene` snapshot section (flag slide +
  ball, castle-clear staging, fireworks) — both shell-only test surfaces.
- **Cutscene + Bowser coverage** (new `tests/browser/cutscenes.spec.ts` + unit
  tests): top-grab ball knock + full slide; low grab keeps the ball and still
  lowers the flag; castle-clear fixture (bridge chop → rescue message →
  overlay); the real castle labelled 1-4 (file `smb-1-5` — see
  docs/terminology.md on the intro-vestibule name shift) with Bowser rendered,
  axe finish, bridge chop and rescue; victory fireworks on a lucky timer
  digit. Engine: Bowser soaks four fireballs and falls to the fifth
  (projectileHitPoints), landing on a spiky boss is harmful contact rather
  than a stomp, and flame spawners fire point-blank where cannons hold fire.

## 2026-07-15 (second pass) — per-session DOM roots: the leak class deleted structurally

- Follow-up to the touch-deck fix below: instead of the scene hiding/showing
  its own panels on suspend/resume (bookkeeping every future per-session
  element would have to repeat), **each session now owns one root element**
  (`makeSessionRoot` in `main.ts`: an absolute full-window row `[left panel |
viewport | right panel]`) inside the persistent game layer. Phaser mounts
  the canvas into the session's own viewport, the touch panels flank it inside
  the same root, and the replay overlay mounts inside the viewport — so
  `suspendSession`/`resumeSession` toggle ONE element and `destroySessionGame`
  removes it wholesale. A background session structurally cannot leak DOM into
  the active session's screen, whatever the scene mounts next.
- The scene's suspend/resume hooks shrank accordingly: `onSessionSuspend` only
  silences music and flags `suspended`; `onSessionResume` re-measures the
  canvas (`resizeToDisplay`) because window resizes are ignored while the root
  is hidden (`handleWindowResize` now returns early when suspended — a hidden
  root measures 0×0 and would size the canvas to 1px). The explicit overlay
  hide/re-present and panel hide/show on suspend/resume are gone; pause-time
  panel hiding (under the replay overlay) is unchanged.
- Review-pass hardening: held touch buttons are dropped on suspend (a button
  hidden mid-press never gets its pointerup, so the flag would stay latched
  into the resume); a paused game re-presents its replay bar on resume so a
  resize that happened while hidden re-measures the bar's height/filmstrip;
  the suspended guard lives inside `resizeToDisplay` itself (covers the
  overlay's reserved-space path, not just window resizes); a game-construction
  failure removes its orphaned session root; and `createTouchControls` fails
  loudly on an unmounted canvas instead of falling back to `document.body`
  (a body-mounted deck would escape the session-root lifecycle entirely).
- Verified with the same three touch-emulated flows (suspend→new game,
  finish→replay overlay→new game, resume + close-tabs) plus the full browser
  suite; the `touch.spec.ts` regression test's geometry check now selects the
  active session's elements by "has client rects" (computed `display` no
  longer discriminates — only the suspended root is hidden).

## 2026-07-15 — mobile: suspended sessions no longer double the NES touch deck

- **Bug (reported on mobile): after leaving a game and starting another, the
  play area appeared re-embedded between a second pair of NES control panels,
  shrinking the canvas** (reproduced at 96px wide vs 448px on an 800px screen).
  Root cause: each session's touch panels are DOM siblings of the shared game
  viewport, and suspending a session (ESC/START to menu, "Next level" boot,
  session-tab switch) left the old session's panels attached and visible, so
  every live session contributed a deck. Fixed by hiding the deck in
  `onSessionSuspend` and restoring it in `onSessionResume` (kept hidden while
  paused, where the replay overlay owns the screen).
- **Closing a session tab now actually destroys the game.** Two stacked leaks:
  the scene's DOM teardown (panels, window key listeners, replay overlay) was
  registered only on Phaser's `SHUTDOWN`, but `game.destroy()` emits `DESTROY`
  without a `SHUTDOWN` — teardown is now registered for both via a
  `registerSceneTeardown` helper (runs once, unhooks its sibling). And
  `Game.destroy()` defers work to the next loop step while a suspended
  session's loop is asleep, so the destroy never ran — `destroySessionGame`
  now flags the destroy first and then wakes the loop, whose synchronous tick
  sees `pendingDestroy` and runs the whole teardown immediately (also making
  the unload/HMR paths effective, and avoiding a stray live frame of the dying
  game that wake-before-destroy would step).
- Regression test: `touch.spec.ts` › "a suspended game's deck never doubles up
  beside the next game" — boots a second game over a suspended one, asserts a
  single visible deck hugging the canvas, then closes both tabs and asserts the
  panels and canvases are gone from the DOM.

## 2026-07-12 — session-persistent state, mobile UX, WebGL renderer, end-of-level polish

- **Session-persistent lives, coins, score, and power tier (SMB-faithful).** The
  shell rebuilds a fresh `SimulationState` on every level advance and retry,
  which was resetting these per level. Fixed so each persists across levels
  within a play session and resets only on a new game:
  - **Lives** now come from the engine's `SimulationState.livesRemaining`
    (1-Ups, the every-100-coins threshold, stomp/shell chains, on-death
    decrement); the shell carries the value across rebuilds instead of keeping a
    parallel counter that only credited 1-Ups.
  - **Coins** persist via a new `SimulationState.sessionCoinBase`; the
    every-100-coins 1-Up is computed from the whole-session total so it crosses
    levels, and the HUD wraps 0–99.
  - **Score** is a whole-session running total banked at each score-keeping
    transition (advance, warp, non-game-over retry), instead of resetting to
    000000 each level.
  - **Power tier** (Super/Fire) carries across a level advance/warp and is
    resized to match on spawn; a death restarts small, a non-fatal manual retry
    keeps the entering tier. Documented in `docs/terminology.md`.
- **End-of-level time-bonus countdown.** Remaining time converts to score at 50
  per unit with the clock draining and a rapid blip per unit, animated over the
  level-advance delay (engine computes the final score instantly; the shell
  animates the HUD toward it). Adds a `timed-finish-route` fixture and a
  `SoundEvent.TimeTick`.
- **WebGL renderer (opt-in).** Decoupled the Phaser renderer choice
  (`select-renderer.ts`): a start-menu **Renderer** dropdown plus a
  `?renderer=canvas|webgl|auto` URL parameter, persisted and applied to the next
  game. Fidelity verified pixel-faithful (<0.4% mean channel delta) and WebGL
  context loss/restore verified to recover in-app (Phaser's built-in restore) —
  see decision 0020 and `tests/browser/renderer.spec.ts`.
- **Mobile-landscape UX.** Compacted the start menu (grid; then 3 columns for
  the six fields), the replay overlay, and the level editor (full-height flex
  column) so none scroll on a short landscape screen. Capped the canvas device
  pixel ratio to 2× on touch devices and throttled thumbnail capture (perf), and
  cached the render loop's entity-id lookup sets.
- **Reset saved data.** A confirmed start-menu button clears all
  `regular-mario`-prefixed `localStorage` keys (preferences + saved editor
  levels), leaving unrelated origin keys intact (`reset-stored-state.ts`).
- **Developer docs.** Added `docs/architecture.md`, `docs/terminology.md`, and
  `CONTRIBUTING.md`; cross-linked from the README; documented the
  session-persistent-state model and the renderer.

## 2026-07-12 — ROM hitbox audit; two discrete collision bugs fixed

- **Full hitbox audit vs the ROM's `BoundBoxCtrlData`.** Traced every game
  object's bounding-box index in the disassembly and compared it to our
  colliders. The collision logic is faithful; the geometry is uniformly larger,
  so the game plays harder than SMB. Two discrete wrong-outcome bugs fixed;
  four systemic geometry bugs characterised in BUGS.md (they need a
  render/collision decouple — see the entanglement note there).
- **BUG 1 — cannon Bullet Bills are stompable.** They are in the ROM's
  EnemyStomped set; our decoded metadata never set `stompable`, so a clean jump
  onto one killed the player. Decoder + parser + the five cannon levels'
  metadata now mark them stompable (Bowser flames stay lethal).
- **BUG 6 — stomp on descent at any overlap depth.** The ROM grants a stomp on
  overlap + downward motion; we additionally required the feet to have been
  above the enemy's top last frame, so a deep descending overlap was wrongly
  harmful. `isEnemyStomp` now keys purely on the descent.
- **BUG 2 — Bowser flame collision box.** Introduced a projectile collision box
  decoupled from the render sprite (`hazardInsetXPixels/YPixels`): the flame
  still renders 24×8 but only its centred ~8×6 core is lethal, so flames are
  dodgeable like the ROM's tiny 4×4 hitbox. Threaded through the decoder,
  metadata, parser, spec, and collision.
- **BUG 3 — player object-hitbox.** Added `playerHurtbox`: the player's
  enemy/hazard/item collisions now use a ROM-sized, feet-anchored box (small
  10×12, big 12×24) centred in the terrain collider, instead of the full
  collider. Terrain/movement is unchanged, so this only makes the player _more
  forgiving_ (head-height threats miss the short box, as in the original).
  Wired through the central `playerOverlapsActorPixel` plus the three ad-hoc
  frenzy/spiny overlap checks; contact tests repositioned and the four
  enemy-contact replay-fixture golden states regenerated deterministically.
- **BUG 5 — enemy object-hitboxes.** Added `makeEnemyHurtbox`: standard 16×16
  enemies now collide the player with their ROM _width_ (goomba/spiny/piranha
  10, koopa/buzzy/lakitu 12, hammer bro 8), centred, keeping the render top and
  height. For a grounded enemy only the width and top affect play, so this is
  the ROM's horizontal near-miss forgiveness with the stomp geometry (which
  keys off the enemy's top) left intact — confirmed by the stomp-heavy headless
  playthrough still completing. Custom-collider enemies (Bowser 28×28) keep
  their box. The four enemy-contact replay fixtures were regenerated again.
- **BUG 4 — crouch (big Mario ducks).** Added a `crouching` flag: when big Mario
  is grounded and holds Down (and isn't entering a pipe), step-simulation
  suppresses his walk and stamps the flag onto the player the collision phase
  reads, so `playerHurtbox` returns the ROM's 12×12 duck box — high hammers and
  flames now sail over him. The stomp/knockback rebuilders intentionally drop
  the flag (they leave the ground), so it self-clears. Unit tests pin the duck
  box and the chest-height miss; a step-sim test pins the walk-stop (and that
  small Mario doesn't crouch). Note: the shipped skins have no crouch sprite, so
  he shows his standing pose while ducking — the mechanic is correct.
  **All six hitbox-audit bugs are now fixed; the collision geometry is
  ROM-faithful.**

## 2026-07-12 — Mobile NES control deck flanking the play area

- **Touch controls flank the canvas (left/right), out of the play area.** On
  coarse-pointer devices the game layer is a flex ROW: two console-grey panels
  sit either side of the game viewport, which narrows to fit between them — so
  the deck never overlaps the game and, crucially, a landscape screen keeps its
  full height (we trade horizontal space, not the precious vertical). Left panel:
  a black cross D-pad (all four directions, incl. a touch Up for vine climbs).
  Right panel: SELECT/START pills over the round red B/A buttons (START = the
  pause/menu). A landscape browser test asserts each panel is entirely to its
  side of the canvas, the canvas is narrower than the window but ~full height,
  every control is present, and pressing Right drives the player.
- **Web-touch best practices** (from researching how others build NES-style web
  controls): (1) the browser applies _implicit pointer capture_ on pointerdown,
  which blocks pointerenter/leave — so we `releasePointerCapture` on pointerdown
  and press on pointerenter, letting the thumb roll ◀→▶ across the D-pad without
  lifting (browser-tested). (2) A short **haptic tick** (`navigator.vibrate`,
  no-op on iOS) on each press. (3) A **dead-zone hub** in the D-pad centre.
  (4) `touch-action:none` + `preventDefault` (no scroll/zoom), plus
  `-webkit-touch-callout:none` / `tap-highlight-color:transparent` (no iOS
  long-press callout or grey tap flash). (5) A **size toggle** (⤢, top-left)
  cycles the deck S/M/L via a `--ctl` scale on the panels/buttons, persists in
  localStorage, and re-narrows the canvas live — browser-tested for resize +
  persistence.
- **Deep-link any pack level.** A `#play?...&level=` URL naming a warp/bonus
  sub-area (hidden from the menu picker) now boots that level directly instead
  of falling back to the first main — used by the all-54 position check.

## 2026-07-12 — All-54 exact-position verification

- The content census now pins the exact position of every actor, pipe, and
  mechanism per level plus a tile-grid digest, and a browser journey boots all
  54 pack levels and compares the live scene's rendered actor positions to the
  decoded spec at frame 0. See the census/browser entries in the test suite.

## 2026-07-12 — Piranha-in-pipe occlusion, flag-ball scoring, jscpd boyscout

- **Piranha plants retract into their pipes.** A retracted plant now sinks
  `piranhaSunkenPixels` (24px) below its rim rest position — inside the pipe
  and out of contact range — and its render container draws behind the pipe
  tiles (depth -1), so the pipe hides it while it is down, exactly as in the
  original. The emerge interpolation runs from sunken (fraction 0) up to the
  unchanged fully-emerged apex. New unit tests pin the sunken pause, the
  emerged apex, and the player-near hold-hidden behaviour.
- **Flag-ball grab verified end to end.** The flagpole ball at the pole top
  scores the 5000 band; new pure-function tests cover every height band
  (5000/2000/800/400/100), and a step-simulation test asserts a top-of-pole
  grab both finishes the level and awards 5000. (The ball render, flag slide,
  and completion jingle on grab were already wired.)
- **Boyscout: jscpd clone eliminated.** The two official-pack scenario
  regression tests (`down-pipe-standing-entry`, `maze-gate-crossing`) shared
  an identical scaffolding block that had crept the duplicate-code gate over
  its 0.0% threshold at HEAD. Extracted a shared `sim-scenario.test-support`
  (load a pack level, drop the player at a pixel, build inputs, step N frames);
  both tests now read as just the geometry they assert, and the gate is clean.

## 2026-07-12 — The playthrough driver learns the game; two more fidelity bugs

- **Sixth and seventh fidelity bugs fixed**: (6) the loop-command check is
  a STANDING check — the ROM compares Player_Y_Position exactly and
  requires solid ground, when the renderer (a screen ahead) crosses the
  command's page; the old airborne-crossing model could never pass 4-4/7-4
  legitimately. The decoder, the runtime, and the completability proof all
  model the standing+lead mechanism now. (7) a player standing on a solid
  down-pipe mouth could never enter (centre-row mismatch); both the
  standing row and the overlap row now match, with a permanent regression
  test.
- **Driver route intelligence** (all generic, no per-level scripts): trap
  pipes (backward self-warps) refused, only required pipes (forward
  self-warps) taken deliberately, standing gate crossings with
  climb/ground biases from the next gate's band, pit edge-takeoffs mixed
  with ceiling-safe hops, Bowser-flame hops from live projectile state,
  firebar/podoboo wait-outs, springboard held-jump launches, scripted pipe
  mounts, roof-walk dead-end detection, and a monotone per-level progress
  frontier with clock-healthy resume points.
- **Result**: every main level except the two deepest mazes (4-4, 8-4) has
  a verified full headless completion; a three-level smoke playthrough
  runs in the default suite, and SMB_PLAY_FULL=1 runs the exhaustive
  36-level sweep (28/36 in a single stochastic run, rotating with seed).
  4-4 and 8-4 reach ~60-70% depth (gate 2 / checkpoint 2); their
  completability is proven statically and their mechanics unit- and
  live-verified.

## 2026-07-11 — Headless playthroughs of every main level; ROM dev skin completed

- **Headless playthrough test (new)**: a frame-perfect driver steps the real
  `stepSimulation` engine with a seeded exploring controller — run right,
  bounce-jump, hop onto and press into known pipe entrances, swim altitude
  bands, short-hop the goal staircases — keeping immutable state checkpoints
  and rolling back with a fresh seed (and varied hazard-phase arrival) on
  every death or stall; time-ups re-enter the current level with a full
  clock. It follows pipe transfers across sub-areas exactly like the shell.
  Every main level must reach a Finished outcome against the real engine —
  movement, enemies, hazards, mechanisms, pipes, loop zones, timers and
  scoring exercised end to end, everything but rendering.
- **Fifth fidelity bug (the driver caught it)**: walk-in pipes gated on
  `velocity.x`, but collision resolution zeroes velocity against the solid
  mouth — the trigger could still never fire in real play. It now gates on
  the input direction, like the ROM's facing-direction check on its $6c
  side-collision rule.
- **ROM-extracted dev skin completed** (local-only, never committed): the
  extraction map grew from 29 to 86 numeric compositions — every enemy
  metasprite from EnemyGraphicsTable (buzzy, red koopa, paratroopas, the
  spiny and its egg, blooper, cheep, Lakitu, hammer bro, piranha, podoboo,
  the 4x3 Bowser, bullet bill, jumpspring), the mechanism/projectile
  sprites (firebar orb, hammer, flame, lift plank, flag), fire-tier Mario
  palette clones, and all background scenery/castle/water/coral metatiles
  from the Palette MTiles tables. All 32 menu levels now boot under the ROM
  skin's strict coverage validation with correct themes and full casts.
- `build:release-content` now also copies any locally built bundles (the
  ROM skin) into the served dir, so the dev skin stays playable after a
  release rebuild; fresh clones still ship the authored skin only.

## 2026-07-11 — Every level machine-verified start-to-end; four fidelity bugs fixed

- **Completability proof (new test)**: from every one of the 54 levels'
  player starts, a movement-envelope search (walk, ledge drops,
  rise-then-glide jumps, swimming, springs, moving lifts, pipe/vine/fall
  transfers, loop-zone row gates) must reach a finish. All 54 pass; every
  sub-area is also proven reachable from a main level. The proof caught
  three runtime bugs the test suite had never exercised:
  1. **4-4/7-4 maze checkpoints were impassable** — the decoder emitted
     loop-zone rows in NES screen space while the sim compares grid rows
     (two rows lower); no path could ever satisfy the check.
  2. **2-2/7-2/8-4-water exits were sealed** — water-area terrain painted
     solid walls, but the ROM's player-solidity bound ($61 in
     SolidMTileUpperExt) makes water terrain ($69) and solid-block objects
     ($61) swim-through coral. Water terrain above the floor now decodes as
     a non-solid coral tile (new art in both fallback shapes and the skin).
  3. **Walk-in pipes could never trigger** — the sim required the player's
     centre inside the mouth tile, but sideways mouths are solid, so a
     walking/swimming player rests flush and never overlaps. The trigger
     now probes one pixel past the leading edge, like the ROM's
     side-collision rule.
- **SecondaryHardMode enemies restored (fourth bug)**: the "hard bit" in
  enemy streams isn't second-quest-only — the first quest sets
  SecondaryHardMode from 5-3 onward. The old filter stripped those enemies
  everywhere; now 5-3+ correctly gains its extra cast (5-3's offscreen
  Bullet Bill generators over 1-3's layout, red koopas/paratroopas, extra
  hammer bros in worlds 6-8).
- **Content census (new test)**: per-level counts of every actor id, tile
  id, and mechanism pinned to a committed census for all 54 levels, plus
  assertions of well-known original facts (1-1's 16 goombas + 1 koopa,
  halfway at 82, one boss per castle, the frenzy placements, 5-3's
  bullets).
- **Live-content browser check**: the every-menu-level boot test now also
  compares the running game's snapshot against the parsed spec — level
  dimensions and the full rendered-actor census must match live, for every
  level (it immediately caught a stale release bundle).

## 2026-07-11 — The parody skin is complete: art for every visual element

- **Scenery sprites** (24 tiles): clouds, bushes, generated hill slopes with
  speckled peaks, driftwood fence, tree canopies + bark trunks, mushroom
  stems, bridge rope rails, castle masonry (wall/battlement/window/door),
  and water/lava surface+body bands. The tile renderer already preferred
  skin images, so decoded levels now draw them everywhere.
- **Mechanism art + renderer wiring**: firebar orbs and podoboos (pooled by
  kind), lift rafts (stretched driftwood plank), the goal pennant, player
  fireballs, and the pooled timed hazards routed by id prefix — cannon
  bullets (the slug), castle flame jets, hurled hammers, Lakitu's eggs —
  all render skin art with direction flips, falling back to the old shapes
  for sets without it.
- **Player tiers look different now**: powered wears a crimson-dyed tunic
  and the fire tier sun-bleached whites (palette swaps, the classic way);
  the shell resolves fire → powered → bare for sets without fire art.
- **New cast art**: the "hurler" (hammer-bro stand-in) and "cloud tosser"
  (Lakitu peeking over his cloud) replace the goomba-lookalike rendering;
  buzzies are now bare charcoal shells. Every editor palette actor id
  (buzzy-beetle, chomp-bud, hammer-bro, cloud-tosser, spike-hunter,
  snapper-red/winged, urchin, keep-warden) is covered — no fallback
  capsules anywhere. 86 sprites total (was 37).
- **Boyscout fixes**: (1) hidden blocks placed over background scenery no
  longer punch a sky-colored hole that telegraphs them — the renderer
  continues the neighboring scenery art behind the invisible cell; (2) the
  projectile render pool destroyed nothing, leaking one hidden container
  per shot forever — stale entries are destroyed now; (3) dying while
  holding a direction key no longer instantly rewinds the death-replay
  timeline (held keys are ignored by the scrubber until re-pressed) — this
  was also the root cause of the flaky enemy-contact browser test.

## 2026-07-11 — ROM-exact player physics: speed-indexed jump tiers, real accel/friction

- **Jump tiers** (JumpMForceData/FallMForceData/PlayerYSpdData): jump physics
  are latched from |horizontal speed| at launch — below 60 px/s launches
  -240 px/s with 450/1575 rising/falling gravity, 60–93.75 gets the floatier
  421.875/1350 band, and full run speed launches -300 px/s with 562.5/2025.
  Standing jumps apex exactly 4 tiles and running jumps 5, like the
  original. Releasing the button while rising applies the tier's falling
  gravity (the ROM dumps VerticalForceDown into VerticalForce). The latched
  tier lives on the player state (`jumpTierIndex`) so replays stay
  deterministic.
- **Ground accel/friction from FrictionData**: walking 133.6 px/s²,
  running 200.4, deceleration 182.8 (was 455/640/580 — over 3× too strong).
  Reaching full run speed now takes ~45 frames, like the game.
- **Terminal fall speed** 270 px/s ($04 + $80/256 before the clamp).
- **Swim strokes from tier 5**: stroke -90 px/s, rising 182.8, sinking
  140.6, horizontal capped at 60 px/s regardless of B.
- Replay-fixture golden values regenerated (every route keeps its semantic
  scenario; the collectible route now genuinely collects its shard); the
  browser stomp fixture jumps ~80px out to match the floatier walk-speed arc.

## 2026-07-11 — Playthrough sweep: parody skin covers the piranha (boot fix)

- **An automated playthrough sweep** (bot walks every main level via the
  menu's #play route) caught that **31 of 36 levels failed to boot with the
  parody skin**: the skin had no sprite for `vglc-smb-piranha`, and boot
  validation rejects a level whose actors lack sprites — every level with a
  pipe-dwelling snapping plant. Previous probes had coincidentally used
  piranha-free levels (1-1, castles, bridges).
- Added an original "kelp trap" sprite (carnivorous beach pod on a kelp
  stalk) to the parody set and mapped it to the piranha actor id.
- **New browser test boots every menu level** into a running simulation
  (with a real reload per level) so a missing sprite or import failure on
  any level can't slip through again.
- Verified the fore-scenery decode byte-exactly against the ROM table while
  investigating: type 2 walls (2-1/3-1 style) and type 3 water bands are
  correct; the bridge levels genuinely have no drawn water in the original.

## 2026-07-11 — The scenery layer + halfway checkpoints, flag scoring, first quest

- **Scenery decoded — levels read populated.** The decoder now paints the
  ROM's background scenery tables (three styles × 48 columns, repeating
  every three pages, tracked through mid-level alter-attributes): clouds,
  bushes, hills, fences and trees land in their original columns. Tree
  ledges grow trunks and mushroom ledges grow stems; bridges get rails;
  every level with a start/end castle draws it from CastleMetatiles
  (walls, battlements, windows, door). All of it imports as 24 new
  decorative empty-collision tile ids rendered as flat shapes at
  background depth (skin coverage exempts empty/hidden collision tiles).
- **Castle pits are lava, not water**: both the "hole with water" objects
  and the fore-scenery band render with lava glyphs/colors inside castle
  areas — the ROM draws the same tiles and lets the palette make them red.
- **Halfway checkpoints**: HalfwayPageNybbles decoded per world/slot
  (castles have none); dying at/past the checkpoint column respawns there
  (defeat only — never after a warp, never on time-up back-at-start rules).
- **Flagpole height scoring**: the grab height pays 100–5000 like the
  original's slide bands; tracked separately in the sim state and added
  into the total score.
- **First-quest filtering**: enemy connections flagged hard-mode-only in
  the stream are skipped, matching a first playthrough.
- Pack regenerated: **54 levels committed** (numeric glyph grids only).

## 2026-07-11 — Polish deltas: true endings, hatching spinies, cinematics, editor mechanics

- **Warp progression fixed**: the scene tracks the main level a run belongs
  to. Flag-tail and bonus-room warps (mid-page landings) keep the origin's
  HUD number and next-level chain; a warp-zone jump landing at another main
  level's start retitles the run and advances within the new world; clearing
  8-4 returns to the menu.
- **Water-level exits decoded**: swimming right into the sideways water
  pipe's lower half transfers via the active connection (the ROM's
  CheckSideMTiles $6c rule). 2-2/7-2 now end in the shared flag tail, and
  8-4's water section exits back into the castle at page 16 — past the
  final pipe-gated checkpoint, completing the maze exactly like the
  original (54 levels committed).
- **Castle-clear cinematic**: reaching the axe chops the bridge planks away
  from the axe side, drops the boss off the severed bridge, then shows an
  original rescue message before the finish overlay.
- **Spiny eggs hatch**: Lakitu's landed eggs convert into walking Spinies
  (three live max, goomba-style gravity, harmful on any contact through the
  tiered hazard path, fireball-killable — the fireball is consumed).
- **Visuals**: winged sprites (and fallback wing markers) for paratroopas
  until their wings drop; balance lifts draw their pulley ropes.
- **Tuning**: Bullet Bill speed derives from the ROM's 3x-walker ratio
  (BulletBillXSpdData $18 vs the $08 walker) = 120 px/s; a test pins star
  invincibility ignoring flame/hazard contact.
- **Editor mechanics**: palette entries for the red snapper (ledge-staying),
  winged snapper, urchin (spiked) and the keep warden (five fireballs), plus
  firebar/podoboo/lift markers that export into the mechanics metadata and
  survive import round trips. Share-URL codes for the new items use J-Z
  (A-I stay coin-brick counts); the tutorial tip now stays clear of the
  session tab bar.
- **Pack coherence test**: a committed-content suite validates every level
  parses, every cross-level transfer (pipes, vines, fall exits) targets a
  real in-bounds level, 8-4's checkpoints all have bypass pipes, and every
  castle stages boss + bridge + flames.

## 2026-07-11 — Every SMB mechanic and enemy, for every level

Nine-commit pass that closes the gap between the decoded levels and the full
original game. All facts sourced from the SMBDIS disassembly (the project's
cited RE source) and validated by re-decoding the user's ROM; only numeric
data committed.

- **Complete terrain decoding**: header semantics (timer/entrance/scenery/
  style), the 16 TerrainRenderBits floor/ceiling patterns with mid-level
  alter-attributes (castles and undergrounds finally have their ceilings and
  thick floors), tree/mushroom ledges, bullet-bill cannon columns, bridges,
  exact pipe heights, fixed-row ?-block rows, springs (Y/y), vine bricks (H),
  hidden coin/1-up blocks (i/I), power-up bricks (m), castle demoted to
  scenery. Stream-ordered, **world-scoped area connections**: every warp pipe,
  side exit, intro pipe and vine resolves its true destination; the shared
  underground bonus room returns each world to its own level; warp zones
  derive {4,3,2}/{-,5,-}/{8,7,6} exactly like the game; sub-areas materialize
  per world (52 levels).
- **Full enemy roster**: red Koopas turn at ledges; Paratroopas are winged
  armored enemies (glider/vertical/hopper) whose first stomp drops the wings;
  Spinies hurt when stomped; the Lakitu id bug ($14 vs $11) is fixed so
  4-1/6-1/8-2 get theirs; Piranha Plants auto-spawn in every pipe outside 1-1
  and hold while the player is near.
- **Castle hazards**: rotating firebars ($1B-$1F variants, ~205/146-frame
  revolutions, 6/12 orbs) and leaping podoboos — both pure functions of the
  frame (replay-exact, no new serialized state).
- **Moving lift platforms**: vertical/horizontal oscillators, wrapping
  elevators, drop lifts, rope-linked balance pairs that detach past the rope
  limit; the player lands on, rides, and is carried by them.
- **Aerial frenzies**: leaping flying-Cheeps over the bridge levels and
  offscreen Bullet Bill volleys (worlds 5+ only — the ROM's world gate is why
  1-3 and 5-3 share an area but only 5-3 gets bullets). Both stompable.
- **Bowser guards every castle**: spiky (stomping hurts), five fireballs to
  fell (new multi-hit tracking), flame volleys from the $15 spawners, hammers
  from world 6 (throwing-enemy variant); the **axe ends the level** where the
  original's bridge chop does, behind a real plank bridge.
- **Castle maze loops**: the LoopCmd checkpoints for 4-4, 7-4 (two three-part
  groups) and 8-4's pipe-gated water maze — wrong row ⇒ back four pages.
- **Vines & coin heavens**: vine climbs transfer to the cloud bonus areas
  (and 4-2's {8,7,6} warp zone) via a synthetic pipe entry; cloud areas use
  the cloud terrain override and return the player to their source level's
  entrance page when they drop off the end.
- **Tiered hazard damage**: hammers/bullets/cheeps/flames/hazard tiles now
  shrink big Mario into the recovery window instead of defeating outright;
  recovery and star protect.
- **Skin coverage**: parody sprites for the new cast (red snappers, urchin,
  castle warden, bullet slug, driftwood cannons, vine springs, plank
  bridges); hidden blocks exempted from sprite-coverage validation (they're
  invisible). All 52 levels import, boot, and play; 709 unit + 100 browser
  tests green.

## 2026-07-06 — Deploy stamp, level-complete UX, water world & shabby soundtrack

- **Deploy-info footer**: every page stamps the deployed commit SHA + build time
  in the viewer's own timezone (Vite `define` bakes in GITHUB_SHA / git HEAD + build
  time); pointer-events:none and skipped under automation so it can't perturb
  screenshot baselines.
- **Level-complete bar**: on a finish the pause/replay bar promotes itself — a
  gold-bordered glowing background, a glistening "LEVEL COMPLETE / Press N" banner,
  and a bigger shimmering "Next level" button; pressing N advances to the next level.
- **Water-world merman**: the swim sprite is a side-profile fish-person (profile
  head, stroking arm, teal tail + aqua fluke) that mirrors to face his travel
  direction; two frames animate an arm-stroke/tail-flick only while moving, and he
  holds the swim pose for all water movement. Air bubbles are near-transparent with a
  white-blue rim + specular highlight. Horizontal water resistance makes swimming
  slower and floatier (tuned-to-feel; SMB swim constants aren't source-verified).
- **Shabby soundtrack** (new default "Sound" option): the melody channel is sung as
  a baritone "ba ba ba" — a sawtooth glottal buzz + vibrato through three "ah"-vowel
  formant filters, gated by a "ba" plosive envelope, folded into the baritone
  register — while bass/harmony stay chiptune. "Classic" keeps the all-chiptune track.

## 2026-07-06 — Enemy-contact & rendering fixes

- **Faithful Koopa stomp on the ground**: `isEnemyStomp` keyed the stomp on the
  post-landing velocity, so a fast drop onto a grounded enemy (which lands the same
  frame, zeroing velocity) read as a harmful side contact and killed the player.
  Now keyed on the actual descent past the enemy's top; a persistent side overlap
  still stays harmful.
- **Stomp rebound for shells**: only defeating a simple enemy bounced the player up;
  shelling a koopa or kicking a shell did not, so the player stayed on the fresh
  shell and it could hit him the next frame. Now every stomp/shell/kick rebounds,
  lifting him clear.
- **Crisp HiDPI/retina rendering**: the RESIZE scale mode sized the canvas to CSS
  pixels, so retina upscaled a half-resolution canvas and blurred everything (HUD
  text most visibly). Now the backing store is window × devicePixelRatio at the CSS
  box size — native resolution — sized before the camera is configured to avoid a
  first-frame scroll transient. HUD text is also larger and rasterized at on-screen
  size.

## 2026-07-05/06 — Level editor/designer, enemies, music, themes, mobile

- **Level editor / designer**: paint tiles (mouse + touch, two-finger scroll),
  brick/question/hidden blocks, coin blocks (stack coins; painting a coin embeds it
  into any block keeping the block's look), Bullet Bill cannons, piranha plants;
  multiple areas with placeable, connectable **warp pipes** (teleport in play);
  per-area overworld/underground/castle colour themes; prominent menu button + a
  guided tutorial; shabby-only tileset with persisted choices; play-from-creator
  that preserves areas across play and round-trips official levels.
- **Enemies**: Piranha Plant (pipe emerge, non-stompable, fireball-killable), Buzzy
  Beetle (fireproof armored), Hammer Bro / Lakitu / Chaser exposed in the editor,
  Bullet Bill projectiles. Full faithful Koopa lifecycle: stomp → resting shell →
  kick into a slide (flattens enemies) → stop → re-emerge into a walking koopa with
  a wobble tell. Removed the spurious 1-1 start Goomba.
- **Scoring parity**: faithful stomp-chain sequence (100/200/400/800/1000 + 1-UP)
  and kicked-shell kill chains scoring the full rising sequence.
- **Audio**: decoded the original ROM music (all 3 channels, numeric-only) at the
  correct tempo and play it per theme; a transcribed per-theme song suite.
- **Themes + water**: overworld/underground/castle/water themes drive palette,
  backdrop, and parallax; official levels themed from the ROM area type; pipe warps
  switch a section's theme. Water swimming physics + swimming sprite + air bubbles.
- **Progression + HUD**: official levels ordered by world (1-1 … 8-4, warps last)
  with classic HUD numbering and a "Next level" button on the end-of-level overlay.
- **Multi-session tabs**: several games/editors as switchable sessions with a
  session bar; input routes only to the active game.
- **Mobile**: landscape play with console-style thumb controls + a rotate prompt.
- Two-tone parallax hills; dedicated climb pose; shabby head-bonk feedback.

## 2026-07-03 — Viewport, replay timeline, warp pipes (forward)

- Scale.FIT → RESIZE with an integer camera zoom so the world fills the window;
  flagpole finish with slide.
- **Pause + video-editor timeline** (`P`, or on run end): a DOM overlay recording
  every run (per-frame input + a state keyframe every 300 frames + a thumbnail every
  30), with 60fps playback (camera restored), scrub, a filmstrip, and export to a
  replayable `run.json` or `.zip` (verified pixel-for-pixel). See
  `docs/run-recording-format.md`.
- **Forward warp pipes**: the ROM decoder links an enterable pipe-warp to its
  destination sub-area and emits a transition; the shell loads the target and drops
  the player in (verified 1‑1 → underground coin room). Return trip still open.

## 2026-06-26 → 07-02 — Foundation through faithful mechanics (Milestones 0–8)

- **Toolchain + governance**: `pnpm` (TypeScript/Vite/Vitest/Playwright), AGPL, and
  pre-commit gates (format, lint, typecheck, dead-code, copy-paste, vulnerability,
  license, dependency-age); continuity docs.
- **Deterministic functional core**: branded types/units, validated `LevelSpec`,
  fixed-step simulation (movement, solid collision, contacts, outcomes,
  collectibles, enemy interactions, post-outcome freeze, retry), coyote-time, jump
  buffering, variable jump height, pit/underside defeat, and replay fixtures.
- **Phaser/Vite shell**: input→command mapping, render-from-state, camera follow,
  outcome feedback, Playwright QA; VGLC-text and Tiled importers to `LevelSpecInput`.
- **Faithful mechanics + scoring**: power-up tiers, koopa/shell gravity, goombas
  walk off ledges, classic scoring/lives, faithful HUD, parallax background.
- **Content sets (Decision 0019)**: composable asset sets × map sets with a
  `content-sets` CLI, a Skin × Map × Game-Mode start menu behind a fail-loud
  sprite-coverage gate; the authored "Shabby Castaway" parody skin (build-time
  generated sprites, no ROM).
- **ROM pipeline (Decision 0018)**: `acquire`/`extract`/`prepare`/`capture`/`verify`
  scripts (no hardcoded sources) turning the user's own ROM into numeric palette
  sheets + documented sprite compositions and headless reference-frame checkpoints,
  all under ignored `.cache/`.
- **ROM level decoder** (`scripts/decode-smb-level.mjs`): follows SMB's area/enemy
  pointer tables into the engine grid; all 36 areas (1-1 … 8-4) build into the map
  pack (`docs/smb-level-format.md`). Replaced the lossy VGLC reconstruction.
- **Compatibility importers (Milestone 7)**: VGLC SMB text + multi-layer importers
  with metadata sidecars and a `CompatibilityProfile` model, each fail-loud on
  unrepresented symbols; browser user-asset import; corpus/assets kept under ignored
  `.cache/user-levels`.
