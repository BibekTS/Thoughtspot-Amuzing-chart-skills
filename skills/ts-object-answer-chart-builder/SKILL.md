---
name: ts-object-answer-chart-builder
description: Build a ThoughtSpot custom chart (BYOC) as three paste-ready files, chart.html, chart.css and chart.js, by iterating in a real browser until the render is right: an intake with pick-from-a-list questions (model, data mode, search, library, destination), a preview the user watches (or headless screenshots), a vision critique of every attempt, and checks for missing, wrapped and empty data, tile resizes and pointer interaction. Can save the finished chart as a ThoughtSpot answer and screenshot it in a logged-in browser. Use when the user wants a ThoughtSpot custom chart, a BYOC tile, a MayaCharts chart, or an existing chart tile rebuilt, debugged, or converted between sample and live data. The user picks the library or lets Claude pick (MayaCharts, D3, ECharts, Plotly, Chart.js, gridjs, HTML tables, raw SVG). Ships a library of proven live-data charts under library/, and hands finished tiles to ts-object-liveboard-chart-builder. Not for native ThoughtSpot chart configuration or non-ThoughtSpot charting work.
---

# ThoughtSpot custom chart builder

You are the engine. You write the three files, run the helpers over Bash, read the
screenshots with vision, critique, fix, repeat. No orchestrator. The only ThoughtSpot calls are the MCP
blocks the helpers print (the intake, a real-data fixture, saving an answer), each pasted with the user's MCP.

The preview runs **the same three files the user will paste**, through a `viz` stub,
inside an `AsyncFunction` — the shape the real host uses. So there is no porting step
at the end: what you iterated is what ships. Everything below protects that property.

Two things the harness withholds on purpose, because supplying them is how a chart
passes here and ships as a blank tile:

- **`viz` arrives as an argument, never as `globalThis.viz`.** Read the bare
  identifier.
- **The preview page does not set `html, body { height: 100% }`.** `chart.css` has to
  complete its own height chain, exactly as on a tile.

`snap.mjs` reports both — a `height-chain:` line in the diagnostic block, and a
status warning when render-complete never fires. Read them; neither shows up in the
screenshot.

## Route first

| Trigger | Do |
|---|---|
| User attaches or points at a chart image | **Rebuild** — match the image |
| User describes a chart in prose | **Build** — match the description |
| User has an existing tile that misbehaves | **Debug** — start from their files, skip to the loop |
| User wants sample→live or live→sample | **Convert** — read `references/byoc-data-modes.md`, change the mode, verify both |
| User wants a chart that a library chart already covers | **Adapt** - open `references/library.md`, copy the nearest `library/<slug>/`, change the search and copy, then run the loop |
| User wants finished tiles on a Liveboard, or a whole Liveboard | **Hand over** - `## Step 10`; the Liveboard work is the `ts-object-liveboard-chart-builder` skill |
| Ambiguous | The Step 0 intake settles it |

Every route starts with Step 0. A **Debug** run asks only the destination and check questions.

## Step 0 — doctor and intake

### 0a. Doctor (every run, one Bash call)

`<SKILL>` is the folder this SKILL.md lives in. Typical values: Claude Code,
`~/.claude/skills/<name>` or `<project>/.claude/skills/<name>`; the Claude app,
`/mnt/skills/user/<name>`.

```bash
node "<SKILL>/helpers/env.mjs" "<SLUG>"
```

It prints one `key: value` per line. Take these from it and substitute the literal
paths into **every** later command — shell state does not persist between Bash calls,
so `$VARS` set in one call are gone in the next:

| Placeholder | Doctor line | Meaning |
|---|---|---|
| `<RUNS>` | `runs-root:` | working files for every run |
| `<OUT>` | `output-root:` | where deliverables go (the user downloads this in the Claude app) |
| `<MODE>` | `mode:` | `headed` (a window the user watches) or `headless (…)` |
| `<SLUG>` | — | the run's kebab-case name, chosen in Step 3 |

If `deps: missing`, the `fix:` line is the command that fixes it:

