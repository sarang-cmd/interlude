# Interlude

**Arcade for the wait.** Interlude is a Manifest V3 Chrome extension that puts a
small game in the margins while an AI response is generating. Its restrained
amber CRT cabinet stays hidden while the site is idle.

## Screenshots

| Browser arcade                                                                                             | Extension popup                                                                              |
| ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| ![Noughts and Crosses in the browser arcade, with the 24-game picker](docs/screenshots/browser-arcade.png) | ![Noughts and Crosses in the extension's popup arcade](docs/screenshots/extension-popup.png) |

**Inline cabinet** on a synthetic chat test fixture:

![Breakout running inside an Interlude cabinet beneath a simulated thinking indicator](docs/screenshots/extension-inline.png)

These screenshots show a local source build, not the published v0.2.0 release;
the popup arcade is not included in that release.

## Play in your browser

Visit [interlude-sepia.vercel.app](https://interlude-sepia.vercel.app/#arcade) to
play in your browser without installing anything. Choose a game and press
**Start**, then use the keyboard, the on-screen touch controls, a mouse, or a
standard gamepad. Press **P** to pause or resume; sound starts muted. The
arcade freezes while it is out of view. Website high scores are stored in that
browser, separately from extension scores; if storage is blocked they last only
for the current page session. The web arcade does not connect to your chats.
Install the extension below if you want the cabinet to appear inside a chat.
The source includes the full 24-game roster on the website and extension. The
first seven new board games have five CPU difficulty levels. Website-only modes
include shared-board games, private hand-offs, races, a QUICK DRAW duel, and
2048 co-op. LETTERS has general, study and session-only custom word lists.
Watch and local matches do not change solo records. The published v0.2.0
extension release contains the earlier eight-game build; build from source for
the 24-game extension until a newer release is published. Speed controls cover
25% to 400%.

To try the browser arcade locally, run `npm ci` and `npm run dev:website`, then
open the local URL printed in your terminal.

> Claude, ChatGPT and Gemini use structural signals. ChatGPT and Gemini are
> **BETA**. Automated site checks use synthetic pages rather than signed-in
> sessions. Site interfaces change over time.

## Install

1. Download a release zip and verify it against `SHA256SUMS.txt`, or build it:
   `npm ci && npm run build` (Node.js **20.19+**).
2. Extract the zip. In `chrome://extensions`, enable Developer mode, choose
   **Load unpacked**, and select the extracted folder containing `manifest.json`
   (or the repository's `dist/` after building).
3. Reload an existing Claude, ChatGPT or Gemini tab once after installation.
   Start a conversation and send a prompt taking more than 500 ms. The cabinet
   appears below the recognized thinking indicator. If no safe inline anchor is
   found, it stays hidden instead of covering the response.
4. Click the game, or press **Alt+G** and a game key. **Escape** returns focus to
   the composer. When a response finishes, the run freezes; resume or close it.
   Auto-close is on by default with a **10-second** grace period.

The published toolbar popup offers **pause for one hour**, **pause until
tomorrow**, and an options link; the first button becomes **resume now** during
a pause. This branch adds **Play a game** directly in the popup, even when no
chat is generating. It uses globally enabled games, global control and CPU
settings, extension-local scores and Focus Guard; site-specific overrides still
apply only in their respective sites. Back or closing the popup ends the run.
This popup addition is not in the published release yet. The cabinet's gear
opens quick controls for game, volume, size and placement.
**Options** has searchable categories, individual/section resets, a changed-only
filter, Global/Claude/ChatGPT/Gemini profiles and a playable non-recording
preview. Site-specific values override global values, then schema defaults.
Settings apply live; extension installation or replacement itself requires the
normal one-time tab reload.

## Cabinets

| Game                | Play                                                                            |
| ------------------- | ------------------------------------------------------------------------------- |
| SNAKE               | Queued turns, optional wrap, bonus food.                                        |
| BREAKOUT            | Angle shots, bricks, power-ups and levels.                                      |
| FLAPPY-STYLE FLYER  | One-button flight through gaps.                                                 |
| 2048                | Slide, merge, undo and best tile; 90-second clock by default.                   |
| PONG                | Configurable AI and match length.                                               |
| BLOCKFALL           | Seven-bag pieces, kicks, hold and ghost.                                        |
| ROCKFALL BELT       | Inertial flight, splitting rocks and shields.                                   |
| ENDLESS RUNNER      | Tap or hold to vary jump height.                                                |
| NOUGHTS AND CROSSES | Three board sizes against CPU; hot-seat on the website.                         |
| DROP FOUR           | Seven-column gravity board against CPU; website hot-seat.                       |
| FLIP DISC           | Eight-by-eight disc-flipping against CPU; website hot-seat.                     |
| DRAFTS              | Draughts with captures and kings; website hot-seat.                             |
| DOTS AND BOXES      | Draw edges and complete boxes; website hot-seat.                                |
| FLEET               | Find a hidden fleet; private website hot-seat.                                  |
| HAND SIGNALS        | Three or five signals; secret website hand-offs.                                |
| SWEEP               | Clear a minefield; website split-screen race.                                   |
| PAIRS               | Match cards; website turn-based play.                                           |
| DARK ROOM           | Find a key and escape a dark maze.                                              |
| SLIDE               | Solve a sliding-tile puzzle; website split-screen race.                         |
| ECHO                | Repeat a growing sequence; website turn-based challenge.                        |
| CODEBREAK           | Crack a code; website secret-setter mode.                                       |
| QUICK DRAW          | Reaction challenge; website simultaneous duel.                                  |
| LETTERS             | Guess a word from general, study or a pasted list; website secret-setter match. |
| POP                 | Pop timed targets; website split-screen race.                                   |

Each cabinet has configurable enablement, speed, difficulty, mute and key
bindings. Keyboard input is focus-gated; pointer, touch and standard gamepad
controls can be switched independently. The game picker supports last played
and random among enabled games. See the [game roster and mode reference](docs/REQUESTED-GAMES.md)
for the full list and where each mode runs.

## Focus Guard and data

Only active play is counted; paused and hidden-tab time does not count. Daily
play records and scores are local. Optional budgets, threshold nudges, quiet
hours, Study Mode and a session summary are available in Options. **Budgets,
nudges and lockout are off by default.** If a user explicitly enables lockout,
the cabinet shows `OUT OF COINS. BACK TO WORK.` at the budget and will not open
until the next local day or lockout is disabled. Multiple active tabs share
serialized play-time totals. Export/import settings and local records as JSON or
confirm a wipe under **Data**. Close supported chat tabs and any open popup
game first so they cannot write new records. If Chrome sync cannot be cleared,
the UI reports the partial wipe and asks you to retry; a local fallback prevents
old settings reappearing.

## Diagnostics and privacy

Options → **Diagnostics** shows the selected site's structural signals,
selector fallback matches, mount, state, recent timeline, host theme, measured
signal-to-frame time and remote-check status. A clean report and prefilled
GitHub issue omit chat text, page titles and URLs, selector text and account
information. Review before sharing. The selector bench accepts structural CSS
candidates and applies local overrides immediately.

Adapters inspect DOM **structure and timing**, not conversation content. There
is no analytics. Settings use `chrome.storage.sync` where available with a local
fallback; scores, statistics, local selector overrides and response-time averages
stay in local storage. An optional timing-only stream hook is off by default;
it never reads chunks or votes on generation.

An optional signed selector check is off by default; an optional release check is
on by default. Both use static credential-free GETs with no application-added
identifiers or custom headers. Browsers and servers still see ordinary network
metadata. The static metadata service is hosted at
`https://interlude-sepia.vercel.app`. **The selector feed is signed with a
staging key and is not production-ready**; leave it off until the key is rotated
securely offline. See [privacy](docs/PRIVACY.md) and
[security/key handling](docs/SECURITY.md).

## Development and release

```sh
npm ci
npm run format:check && npm run lint && npm run typecheck
npm test                         # Vitest, including fake-clock and privacy tests
npm run build                    # source and built-extension privacy audits
npm run build:website            # playable static site and metadata in deployment/web-dist/
npm run dev:website              # development server for the browser arcade
npx playwright install --with-deps chromium
npm run test:e2e                 # builds the site; tests it and the real extension
npm run package:release -- v0.2.0 # versioned zip, latest zip, SHA-256 file
```

The website remains a static Vite build: no game server or account is needed.
The Vercel project uses `deployment/` as its root, with source files outside the
root directory enabled, so `deployment/vercel.json` can install dependencies
and run the website build from the repository root. The output preserves the
selector and update JSON routes. Other static hosts need equivalent CORS headers
for those routes.

The CI workflow runs these checks and publishes the **validated** build to a
GitHub Release on a matching `vX.Y.Z` tag. A tag must match `package.json` and
`manifest.json`. The public repository is
[github.com/sarang-cmd/interlude](https://github.com/sarang-cmd/interlude).
See [contributing](CONTRIBUTING.md),
[architecture](docs/ARCHITECTURE.md), [adapters](docs/ADAPTERS.md),
[design rules](design/DESIGN.md) and [changelog](CHANGELOG.md).

MIT licensed. Bundled fonts are SIL OFL 1.1; notices are in
`public/fonts/licenses/` and included in the built extension.
