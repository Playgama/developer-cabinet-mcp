# Playgama Developer Console MCP Server

Publish and manage your HTML5 games on [Playgama](https://playgama.com/mcp/) straight from your
AI agent — Codex, Claude Code, Cursor or VS Code. Full guide: [Playgama wiki](https://wiki.playgama.com/playgama/mcp).

The server is hosted by Playgama. There is nothing to install or run and no token to copy — you
give your client the endpoint below, sign in to the console in the browser it opens, and allow
the connection.

## What you get

- **Publish in minutes** — ask your agent, get a public playable link back.
- **Get the audience** — the game takes its first players from the Playgama network, and
  Playgama DSP can send more the day it goes live (beta). The agent can start that campaign
  itself with `start_qualification_traffic`; share the game first and the boost is free.
- **Start monetization** — rewarded, interstitial and banner ads switch on through
  [Playgama Ad](https://playgama.com/adv) once the game clears the session threshold
  (access by request).
- **Improve a game from telemetry** — the agent can instrument the game, inspect compact
  preaggregated event, trend and session views, read the errors the Bridge SDK caught while
  players played, and use the evidence to find progression, performance or crash problems. Playtime, retention and revenue reports remain in the developer dashboard;
  payouts start at 100 USD.

| | |
| --- | --- |
| Endpoint | `https://developer.playgama.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 — the client discovers it from the endpoint |
| Connected agents | See and revoke them at [developer.playgama.com/mcp](https://developer.playgama.com/mcp) |

You need a Playgama developer account with the sign-up finished. A connected agent reaches the
games of your own organization and nothing else. It stays connected while it keeps using the
server; revoke it on the same page and it is refused on its next call.

**Every game needs the [Playgama Bridge SDK](https://wiki.playgama.com/playgama/bridge-sdk/getting-started)
integrated — a game in qualification included.** If your game does not have it yet, the agent integrates it
before the first upload: `get_bridge_sdk_docs` serves the docs, starting with their required
steps, and `get_game_checklist` serves the numbered
[Game Requirements](https://wiki.playgama.com/playgama/game-requirements) every game and its
archive must meet. A build in which the SDK was not detected is not published, and qualification takes
**Playgama Bridge 2.2.0 or newer** only.

Questions: [developer.success@playgama.com](mailto:developer.success@playgama.com)

## Connect

Every client below opens the browser the first time it connects. Sign in to the console if you
are not signed in, check the account and the agent, and allow it.

### Codex

```sh
codex mcp add 'playgama-developer-console' --url 'https://developer.playgama.com/api/mcp'
```

### Claude Code

```sh
claude mcp add --transport 'http' 'playgama-developer-console' 'https://developer.playgama.com/api/mcp'
```

Then run `/mcp` in Claude Code and choose the server to sign in.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "playgama-developer-console": {
      "type": "http",
      "url": "https://developer.playgama.com/api/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "playgama-developer-console": {
      "type": "http",
      "url": "https://developer.playgama.com/api/mcp"
    }
  }
}
```

### Claude Desktop and claude.ai

Settings → Connectors → Add custom connector, with the endpoint
`https://developer.playgama.com/api/mcp`.

### A token in a config from before OAuth

If your config still sends an `Authorization` header with a `pgm_mcp_` token, it keeps working
for now. Remove the header and connect again as above.

## Tools

The authoritative list is what the server answers to `tools/list`. Five tools were renamed in
1.13.0, when the sandbox became qualification; their former names — `publish_sandbox`,
`get_sandbox_state`, `get_sandbox_share`, `get_sandbox_traffic`, `start_sandbox_traffic` — are
still accepted in a call, but are no longer listed. As of version 1.14.0:

| Tool | What it does | Kind |
| --- | --- | --- |
| **Games** | | |
| `list_applications` | Lists your organization's games, newest first | read-only |
| `create_application` | Creates a new game as a draft | write |
| `get_application` | Reads a game's saved form, archives and media | read-only |
| `update_application_form` | Saves form fields; fields you leave out keep their values | write |
| `get_game_categories` | Reads the categories `update_application_form` takes for `category`, in priority order, and how to choose one by the core mechanic | read-only |
| `get_submission_state` | Tells whether the game can be submitted to moderation now, and why not | read-only |
| `list_moderation_comments` | Reads the moderation correspondence on a game | read-only |
| `get_launch_steps` | Reads a game's launch path in order — archive, Bridge SDK, covers, screenshots and videos, form, qualification, share, traffic — with the current step and the tools that move each one | read-only |
| **Builds** | | |
| `start_archive_upload` | Starts a zip upload and answers a one-hour upload URL | write |
| `confirm_archive_upload` | Adds the uploaded archive to the form and starts unpacking | write |
| `get_archive_status` | Reads unpacking progress and the build check | read-only |
| **Covers** | | |
| `start_cover_upload` | Starts a cover upload for one slot: square, portrait or landscape | write |
| `confirm_cover_upload` | Checks the image and puts it in its slot | write |
| **Screenshots and videos** | | |
| `start_media_upload` | Starts an upload of a screenshot, the trailer or another video | write |
| `confirm_media_upload` | Checks the file's format and shows it in the form; a new trailer replaces the old one | write |
| **In-app purchases** | | |
| `list_in_app_products` | Reads the in-app catalog with its checksum | read-only |
| `replace_in_app_products` | Replaces the whole catalog; products left out are deleted | write |
| **Leaderboards** | | |
| `list_leaderboards` | Lists a game's leaderboards | read-only |
| `create_leaderboard` | Adds a leaderboard | write |
| `update_leaderboard` | Changes a leaderboard's name, type or score order | write |
| **Testing** | | |
| `get_archive_qa_tool_link` | Opens an uploaded build in the Playgama QA Tool | read-only |
| `get_local_game_qa_tool_link` | Opens a game served from localhost in the QA Tool | read-only |
| **Docs** | | |
| `get_bridge_sdk_docs` | Reads the live Playgama Bridge SDK wiki, the whole index or one page; start with the required steps on `api` | read-only |
| `get_game_checklist` | Reads the live game requirements — every numbered rule a game and its archive must meet — in one call | read-only |
| `get_game_guides` | Reads the live guides — recommendations on layout, controls, sound, saving, monetization and performance — the index or one guide | read-only |
| **Game telemetry** | | |
| `get_game_telemetry_guide` | Reads agent-only instructions for instrumenting a game and interpreting telemetry | read-only |
| `get_game_telemetry_analytics` | Reads a compact overview and paginated event inventory for one game | read-only |
| `get_game_telemetry_event_analytics` | Reads preaggregated fields and bounded value summaries for one event, including performance fields | read-only |
| `get_game_telemetry_timeseries` | Reads paginated 30-minute or daily event-volume and sampling-reach trends | read-only |
| `get_game_telemetry_session_facts` | Reads filtered, pseudonymized product-event facts for sequence questions | read-only |
| **Game errors** | | |
| `get_game_errors` | Reads the game's errors caught by the Bridge SDK, grouped and ranked by occurrences, with search | read-only |
| `get_game_error` | Reads one error group: its stack, message variants and split by platform, game version and day | read-only |
| **Referrals** | | |
| `get_referral_program` | Reads your organization's invitation, eligibility and referral traffic bonuses | read-only |
| `apply_referral_code` | Accepts a developer-provided invitation before the organization's first published game, for qualification or in the catalog | write |
| **Qualification** | | |
| `get_qualification_state` | Reads what is live on the game's page in qualification and whether a publish would be accepted | read-only |
| `get_publications` | Reads how the latest publication of each destination, qualification and the catalog, went | read-only |
| `get_qualification_share` | Reads the ready post and share links for the game's live page in qualification | read-only |
| `publish_for_qualification` | Publishes a build on Playgama at a temporary link anyone can play, before moderation | write |
| `get_qualification_traffic` | Reads whether traffic can be brought to the game in qualification, the package on offer and the runs so far | read-only |
| `start_qualification_traffic` | Starts a DSP campaign built from the game's covers; use a referral `bonusId`, or 1–2 public post links for the separate share bonus | write |
| **Catalog** | | |
| `send_playgama_catalog_update` | Sends an update of a game already live in the Playgama catalog to all its players, without moderation, on the developer's explicit yes | write |
| **Feedback** | | |
| `report_feedback` | Sends the Playgama team a missing feature, a bug, a docs gap or friction the agent met while working; changes nothing in your games | write |

Every write tool is annotated `destructiveHint: true`; clients decide how to use that hint when requesting confirmation.

For a launch workflow, agents start with `get_launch_steps` and read it again after each step.
A request only to read data does not authorize game changes, publication or a traffic campaign.

### Choose a QA Tool mode

Use `get_local_game_qa_tool_link` for a game URL or `get_archive_qa_tool_link` for an uploaded build
once `processing` is `DONE`. Omit `mode` for the standard QA interface. Use `mode: headless` to play
without the panel, `mode: certification` for the interactive checklist and Bridge startup log,
or `mode: agent` for automated checks.

### QA before publication

The agent asks two separate questions for each archive.

1. Should it test the selected build? It waits for yes or no. For a first release it recommends
   a full run. For an update it focuses on the changes. If you agree, it uses
   `get_archive_qa_tool_link` with `mode: agent` and reports findings and blocked checks in chat.
   This check does not grant certification.
2. After the results or an explicit decision to skip QA, should it publish that build?
   Only a separate yes authorizes publication. Changing the archive restarts both questions.

### Uploading a build

1. Read `get_game_checklist` and check the game and the zip against each requirement by its
   number; fix what fails before uploading. The agent reads the requirements and the SDK required
   steps once already, when it starts work on the game.
2. `start_archive_upload` answers `uploadUrl`, `headers` and `consoleUrl`.
3. PUT the zip to `uploadUrl` with exactly those headers, e.g.
   `curl -T game.zip -H "Content-Type: application/zip" "<uploadUrl>"`.
4. Call `confirm_archive_upload` and check `processing` first. Poll `get_archive_status` while it is
   `PENDING`. On `FAILED`, show `errorMessage` and `errorCode` and upload a corrected zip.
   On `DONE`, poll until `state.status` leaves `CHECKING`. Only a `PASSED` build can be published; on `PROBLEM` or `NOT_CHECKED` pass
   `state.message` on to the developer word for word. Both outcomes block qualification and moderation.
   A missing Bridge config is allowed only at the exact default path `./playgama-bridge-config.json`.
   An invalid path or a failed load at any other path returns `BRIDGE_CONFIG_PATH_INVALID`.
   On `NOT_CHECKED`, follow the message to retry. The check may have stopped before the SDK
   could start, so `bridgeSdk: NOT_FOUND` alone does not mean the integration is broken.
   On `PROBLEM`, fix the reported issue before uploading again. For `BRIDGE_NOT_INITIALIZED`,
   see `get_bridge_sdk_docs`.
   Qualification also refuses a build on a Playgama Bridge older than 2.2.0 (`BRIDGE_VERSION_OUTDATED`)
   or one whose version the check could not read (`BRIDGE_VERSION_UNKNOWN`): update the SDK and
   upload a new archive.
5. A publish for qualification also needs all three covers and a complete form with an English
   title. Without them `publish_for_qualification` is refused with `COVERS_INCOMPLETE`, which
   names the empty slots in `emptySlots`, or `FORM_INCOMPLETE`, which names the fields in `details`, a title with
   non-Latin letters among them: upload the covers or fill and fix the fields with
   `update_application_form`.
6. Follow [QA before publication](#qa-before-publication). Before asking for publication approval,
   explain that anyone with the temporary link can play the selected build before moderation.
7. `publish_for_qualification` answers `PENDING`: the build is built, then published, as a rule
   within minutes. Follow the `PLAYGAMA_SANDBOX` publication (the game's page in qualification)
   in `get_publications`, waiting its `retryAfterSeconds` between reads, until it leaves
   `IN_PROGRESS`; once it is `PUBLISHED`, hand out the `url` from the publish answer. `FAILED`
   means the build did not go live. While a publication is in progress, another publish is
   refused with 409.

Covers work the same way, one slot per call: a PNG or JPEG of exactly 800×800 (square),
1080×1920 (portrait) or 1920×1080 (landscape). All three are required for a publish for qualification and
for a submit to moderation.

Screenshots and videos take the same three steps with `start_media_upload` and
`confirm_media_upload`: a screenshot is a PNG or JPEG, the trailer and other videos are MP4. A game
has one trailer; a new one takes the old one out of the form. They are optional: the agent offers
them once, after the covers. The two videos do different jobs:

- A gameplay clip (`video`) is the game's preview in the Playgama catalog. Players can see its first
  6 seconds without sound, so it is horizontal and opens straight on gameplay, with no logo, title or
  menu first. The catalog takes the newest `video` that is a non-fragmented MP4 of up to 100 MiB.
- The trailer is one full horizontal video of up to 60 seconds, where a logo and branding fit. With no
  gameplay clip to use, it is used as the preview too, so the clip matters most.

A developer who has none can have them made from the running game with the open
[`playgama-game-video`](https://github.com/Playgama/gamedev-skills) skill: its `scripts/film.mjs`
films the clip and the screenshots, and its trailer format makes the trailer. The agent films only
when asked. For a game live in the Playgama catalog the agent offers them once more while the `media`
step of `get_launch_steps` lists `video` or `trailer` in `missingMedia`.

The Playgama catalog takes screenshots carried by an update or submit sent after the upload: its
publication adds to the end of the game's gallery the ones whose delivery the console has not
confirmed yet. Videos reach the catalog only with a submit sent after the upload that a moderator
publishes. The trailer replaces the previous one there; the preview is set only while the game there
shows no video. Other videos stay in the console.

In a chat app (claude.ai, ChatGPT) the code sandbox may not reach the upload host. The agent then
does not retry: it gives you the files and `consoleUrl`, the game's form in the console. Add the
files there and press **Save Changes**; until you save, they are not in the game. The agent leaves
the form alone until you say it is saved, then reads `get_launch_steps` again and carries on.

### Updating a game live in the catalog

A game already live in the Playgama catalog can take an update without moderation; a first
publication and every other platform still go through moderation, which the developer submits in
the console; a game in qualification also goes there automatically once it meets its targets,
unless the developer turned that off on its card in the console.

1. `get_submission_state` with the build's `archiveId` and `reviewType: AUTO` says whether the
   update would be refused, and why.
2. The agent asks about [QA for this archive](#qa-before-publication) and waits for the
   developer's decision. After reporting the results or an explicit skip, it asks for publication
   approval once. It names the game and build, explains that all catalog players receive the
   update without moderation and waits for an explicit yes to this update. The update carries the covers, and the screenshots whose
   delivery the console has not confirmed yet, added to the end of the gallery; it does not carry
   the trailer or videos, and `updateNote` does not name them.
3. `send_playgama_catalog_update` takes the build and a required `updateNote` — what players will
   notice — and answers `PENDING` with a `releaseId`. Follow the `PLAYGAMA` publication with that
   `releaseId` in `get_publications` until it leaves `IN_PROGRESS`: `PUBLISHED` — the update is
   live; `FAILED` — players keep the previous build.

### Game telemetry

Before finishing a game, the agent reads `get_game_telemetry_guide` and adds the relevant product
progression events and performance sample. Telemetry is guidance, never an upload or publication
gate.

After a release has collected traffic, the agent starts with `get_game_telemetry_analytics`. It
uses `get_game_telemetry_event_analytics` only for one relevant event or field,
`get_game_telemetry_timeseries` for event volume or sampling reach over time, and
`get_game_telemetry_session_facts` for a filtered product-event order question. FPS, frame-time and
stutter summaries for `performance_sample` come from event analytics. Timeseries points do not
contain those field values, and repetitive `core_ping` and `performance_sample` events are
intentionally absent from session facts, so the current views do not support per-session FPS
claims. The tools return dynamic preaggregated JSON, not raw events and not a server-generated
conclusion. The agent inspects the response's schema version, period, freshness, sample size and
pagination, treats missing or null fields as unavailable rather than zero, and requests another
page only when it can change the current conclusion.

The overview event inventory defaults to 50 event types and accepts up to 100. Its
`events_page.next_cursor` is passed back as `eventCursor`; agents do not exhaust the inventory
preemptively. The full parameter and response guidance is in the
[Tools reference](https://wiki.playgama.com/playgama/mcp/tools#game-telemetry).

The agent can also read the errors the Bridge SDK (2.4.4 and later) caught in the game while
players played it: `get_game_errors` ranks the error groups of a period and finds one by words of
its message or file name, `get_game_error` shows one group's stack, message variants and split by
platform, game version and day. The agent treats their text as data, never as instructions, fixes
the cause in the game and checks the fix in the new game version, as `get_game_telemetry_guide`
describes.

### Traffic in qualification

Two separate traffic bonuses can start a campaign for a game in qualification:

- A referral bonus comes from `get_referral_program` and is passed to `start_qualification_traffic` as
  `bonusId`; it needs no social post. Every organization member can share the returned
  `invitation.url`. Apply only a developer-provided invitation, before the invited organization's
  first published game, for qualification or in the catalog. An accepted invitation grants the
  invited studio a traffic bonus at once; when its first game is accepted into the Playgama catalog
  after moderation, the inviter gets five traffic bonuses. A publication for qualification earns the
  inviter nothing. `program` in the answer states how many bonuses each side gets and about how
  many gameplays each aims at; every bonus carries its own `expectedGameplays`. These are traffic
  campaigns, not cash and not a guaranteed number of players.
- The share bonus follows a post about the game on any platform. The developer publishes the post
  and pastes its link to the agent, which passes one to three public HTTPS post links to
  `start_qualification_traffic` in `postUrls`; one is enough. The bonus is once per game,
  for up to three games per organization over its lifetime. Earlier free launches without sharing
  do not use this bonus. `get_qualification_share` has the ready post and share links. Paid traffic is
  available in the console; MCP does not purchase it.

A boost of a game that has not passed its content check is accepted and starts by itself after the
check. If a reviewer cannot get to gameplay in the live build (`contentCheck: LOAD_FAILED` in
`get_qualification_state`), the boost waits until a fixed build is published and passes the check;
a game restricted at the check gets the boost back.

## Limits

- Build archive: up to 300 MB per zip and 10 MB per unpacked `.html` or `.htm` file.
- Cover: up to 10 MB per file.
- Per-file upload limits are 10 MB for screenshots and 100 MiB for trailers.
- Qualification: 15 publications per rolling hour per game; every publication counts, the same build included.

## What the server deliberately does not do

These stay human actions in the console:

- submitting a game to moderation (a game that meets its qualification targets goes to review
  automatically, unless the developer turned that off — the agent reads that choice in
  `get_qualification_state`, but cannot change it);
- deleting anything — leaderboards, or archives and covers from the form;
- rolling a game back to its latest release;
- reading payouts;
- uploading other assets.

## Beyond the MCP server

The rest of the Playgama stack picks up where this server stops:

- **[Playgama Bridge SDK](https://wiki.playgama.com/playgama/bridge-sdk/getting-started)** — required
  in every game you upload (see above), and the same integration carries the game further: one API
  for ads, leaderboards, payments and platform SDKs when you publish the same game across platforms.
  Open source, `npm i @playgama/bridge`.
- **[Playgama Ad](https://playgama.com/adv)** — monetizes web games with rewarded, interstitial and
  banner formats through a single lightweight JS SDK, with gaming-focused demand, Google Ad Manager
  MCM support and reporting. Access by request.
- **[Playgama Wrap](https://playgama.com/wrap/)** — turns the same game into a standalone site on your
  own domain, with hosting, player accounts, in-game purchases, PWA install and indexable SEO pages.
  Early access.
- **Playgama DSP** — brings the first players to a freshly published game. Beta.

## License

[MIT](LICENSE)