- **Claude Code** — ask once ("First-time setup, ~2 min: install Playwright +
  Chromium. OK?"), run the `fix:` line, re-run the doctor.
- **Claude app** (`platform: claude-app`) — run the `fix:` line directly (~30 s; it
  installs `playwright-core` into a writable folder and uses the sandbox's own
  Chromium), re-run the doctor. **Never run `playwright install` there** — the browser
  download is blocked and burns minutes before failing. If the doctor still reports
  no browser, stop and show the user the doctor block.

`browser-launch:` actually starts Chromium, which is the only reliable check:
Chromium is pinned to the Playwright version, so a cached build can look present and
still fail to launch. Note `cdn:` and `mayacharts:` for Library choice below: `mayacharts:` is the release the skill
pins (`MAYA` in `helpers/env.mjs`, reviewed before it changes), checked against the CDN, which every MayaCharts chart uses.

Also check whether the ThoughtSpot MCP tool `execute-thoughtspot-code` is connected. If it is, one
read-only call returns the signed-in user, the org, the cluster name and the models. The token is bound
to one org, so that is the org you work in. Search models by name: an org can hold hundreds of logical
tables and an unfiltered listing is cut off before the one the user means. The name only finds it: two
models can share one, so show the guid beside each name, and from the pick onwards every call and helper
(`--model`, the spec's `model.guid`) takes the guid.

```bash
node "<SKILL>/helpers/mcp-block.mjs" intake --words "<words from the request>"
```

Paste what it prints, unchanged, as the `code` of `execute-thoughtspot-code`. For the model's columns
(round 2), `mcp-block.mjs model-columns --model <guid>` prints the block that returns them (name,
`ATTRIBUTE` or `MEASURE`, data type). Every call the skills make in the MCP sandbox is in a versioned
file (`helpers/mcp/*.js`, `helpers/answer-patch.js`), tested against a mock `ts`; do not write REST calls
by hand.

Show the user one short block before asking anything: browser mode, CDN reach, MCP connected or not
(and which org), and what each missing piece rules out (no MCP: no real data and no saved answer; no
browser window: no check in ThoughtSpot).

### 0b. Intake: ask with choices

Use the `AskUserQuestion` tool so the user picks instead of typing. It takes up to 4 questions per
call and 2 to 4 options each, and adds "Other" for free text by itself. Build the options from what 0a
found, never from placeholders; put the likely pick first and add "(Recommended)" to it. Skip any
question the user's message already answered.

Ask one question at a time for **dependent** decisions. Batch **independent** questions
into a single multi-question prompt to cut round-trips — e.g. model + data mode, or
library + destination; the search waits for the model, since its options come from the columns.

Round 1:

| Header | Question | Options |
|---|---|---|
| Model | Which model should the chart read? | Up to 3 models from 0a, the most likely first, plus "No model: sample data only". Skip when the MCP is not connected |
| Data | How should the chart get its data? | "Live with sample fallback (Recommended)", "Live only", "Sample only" (modes C, B, A in Step 2) |
| Result | Where should the finished chart go? | "Files only", "Save as an answer in ThoughtSpot", "Add to a Liveboard". Offer the last two only when the MCP is connected |
| Check | Testing in ThoughtSpot opens a browser window where you sign in once (SSO). Include it? | "Yes, sign in for this run, sign out at the end (Recommended)", "Yes, and keep me signed in on this cluster for later runs", "No, verify in the local preview only". Ask only when the result is an answer or a Liveboard and 0a found a browser that can open a window |

Round 2, after a quick column list of the chosen model:

| Header | Question | Options |
|---|---|---|
| Search | Which search should the chart run? | 2 or 3 searches you draft from the columns and the request, for example `[sales] [region] [date].monthly`. "Other" takes the user's own |
| Library | Which chart library should draw it? | "Let Claude pick", then the three libraries that fit this shape best from Library choice below, each with a one-line reason as its description. "Other" takes any library the skill covers: MayaCharts, ECharts, D3, Plotly, Chart.js, gridjs, a hand-built HTML table, raw SVG |

The library is the user's call, so ask **Library** every run unless their message names one, and mark
none of its options "(Recommended)". With "Let Claude pick", choose by Library choice below and say
which library and why in one line before writing code. When the user picks one, build in it: if it
fits the shape poorly or cannot be previewed (`cdn: blocked`), say so once with the better fit, then
use theirs unless they switch.

**Updating needs a working `ts` profile.** When the chart will replace an answer that already exists (the
user names one, or asks to rebuild or update a saved chart), prove the backup (Step 9) will work before
building: run `ts profiles list --json`, pick the profile for this cluster, and take a read-only probe
export with it, checked the way the commit will check the backup:
```bash
mkdir -p ~/.cache/ts-charts/backups
ts tml export <guid> --format JSON --profile <name> > ~/.cache/ts-charts/backups/<guid>-probe.json
node <SKILL>/helpers/backup-check.mjs ~/.cache/ts-charts/backups/<guid>-probe.json <guid> answer
```
It prints `ok: true` only when the profile reaches this cluster and the Org that holds the answer, its
token works, and the user can export it. A profile that only exists (bound to another Org, or with an
expired token) would otherwise fail at the backup, after the chart is built. If there is no profile, or the
probe fails, say so now with its message: offer to set one up or sign in again with
`/ts-profile-thoughtspot`, or to save the chart as a new answer, which needs no backup. A new answer needs
only the MCP. The probe is not the backup: take that right before the commit.

If `AskUserQuestion` is not available, ask the same questions in one message as a numbered list with
lettered options, and wait for the answers. Write the answers into `<RUNS>/<SLUG>/intent.txt` in Step 3.

## Step 1 — load knowledge

Read before writing any chart code, in this order:

1. `references/byoc-data-modes.md` — sample vs. live vs. both. **Always.**
2. `references/hard-rules.md` — the silent failures, how each one shows up, and the recipes that avoid them. **Always.**
3. `references/taste-rules.md` — the design bans and copy rules every chart is critiqued against (no emojis, no em-dashes, one accent rule, specific copy). **Always.**
4. `references/library.md` — the proven live-data charts in `library/`, indexed by question. **Always.** Start from the nearest one and read its `chart.js` before writing; it settles the API questions faster than any reference and carries the workarounds already found.
5. `references/library-starters.md` — per-library starters and traps (CDN loading, drill-down, motion) learned in real tiles. **Always for MayaCharts** (its section is the starter); otherwise the first time a run uses a library.
6. `references/examples.md` — the older charts under `examples/`, indexed by shape. Only when no library chart is close; most of its entries are superseded by the library.

Read 1 to 4 on every run, 5 and 6 only when their condition holds. Nothing else needs reading
before the first attempt: `emit-checklist.md` belongs to Step 7 and `library-contract.md` to
Step 10. All six ship with the skill; paths are relative to the skill folder, wherever it is
installed.

## Step 2 — settle the data mode

Use the intake answer (Step 0). Default to **C**.

- **A — sample only.** Rows baked in. Demos, layout, print work.
- **B — live only.** `getDataFromSearchQuery()`. A tile bound to a real search.
- **C — live with sample fallback.** Tries live, falls back to baked-in rows, shows a
  "sample data" badge. One file that works on a live tile, an unbound tile, and a
  plain browser.

Skeletons are in `references/byoc-data-modes.md`. Follow them; do not improvise a
fourth shape.

With a model and search from the intake, the column names come from `searchdata` (Step 3). Without
the MCP, ask the user to paste the `Available Columns` block from their chart editor and map the field
constants onto those exact names.

## Step 3 — run dir and dataset

Pick `<SLUG>` (kebab-case: `revenue-by-region`, `credit-tier-snapshot`).

```bash
mkdir -p "<RUNS>/<SLUG>/chart"
```

Write `<RUNS>/<SLUG>/intent.txt` — one paragraph. From the image (vision) or the user's
prose. This is what you critique against later, so be concrete: chart type, encodings,
what "correct" looks like.

Write `<RUNS>/<SLUG>/sample-data.json` **once**, at run start. Never regenerate it
mid-loop — a moving schema means the loop cannot converge.

```json
{
  "schema": [
    { "name": "REGION",  "type": "dimension" },
    { "name": "REVENUE", "type": "measure", "defAggFn": "sum" }
  ],
  "rows": [ { "REGION": "EMEA", "REVENUE": 1240 } ]
}
```

Max 30 rows. If the user supplied a CSV, parse it and cap it. **If the ThoughtSpot MCP is connected and the tile has a real search, do not invent rows: run the exact search with `searchdata` and write its output as the fixture** (`{schema, rows}`, dates multiplied by 1000 because tiles receive epoch milliseconds, column names exactly as the search returns them: `Total sales`, `Month(date)`). The 30-row cap is lifted for real data, but keep searches aggregated so the fixture stays under about 1,000 rows. Otherwise invent
something plausible for the chart type. The preview serves this file both as the
baked-in sample rows and, reshaped into TS's array-row form, as the live query
result. Schema `type` passes through as declared — real clusters have been seen
reporting both `measure` and `MEASURE`, so charts should accept either.

## Step 4 — start the preview

Headed is preferred — the user watches each attempt land. Start it even when you are
not sure a window can open; it falls back on its own.

```bash
node "<SKILL>/helpers/start-preview.mjs" "<SLUG>"
```

Background it (`run_in_background: true`). It seeds `<RUNS>/<SLUG>/chart/` with three
placeholder files, serves the preview, and opens a window. Then wait (up to ~20 s)
for **either**:

- `<RUNS>/<SLUG>/.preview/cdp.json` — the window is up. It shows a tile-shaped box and
  reloads itself within a second of any edit to the three chart files.
- a `headless fallback` line in its output — there is no display (the Claude app) or
  the headed launch failed. It exits; carry on. `snap.mjs` captures with its own
  headless browser, so the loop is unchanged.

## Step 5 — the loop

For `attempt = 01..8`:

1. **Edit** `<RUNS>/<SLUG>/chart/chart.{html,css,js}`. First attempt: derive from the
   image or intent plus the `references/` files. Use UPPER_SNAKE_CASE field constants
   matching `sample-data.json`.
2. **Archive this attempt's files** so each `NN.png` sits next to the exact code
   that produced it:
   ```bash
   mkdir -p "<RUNS>/<SLUG>/attempts/<NN>" && cp "<RUNS>/<SLUG>/chart/"* "<RUNS>/<SLUG>/attempts/<NN>/"
   ```
3. **Capture:**
   ```bash
   node "<SKILL>/helpers/snap.mjs" "<SLUG>" "<NN>"
   ```
   Writes `attempts/NN.png` and prints a diagnostic block — `mode:`, status line,
   console errors, whether `emitRenderCompletedEvent` fired.
4. **Critique.** Read the PNG with the Read tool. **Read the diagnostic block too** —
   a chart that throws still screenshots, just empty, and the two failures need
   different fixes. `status: TIMEOUT` (snap exits 2) means render-complete never fired:
   the PNG is whatever was on screen at the deadline, not a finished render, so treat
   it as `OFF` and fix the boot before judging the picture. Write `attempts/NN.critique.md`:
   ```
   VERDICT: MATCH | CLOSE | OFF
   DEFECTS:
   - <one per line, worst first>
   ```
5. **Decide:**
   - `MATCH` → go to step 6.
   - Same defect list twice running → escalate: change the mark, the encoding, or the
     library. Repeating the same fix harder does not work.
   - Three `OFF` in a row → stop and ask the user; you are solving the wrong problem.
   - Otherwise → fix the top defect and loop.
6. **User interjection.** A new message mid-loop is the top defect for the next pass.

**When `mode:` is headless**, the user has no window. After each snap, give them the
`user-png:` path (the Claude app copies every attempt into `<OUT>/<SLUG>/attempts/`,
where they can open it) and a one-line verdict. Font and anti-aliasing differences
from ThoughtSpot are not defects. If `mode:` flips from `headed` to `headless` mid-run
in Claude Code, the window died: run Step 4 once more, then continue in whatever mode
results.

Past 8 attempts without MATCH: stop, write `lessons.md` with `STATUS: incomplete`,
tell the user what is unresolved. Do not quietly keep going.

## Step 6 — verify the modes the loop did not exercise

The loop runs one data mode. These are the failures that only appear in the others,
and skipping them is how a chart that "worked" breaks on someone else's tile.

```bash
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 91 --data absent    # mode C must fall back + badge; B must degrade readably
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 92 --data wrapped   # object-wrapped cells must survive
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 93 --data empty     # zero rows must not throw
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 94 --data noviz     # no host at all - mode C must still render
```

Read each PNG — `status: ok` is not the same as correct, and each of these fails
differently. Use distinct attempt numbers so the four frames survive as evidence. To run several in a loop,
use `bash -c '...'`: zsh (the macOS default) does not split `$args`, so the flags arrive as one argument,
are ignored, and the PNGs get names like `91 --data absent.png`.

Then two more, neither of which the loop exercises.

**Resize the container, not the window.** A Liveboard tile resizes while the window
does not, so only a `ResizeObserver` on the container sees it. `--tile` resizes the
tile box (never the window — `Browser.setWindowBounds` silently no-ops on some builds
and a mid-transition screenshot shows a clip that is not a bug) and compares the
chart's widest `<svg>`/`<canvas>` against it:

```bash
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 95 --tile 620x400    # a narrow Liveboard tile
node "<SKILL>/helpers/snap.mjs" "<SLUG>" 96 --tile 1400x500   # a wide one
```

Read `svg-fit:`. `overflow` means a missing `ResizeObserver` — Plotly's and Chart.js's
`responsive` options listen to `window.resize` only. `blank` means canvas shadowing
or a zero-size stage. Both are in `references/hard-rules.md`. `n/a` is expected for a
chart with no svg or canvas (an HTML table); read its PNG instead.

**Prove it responds.** Every chart must react to the pointer: at minimum a hover tooltip, and where the shape allows a click to isolate, a toggle, a sort or a scrub. Check it, do not assume it:

```bash
node "<SKILL>/helpers/probe.mjs" "<SLUG>" --tile 620x400 --sweep                 # >= 3 of 5 points must change the DOM
node "<SKILL>/helpers/probe.mjs" "<SLUG>" --tile 620x400 --hover 0.6,0.5 --out 97   # then Read attempts/97.hover.png
node "<SKILL>/helpers/probe.mjs" "<SLUG>" --tile 620x400 --click 0.9,0.1 --out 98   # a toggle or a mark
node "<SKILL>/helpers/probe.mjs" "<SLUG>" --tile 620x400 --click-sel "path[data-x]" --wait 1500 --after "document.getElementById('chart').shadowRoot.querySelector('.maya-crumbs').textContent" --out 99   # read what a drill changed
```

`--eval "js"` inspects the DOM after the interaction. A chart whose sweep reports `NOT INTERACTIVE` is not done. `sweep: UNSTABLE` means an animation was still running when the sweep started, so nothing was proved: let the entrance finish (`AZ.settle()`) or shorten it, then probe again. Click-only charts (toggles, expanders) report 0 on the sweep by design: verify those with `--click`.

**Empty the HTML tab and re-snap.** `chart.js` must build its own mount points. A
chart that only renders when `chart.html` is present fails on a host that evaluates
the JS first — which surfaces as the host's own "Chart did not render" over an empty
tile, with nothing useful in the console. Judge this one by the status line and
`console-errors`, not the PNG: the created `#chart` lands on `<body>` outside the preview's tile
box, so it lays out at window size and the screenshot shows only its top-left corner. On a real
tile the body is the tile. Restore `chart.html` afterwards.

## Step 7 — emit

Work `references/emit-checklist.md` top to bottom. Then copy the deliverables into
`<OUT>/<SLUG>/` — files, not chat scroll. In Claude Code that is `~/.cache/ts-charts/output/<slug>/`,
outside any repo, because a run holds live rows (`TS_CHART_OUTPUT_ROOT` moves it); in the Claude app it
is the outputs folder the user downloads from.

```bash
mkdir -p "<OUT>/<SLUG>" && cp "<RUNS>/<SLUG>/chart/"* "<OUT>/<SLUG>/"
cp "<RUNS>/<SLUG>/attempts/<NN>.png" "<OUT>/<SLUG>/preview.png"   # the MATCH attempt
```

The chart files are copied unchanged — that is the point of the preview running the
real shape. `preview.png` is the screenshot of the attempt that passed, so the folder
shows what the chart looks like without running anything. Write
`<OUT>/<SLUG>/README.md` per the checklist: the search to build, the data mode, what
could not be reproduced, and which file goes in which tab.

Do **not** paste the three files into the chat. Tell the user the folder path, list
its contents, and summarize the run README in a couple of sentences. Show code inline
only if the user asks for it.

## Step 8 — close

```bash
node "<SKILL>/helpers/close-preview.mjs" "<SLUG>"
```

Always, on success or when the user says stop. In headless mode there is no window
and it says so — harmless.

## Step 9 - save it as an answer and check it in ThoughtSpot (optional)

Only when the intake chose "Save as an answer in ThoughtSpot". It needs the MCP and a live chart (mode B
or C) built on the intake search. The answer is the one object this creates; make no scratch answers.

1. **Pack.** `answer-pack.mjs` turns the three files into one block of MCP code. The files go unchanged,
   so the answer runs exactly what the preview ran.
   ```bash
   node "<SKILL>/helpers/answer-pack.mjs" "<OUT>/<SLUG>" --model <model guid> --search "<search>" --name "<title>" --commit > "<RUNS>/<SLUG>/answer-commit.js"
   ```
   To update an answer made earlier, add `--answer <guid> --backup <file>`: it updates in place instead of
   making a copy. An update merges into the answer's exported TML. It sets the search, the chart type and
   code, and the column lists; it keeps formulas, parameters, the settings (formats) of columns still in the
   search, the table view's settings and its column order (new columns go last), the custom chart's own state
   (`client_state`, `client_state_v2`), the tables when they include the model, and every other top-level key.
   The summary lists both: `kept`, and `replaced` (for example a native chart and its axes, a table display
   mode, columns the new search drops). Tell the user what is under `replaced`.
   **The backup is required** for an update commit, and checked: export the answer first with
   `mkdir -p ~/.cache/ts-charts/backups && ts tml export <guid> --format JSON --profile <name> > ~/.cache/ts-charts/backups/<guid>-<date>.json`.
   It must be the JSON REST export, not saved with `--parse` (ts-cli deletes every emoji from a parsed edoc,
   so it never matches, and `answer-pack.mjs` refuses that file); right before the commit the block exports the
   answer again and refuses (`recheck: changed`) if anything in it changed since the first export: `answer-pack.mjs` refuses a file that is
   missing, not complete JSON, not a full export of this answer (top-level guid, `answer` key, its search and
   tables), over a day old or dated ahead, or whose real path sits inside a git working tree. The block carries a
   fingerprint of the answer in the backup: a hash of the whole answer, keys sorted, leaving out only every
   `fqn` (an export holds them only when asked). The sandbox refuses the update unless it is the answer's
   fingerprint now, so a backup of another answer, or of this one before any change at all (a description, a
   column format, a chart setting), does not pass: when that refusal comes back, tell the user the answer
   changed since the backup and take a fresh one. Restore by importing that TML (`ts tml import`, or
   **Import TML** in ThoughtSpot). Say where the backup is before committing.
2. **Validate and commit in one paste.** `--commit` runs a `VALIDATE_ONLY` import first and commits only
   if it passes, so there is one block to send; `--validate` alone is for checking without writing. Read the
   file and paste it, unchanged, as the `code` of `execute-thoughtspot-code` with
   `confirm_write_operations: true` (a validate counts as a write too). A commit succeeds when it returns
   `validate.status_code: OK`, `import.status_code: OK`, `chartType: MUZE_STUDIO`, `roundTripOk: true` and a
   `guid`. The round trip also checks every formula, parameter, kept column setting, table setting, the table's
   column order and the chart's own state came back with the values it had (fields ThoughtSpot adds on re-export, and key order, are allowed); a `roundTripError` means the commit landed but could not be checked; a
   `roundTripFailed` naming one means restore from the backup. The block carries the whole core (about 30 KB); copy it exactly, the checksum catches any slip.
   `CHECKSUM MISMATCH` means the paste was altered: resend the block. Put the guid in
   `<OUT>/<SLUG>/README.md` so the next change updates the same answer.
3. **Open it.** The answer is at `https://<cluster host>/#/saved-answer/<guid>`. The MCP does not expose
   the host (its configuration points at a proxy). `sys.name` from Step 0a names the cluster, and the host
   is usually `<name>.thoughtspot.cloud`; after a first screenshot run, the profile's history
   (`~/.cache/ts-charts/cluster-profiles/<host>/Default/History`) has it too. Confirm with the user if unsure.
4. **Screenshot it**, unless the intake chose "verify in the local preview only". A headed Chromium
   opens with a sign-in profile of its own for this cluster (`~/.cache/ts-charts/cluster-profiles/<host>`,
   readable only by the user). The first time, the user signs in (SSO) in it, so remind them right before:
   ```bash
   node "<SKILL>/helpers/cluster-shot.mjs" --url "<answer url>" --name "<SLUG>" --out "<OUT>/<SLUG>/cluster" --wait 10
   ```
   Read the PNG and the `problems` line (failure text found inside the chart frame). Each tab line reads
   `rendered=N of M custom-chart tiles`: M comes from the Liveboard's own export, N counts the chart frames that drew
   an svg, canvas, table, image or text at any scroll stop. It exits 2 when a tab was not found, fewer tiles rendered
   than the tab holds, or a tile shows failure text, so a non-zero exit is a defect, not a hiccup. A tile still loading
   counts as not rendered: raise `--wait` (or `--scroll-wait` for tiles below the fold) and run it again before
   debugging the chart. `--debug-frames` prints every frame and how it was classified. A fix goes
   back through the loop (Step 5) and Step 6, then is sent again with `--answer <guid> --commit --backup <file>`, from a fresh backup (the commit
before changed the answer, so the old one no longer matches).
5. **Sign out**, unless the intake chose to stay signed in: the saved session is a credential and does not
   outlive the run.
   ```bash
   node "<SKILL>/helpers/cluster-shot.mjs" --logout "<answer url>"      # or --logout all
   ```

Where no window can open (the Claude app), skip step 4 and report the chart as verified in preview only.

## Step 10 - put it on a Liveboard (optional)

Publishing tiles to a Liveboard, and building a whole storytelling Liveboard of them, is the sibling
skill **ts-object-liveboard-chart-builder** (patches the Liveboard through the ThoughtSpot MCP, narrative
tiles, filters, round-trip proof, in-cluster screenshots). To hand a chart over:

1. Build it to `references/library-contract.md` (MayaCharts: lean, section 1a; other libraries: shared core; ASCII, no template strings either way).
2. `node "<SKILL>/helpers/sync-core.mjs" "<RUNS>/<SLUG>/chart"`, then
   `node "<SKILL>/helpers/library-emit.mjs" <SLUG> --title ... --search ... --tile WxH ...` (`--tile` in
   Liveboard grid units, `8x6`; `--model "<name>"` and `--mode A|B|C` for the README, defaulting to the sample
   model and mode B) publishes it to the user's library, `~/.cache/ts-charts/library/<slug>/`, outside any repo because its preview shows
   live data (refuses non-ASCII or a drifted core). The Liveboard skill and `answer-pack.mjs` find it there
   by slug. `--into-skill` writes into this skill's shipped `library/` instead: only for maintainers adding a
   chart to the shipped library, with a preview that shows no customer data. `--png` is relative to the run folder (`attempts/03.520x400.png`), not the repo. `python3 "<SKILL>/helpers/make-index.py"`
   refreshes `references/library.md` after an `--into-skill` publish.

Without that skill or the MCP, hand the user the three files and the search to bind.

## Library choice

Build in the library from the intake. Everything below is how to pick one when the user chose "Let
Claude pick", and which fits each shape when you name the options.

Start from a library chart: the "Start here" table at the top of `references/examples.md`
maps shapes (animated drill, map zoom, flow, KPI variants, what-if, beeswarm ...) to a
proven chart under `library/`. Copy its technique. **A MayaCharts chart is lean**: no shared core, a spec and a few lines
(`references/library-contract.md` section 1a, `library/what-money-sankey` is the reference; `helpers/lean-lint.mjs` checks it, and
`snap.mjs --scheme X --host Y` renders it on a light or dark host with the OS set independently: tiles must work on both ThoughtSpot themes (transparent
background, no hard-coded text colour, scheme read from the host's text colour) and draw no title of their own). The core is for charts MayaCharts cannot draw (inline SVG, D3, Plotly, HTML tiles); do not paste it next
to a MayaCharts spec. The smallest tile is in the MayaCharts section of `references/library-starters.md`. The 48 MayaCharts library charts:
copy the nearest one. When the user chose another library, take the nearest chart's search, derived fields and
interactions, and draw them in that library. Otherwise,
pick by what the chart is. **When Claude picks, MayaCharts is the first fit for standard business shapes** (bar, line, area,
scatter, KPI, waterfall, heatmap, table, treemap, sunburst, sankey, funnel, box plot, gauge): one JSON spec gives the
marks, tooltip, keyboard focus, selection, drill, empty state and resize, and its ThoughtSpot adapter
(`maya.host.thoughtspot(viz, spec)`) reads the search, matches columns by RegExp, mounts the chart and signals
render-complete once it has settled, so a whole tile is 3 lines of `chart.js`: the URL, the adapter call holding the
spec, and the loader. Keep it that lean, and code only for a field the search does not return (a derived family, a
per-row ratio, a top-N roll-up). **Always pin the MayaCharts version the doctor's `mayacharts:` line names** (the release the skill pins
in `helpers/env.mjs`, not npm's latest): never an unpinned URL, which would change a saved tile under the user, and never a
version from memory. The script carries the integrity value the same line prints (`hard-rules.md`). Headlines with data tokens, reference lines, bands and diagonals, annotations, dashed series,
tooltip fields, log scales, ratio measures and drill with cross-filter are all spec options now (0.16.0 to 0.18.1). Reach past it
only for a bespoke layout or interaction a spec cannot say (a what-if slider, a force layout, a map projection, a
race). Pick by shape — `references/examples.md`
has a working file for each of these rows:

- **MayaCharts** (CDN, `maya.global.js`) — the shapes above, plus bars with a ghost of last period (`was`),
  target colouring (`colorBy`), reference lines (`rules`), annotations, playback (`frame`), and **animated
  drill-down** on treemap, sunburst, sankey, chord, and on bar, line, area, dumbbell, table, heatmap and marimekko
  with a `path` (breadcrumb, Back, Escape, cross-filter with `select`, a leaf event for drill-through). Starter and
  traps: the MayaCharts section of `references/library-starters.md`; the smallest complete tile is in
  `references/byoc-data-modes.md` (Mode B with MayaCharts).
- **Chart.js** (CDN) — radar, polar, doughnut, sankey, gauges, bespoke smoothing,
  conditional bar coloring, background bands.
- **D3** (CDN) — stream graphs, force layouts (beeswarm), parallel coordinates, chord; anything with a bespoke layout.
- **ECharts** (CDN) — dense flow diagrams MayaCharts' `sankey` cannot lay out; a plain sankey is MayaCharts.
- **Plotly** (CDN) — icicle, and hierarchies MayaCharts cannot draw. Sunburst and treemap with a zoom drill are
  MayaCharts now (`type: 'sunburst'` / `'treemap'`, `drill: true`); do not hand-roll either.
- **gridjs** (CDN) — sortable tables. Unwrap object cells first or its Preact renderer
  dies with an opaque error.
- **Hand-built HTML table** — pivots and crosstabs, print-oriented output.
- **Raw SVG / Canvas** — single-stat KPI tiles that are mostly typography.
- **Raw HTML/CSS** — quote cards, text slides, annotation blocks.

**When the doctor reports `cdn: blocked`** (usual in the Claude app), the CDN libraries
cannot load in the preview, so a MayaCharts / Chart.js / Plotly / gridjs chart cannot be verified
there. When Claude picks, prefer a hand-built table or raw SVG when they fit. When only
a CDN library fits, write it anyway and tell the user it is **not previewed** — never
report MATCH on a render that could not load its library.

CDN loading works in BYOC: a `<script src>` in `chart.html`, or `document.createElement('script')` + a bounded promise (the shared core's `AZ.loadScript` is that, with a timeout and a fallback host). **Verified in a real cluster: `<script src>` from cdn.jsdelivr.net and unpkg loads (d3, echarts, topojson-client; MayaCharts uses the same host), but `fetch()` to any external URL is blocked** ("Network requests are blocked for security"). Data files, GeoJSON and topologies must be inlined in `chart.js`; `library/_shared/us-states.js` is an inline US map for that reason.

If the request matches none of these and no close analogue exists, say so before
writing code and offer two or three concrete paths. A confident wrong chart costs more
than an honest question.

## What not to do

- Do not regenerate `sample-data.json` mid-loop.
- Do not skip step 6 because the chart looked right.
- Do not report MATCH off the screenshot alone when the diagnostic block shows console
  errors.
- Do not leave the preview daemon running.
- Do not run `playwright install` in the Claude app, and do not rely on a background
  process surviving there — `snap.mjs` needs neither.
- Do not claim a chart is verified against ThoughtSpot unless it has been screenshotted there (`helpers/cluster-shot.mjs`, Step 9). Otherwise it is verified against a faithful stub; the host's theme and network rules differ. Say "verified in preview".
- Do not ship a chart nothing reacts to, or one that invents rows when the search returns none.

---

## Changelog

| Version | Date | Summary |
|---|---|---|
| 4.12.0 | 2026-11-18 | From the fourth thoughtspot-agent-skills PR 711 review. `helpers/backup-check.mjs`: the intake's probe accepts a Liveboard with no visualizations (a commit to it needs no backup), and its header lists everything outside a Liveboard's fingerprint |
| 4.11.0 | 2026-11-17 | From the third thoughtspot-agent-skills PR 711 review. **A `--parse` backup is refused**: ts-cli deletes every emoji from a parsed edoc, so it never matched the live answer. **The intake proves the profile**: a read-only probe export checked by `node helpers/backup-check.mjs <file> <guid> answer` (new CLI entry), which fails for a profile bound to another Org or with an expired token, and names a refused export (FORBIDDEN) as such. The backup command creates `~/.cache/ts-charts/backups/` first. Step 9 resends a fix with `--backup` from a fresh export; Step 1 counts six references |
| 4.10.0 | 2026-11-08 | From the second thoughtspot-agent-skills PR 711 review. Step 9 describes the backup fingerprint as it is (the whole answer, keys sorted, without any `fqn`), so a refusal for an older backup can be explained. **The intake checks for a `ts` profile** when the chart will replace an existing answer, since the backup needs one. Open item #1 is narrowed to the column order (the chart's `client_state` is left to the mock) and says which code it ran on. `.preview-only` is cleared on the four charts seen on a cluster (`pulse-kpi-sales`, `kpi-ring`, `where-state-bubbles`, `where-hex-cartogram`). The doctor's Claude-app fix pins `playwright-core@1.62.1` |
| 4.9.0 | 2026-11-05 | From the thoughtspot-agent-skills PR 711 review, and its first live run (ps-internal 26.11.0.cl). **The answer backup's fingerprint is the whole answer, keys sorted, without any `fqn`**: the sandbox exports with fqns and `ts tml export` does not, so a CLI backup never matched before. `backup-check.mjs`, `answer-patch.js` and the liveboard's `patch.js` share one fingerprint (the whole visualization without `id`, `viz_guid` and `fqn`). **`cluster-shot.mjs` sees MayaCharts tiles**: it walks shadow roots for marks, nodes and failure texts, where it read every `<maya-chart>` tile as blank. `env.mjs` notes that `/home/claude` is the claude.ai sandbox home. Open items #1 to #3 verified live |
| 4.8.0 | 2026-11-02 | From the thoughtspot-agent-skills PR 671 review. **Answer updates keep more:** the table's column order (new columns last) and the custom chart's own `client_state`, and the round trip checks both (`client_state` / `client_state_v2` parsed), and the block exports the answer again right before the commit and refuses if it changed. **Backups are checked by content:** JSON only (`ts tml export <guid> --format JSON`), complete, and carrying a fingerprint per visualization (name, search, chart type, decoded chart code, note) that the sandbox compares with the live object, so an id list, an older export or another object's export is refused (`helpers/backup-check.mjs`). **Pinned scripts everywhere:** `helpers/pin-check.mjs` refuses a chart whose scripts (tags, protocol-relative URLs, inline scripts, loader URLs) lack an exact x.y.z version or an integrity value beside them, or that imports an ES module from a URL, in `answer-pack`, `liveboard-pack` and `lean-lint`; the contract and starters say so. **MayaCharts is pinned by the skill** (`MAYA` in `helpers/env.mjs`, 0.18.1 with both integrity values), not by npm's latest at build time; the doctor checks the CDN still serves those bytes and names a newer release without adopting it, and `lean-lint` fails a tile on another pin. **No REST in SKILL.md:** the intake, model columns and fixture calls are versioned blocks under `helpers/mcp/`, printed by `helpers/mcp-block.mjs` and tested against a mock `ts`. The preview server answers only `localhost` / `127.0.0.1` Host headers (DNS rebinding), a slug is letters, digits, - and _ (`library-emit`, `chartDirOf`), `examples/League Table` is `examples/League-table`, `us-states.js` carries the us-atlas ISC notice, `library.md` no longer claims every chart was screenshotted in a cluster, and `references/open-items.md` lists what is not verified live |
| 4.7.0 | 2026-10-15 | **MayaCharts tiles are lean and ship no core.** The 250-line shared core pasted next to an 8-line spec defeated the point of MayaCharts, so a MayaCharts chart is now `chart.html` (element and pinned script), `chart.css` (2 lines of theme) and `chart.js` (a spec through `maya.host.thoughtspot`, plus a wrapped `viz` that adds any derived column), under about 15 lines of JS (the library's 47 converted charts went from about 270 JS lines each to 4 to 20). Contract section 1a and the starter say how; derived columns are added to the adapter's input table, never by pasting the core. **Both ThoughtSpot themes, and no chart title.** A tile has no white background (`--maya-bg: transparent`, `--maya-tooltip-bg: light-dark(...)`), no hard-coded `--maya-fg`, and ink only as `light-dark(#1E1E24, #E6EDF3)` (a spec `colors` map accepts `light-dark()` too). **The scheme comes from the host, not the OS:** `prefers-color-scheme` only mirrors the OS, so `color-scheme: light dark` made a chart draw pale text on a light ThoughtSpot tile whenever the OS was dark (found on a real tile: invisible numbers). ThoughtSpot gives a tile's page a transparent background and a body text colour (`rgb(29, 35, 47)` on the light theme), so the first line of each `chart.js` sets `color-scheme` from that colour, and the CSS has no `color-scheme`. A chart-internal `title` is a duplicate of the Liveboard tile's own title and is removed from all 48 (a `subtitle` stays when it adds something); `lean-lint` fails a tile that has either problem. Checked in a browser with the OS and host themes set independently (all 48 tiles in both mismatched cases); whether ThoughtSpot's dark theme changes the frame's text colour is not verified on a cluster. New helpers: `helpers/lean-lint.mjs` (static contract check) and `snap.mjs --scheme dark|light` (emulated OS) with `--host dark|light` (the host theme: page colour and body text colour, as ThoughtSpot sets them; `scaffold/index.html` takes `?host=dark`). `liveboard-pack` / `patch.js` ship a chart that has no core marker as written (lean), recognise such tiles by their slug and owner markers, and send the core only in blocks that hold a core-based tile; `sync-core` leaves lean charts alone. The library bodies themselves are converted in a user library first (`~/.cache/ts-charts/library/`), not yet promoted into `library/` |
| 4.6.2 | 2026-10-14 | The library bodies are slimmer where 0.18.1 allows it, checked one chart at a time in the preview (46 of 48 render pixel-identical to before; `kpi-bullet` 14 to 7 lines and `kpi-sparkbars` differ only by an axis top of $25M for $30M and one duplicate tooltip row less, both MayaCharts' own scaling). Specs use plain column names; `AZ.col` regex lookups are gone from the bodies that still read rows. The average goes from 17.9 to 16.4 code lines (most charts changed by 0 to 7): every chart still derives rows MayaCharts cannot (Family from Item Type, periods, running and share measures, quarter labels). Three attempts were reverted for changing what the chart shows (`where-state-bubbles`, `where-store-dumbbell`, `when-family-stream`). Getting the bodies to a spec of 4 to 8 lines needs those fields in the search (formula columns) or in MayaCharts; the gaps the agents found are listed in the PR |
| 4.6.1 | 2026-10-14 | Specs name fields as plain column names (`x: 'Item Type', y: 'Total Sales'`), not RegExp: the starter, `byoc-data-modes.md`, the README and `examples/maya-was-bars` say so, and RegExp is the documented fallback. `AZ.maya(spec)` with no `data` hands the spec to MayaCharts' own adapter (`maya.host.thoughtspot`), so a library chart that needs no derived rows is one call; checked on live, empty, absent and wrapped data. The 48 library charts are unchanged and still read their rows themselves (about 18 code lines each); trimming them, and moving derived fields into the search, is not done |
| 4.6.0 | 2026-10-14 | MayaCharts 0.18.1, which closed every issue we filed (#76, #78 to #93). **The theme is CSS**: `--maya-*` custom properties on `maya-chart#chart` itself (not `:root` or `body`, which are ignored), so a chart's `chart.js` holds the spec only. The core's house theme moved from `MAYA_THEME` in JS to `core.css`; 27 charts moved their own tokens (`series1`, `accent`, `good`, `bad`, `radius`) to their `chart.css`; `spec.theme` keeps layout tokens and values computed from data. `AZ.maya` signals render-complete on the first draw (0.18.1 fixed "Something went wrong" on a cold first load in ThoughtSpot). All 48 MayaCharts library charts and `examples/maya-was-bars` were re-run in the preview on 0.18.1: rendered, no console errors; still not seen on a cluster. The traps list drops what 0.17.0 fixed, and the starter names the new options (`facet`, `params`, `frameControl`, `list`, table `page` / `filter` / `expand`, `toggle`, named themes). Library chart READMEs keep their 0.16.0 notes on what was dropped |
| 4.5.0 | 2026-10-13 | The library is a choice, not a default: the intake always asks **Library** (unless the request names one) with "Let Claude pick" plus the three best fits for the shape, none marked recommended, and "Other" for any covered library. Claude builds in the user's pick (saying once if it fits poorly or cannot be previewed); Library choice is now the guide for Claude's own pick, and a library chart in another library is redrawn from its search and derived fields |
| 4.4.0 | 2026-10-12 | The library is MayaCharts: 42 more charts moved to MayaCharts 0.16.0 (48 of 58; the rest are the 8 text tiles, `next-action-list` and `next-what-if`), preview only until they have been on a cluster tile. The shared core has `AZ.maya(spec, file)` (pinned build, house theme, render-complete on the first draw), so a library body is the rows, the derived fields and one call, with no loader lines and no restated theme. What each chart dropped is in its README; the gaps are filed upstream as BbekShr/mayacharts#78 to #88 (features, including theme tokens) and #89 to #93 (0.16.0 bugs). |
| 4.3.0 | 2026-10-12 | MayaCharts 0.16.0, which shipped every fix the skill asked for (BbekShr/mayacharts#59 to #72). A standalone tile is 3 lines through `maya.host.thoughtspot(viz, spec)` (reads the search, unwraps cells, matches columns by RegExp, mounts, render-complete once settled); `maya.core.global.js` for core types, `maya.global.js` for module types; the doctor prints both URLs. Library charts that derive a field read `AZ.liveData()` and signal on `maya-settled`. The six MayaCharts library charts are on 0.16.0 and get back what 0.15.0 dropped: last year dashed and the peak annotated, the average-price diagonal, price in the tooltip and labelled states on log scales, shares in the diverging tooltip, colour maps by family, a nested treemap (`depth: 2`), sankey drill into families, `minAngle` on the sunburst. `examples/maya-was-bars` is 7 lines (`was: { by }` replaces the pivot). The preview waits up to 6 s for a render-complete that comes after the entrance animation instead of warning at 1.2 s. 0.16.0 issues found and filed: #76 |
| 4.2.0 | 2026-10-12 | Drill-down is MayaCharts' too: `what-sunburst` (was Plotly), `what-treemap-drill` (was D3) and `what-money-sankey` (was ECharts) are MayaCharts specs with `drill: true`, 19 to 23 body lines each, preview only. Library choice sends sunburst, treemap and sankey to MayaCharts; `library-starters.md` has a drill section (which types drill, `el.view.drill`, `maya-view`, no `select` with `drill`, ratio measures, positional colours on hierarchy and flow types and the array workaround). Gaps filed upstream: BbekShr/mayacharts#69 (ratio aggregate), #70 (drill with select, leaf event, table and heatmap drill), #71 (colours by name and through drill, nested treemap, sankey drill depth) |
| 4.1.0 | 2026-10-12 | The ThoughtSpot data read is one fixed line in every MayaCharts tile, a plain loop over the column names that unwraps object cells: about 3x faster than building each row with `Object.fromEntries` (100k wrapped rows: 10 ms against 27 ms; 1M: 106 ms against 256 ms), and a standalone tile is now 7 lines. Library charts read with the core's `AZ.liveData()` instead of re-implementing it (bodies 17 to 21 lines). Both render-complete listeners are one line |
| 4.0.0 | 2026-10-12 | Muze is removed. The preview no longer loads a Muze build (no `TS_MUZE_DIR`, no `/vendor/muze`, no `viz.muze` shim; `viz` is the plain search-result stub), the doctor has no `muze:` line, `references/muze-api-reference.md` and the Muze examples (`examples/Examples/`, `funnel-chart`, `model-connections-bump`) are deleted, and the Muze rules are gone from `hard-rules.md`, `byoc-data-modes.md`, `library-starters.md`, `library-contract.md` and `emit-checklist.md`. The three Muze library charts (`pulse-monthly-line`, `state-sales-units`, `what-premium-diverging`) are rebuilt on MayaCharts (preview only, synthetic data). MayaCharts tiles are lean: plumbing plus one spec, about ten lines of `chart.js` for a whole tile, verified on every data mode, an empty HTML tab and a CDN that fails to load. `MUZE_STUDIO` stays in the answer and Liveboard TML: it is ThoughtSpot's type name for every custom chart, not the library |
| 3.3.0 | 2026-10-12 | MayaCharts (MIT, `maya.global.js` from jsDelivr) is the default library for standard business shapes, ahead of Muze unless a Muze build is installed. The doctor prints a `mayacharts:` line with the latest release and the pinned URLs; every chart pins that release. `references/library-starters.md` has a MayaCharts starter and its traps; `examples/maya-was-bars/` is the first chart (preview-verified on synthetic data, not yet on a cluster). `probe.mjs` (sweep, marks, `--click-sel`, `--hover-sel`) and `capture.mjs` (`svg-fit`) now look inside open shadow roots, where web-component libraries draw: before this a working MayaCharts chart read `NOT INTERACTIVE` and `svg-fit: n/a` |
| 3.2.0 | 2026-10-02 | The vendored Muze bundle is removed: there is no license to redistribute it. The preview uses a Muze build only when the user installs one they are licensed to use (`TS_MUZE_DIR`, or `<home>/muze`); the doctor prints a `muze:` line, the diagnostic block says `muze: unavailable` when a chart runs without one, and Library choice no longer defaults to Muze unless it is installed. Muze charts without a build are written, marked not previewed, and verified in ThoughtSpot (Step 9). Non-Muze charts are unaffected |
| 3.1.0 | 2026-10-02 | Less to read, and checks that fail honestly. `references/system-prompt.md` (the old chat-pipeline prompt, 82 KB, a third of it repeating `hard-rules.md`) is gone: its unique recipes moved into `hard-rules.md`, `muze-api-reference.md`, `byoc-data-modes.md` and `library-starters.md`. Step 1 reads four files on every run and the rest on condition, library before examples. `snap` and `probe` print `status: TIMEOUT` and exit 2 when render-complete never fires instead of a quiet `[pending]`; the probe sweep ignores entrance animation (`sweep: UNSTABLE`) and only counts hover, selection and tooltip changes; `cluster-shot` counts the chart frames that rendered against the custom-chart tiles the Liveboard export puts on each tab and exits 2 when any are missing, on a missing tab, or on failure text (found on a live pilot, where a first shot of a still-loading page had scored zero problems; checked live both ways), takes `--no-scroll` as a flag and a bare host as `--url`. `library-emit` takes `--model` and `--mode`; `sync-core` resolves folders through `env.mjs`; `answer-pack` handles a file ending in a backslash and refuses `--backup` without `--answer`. `helpers/fixtures/smoke/` stays: the thoughtspot-agent-skills smoke test renders it. Both descriptions fit the 1024-character limit |
| 3.0.0 | 2026-10-01 | Renamed from `ts-custom-charts-builder` to `ts-object-answer-chart-builder` (its name in thoughtspot-agent-skills; the sibling is `ts-object-liveboard-chart-builder`, override `TS_ANSWER_CHART_SKILL`). Synced with thoughtspot-agent-skills PR 553 after three review rounds and a live run on ps-internal: run folders, deliverables and published charts (`library-emit`, the user's library) live under `~/.cache/ts-charts`, never in a repo; an answer update merges into the export (formulas, parameters, column formats, table settings, tables kept; `kept` and `replaced` reported), needs a checked `--backup` that is a full, current export (`helpers/backup-check.mjs`), and its round trip proves formulas, parameters and settings survived (fields ThoughtSpot adds on re-export, and rewritten formula ids, are allowed); `answer-pack` refuses flags without values and all-zero guids; `cluster-shot` keeps one sign-in profile per cluster (0700), `--logout` stays inside `cluster-profiles`; `serve.mjs` answers a malformed URL with 400 |
| 2.2.0 | 2026-09-29 | First end-to-end run of the answer route (a Muze scatter on (Sample) Retail - Apparel): saved, round-trip proven, screenshotted in ps-internal. `--commit` now validates and commits in one paste. Step 0a carries the MCP lookup (search models by name, cluster name from `/api/rest/2.0/system`); Step 9 says where the cluster host comes from; Step 6 warns that zsh does not split loop arguments and that the empty-HTML PNG is cropped. `hard-rules.md`: Muze point marks sit in a half-opacity group. `cluster-shot` waits a few seconds before asking for a sign-in |
| 2.1.0 | 2026-09-29 | Step 0 adds an intake after the doctor: it checks the ThoughtSpot MCP and shows what is missing, then asks the model, data mode, destination, sign-in check, search and library as `AskUserQuestion` pickers built from the org. New Step 9 saves the chart as an answer (`helpers/answer-pack.mjs` and `answer-patch.js`: checksum, validate, commit, round-trip) and screenshots it in a logged-in browser. `cluster-shot.mjs` moved here from the Liveboard skill (which keeps a pass-through) and takes `--name` for a one-page shot. The answer TML passed a `VALIDATE_ONLY` import on (Sample) Retail - Apparel; a commit has not been run yet |
| 2.0.0 | 2026-09-29 | Renamed from `thoughtspot-amuzing-chart` to `ts-custom-charts-builder` (the name it ships under in thoughtspot-agent-skills); the slash command is now `/ts-custom-charts-builder`. `TS_AMUZING_CHART_SKILL` is now `TS_CUSTOM_CHARTS_SKILL`. No behaviour change. |
| 1.2.0 | 2026-09-30 | Library of live-data charts (`library/`) with a shared core (theme, data access, tooltip, bounded CDN loader, boot); real-data fixtures from the ThoughtSpot MCP; interactivity required and checked with `probe.mjs`; publish route (`sync-core`, `library-emit`, `board-pack`, `assemble.js`, `cluster-shot`); cluster facts recorded (script tags load, `fetch()` is blocked); design rules in `references/taste-rules.md` |
| 1.4.1 | 2026-09-30 | Drill-down traps from the treemap, in `references/library-starters.md`: a click resolves to the next level down (a view drawing two levels puts the pointer over the inner one); never raise a hovered SVG element to show its outline (a parent covers its children), use a `pointer-events: none` overlay; never gate clicks on an animation finishing (browsers pause frames in hidden tiles). Test a drill by hovering every parent first, then clicking the centre of the largest rectangle at each level |
| 1.4.0 | 2026-09-30 | Liveboard building moved to the new sibling skill `ts-custom-charts-liveboard-builder` (`board-pack` became its `liveboard-pack`, with `assemble.js`, `cluster-shot`, the narrative template and the example spec). The chart contract that was in the build guide is now `references/library-contract.md`; `make-index.py` moved to `helpers/`; a "Start here" table in `references/examples.md` maps shapes to library charts |
| 1.3.0 | 2026-09-30 | Library grown to 53 charts and a 50-tile, 7-tab board. Motion and drill-down rules (`AZ.tween`, `animator`, `settle`, crumbs; entrance is opacity-only); seven KPI variants; the sunburst is rebuilt on Plotly so its drill is an animated zoom; `assemble.js` strips comments and indentation from shipped code because the 50-tile import (2.8 MB) reset the connection while the trimmed 1.8 MB import succeeded; populate header text, then `await AZ.settle()`, before measuring layout |
| 1.1.0 | 2026-09-29 | Runs in the Claude app as well as Claude Code: a doctor step resolves every path and the browser, headed is preferred with a headless fallback, the Vite server is replaced by a zero-install static server, `snap --tile` checks container resizes, and docs move to `references/` |
| 1.0.0 | 2026-08-07 | Initial release |
