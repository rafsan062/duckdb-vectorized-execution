# Agent handoff: DuckDB vectorized execution demo

This guide is for AI agents helping teammates extend `duckdb-vectorized-demo.html`. Read it fully before you change anything. It records how the existing sections were built, what the team expects from an agent, and the rules the finished parts follow.

## 1. What this is

`duckdb-vectorized-demo.html` is a single, self-contained HTML file used live in our CPSC 5300 presentation. It teaches DuckDB's vectorized execution with presenter-controlled animations, using our café query:

```sql
SELECT SUM(quantity * unit_price) FROM cafe_sales WHERE quantity >= 2
```

Top tabs are the major sections. Each section is a sequence of steps driven by Back/Next.

| # | Section | Status | Steps |
|---|---|---|---|
| 1 | Storage | Finished | 5: database file, table rows, row groups, column segments, query columns |
| 2 | DataChunks | Finished | 4: table scan, Vectors, DataChunk, batches |
| 3 | Pipelines | Finished | 16: roles, construction (plan, visit Aggregate, Projection, Table Scan, two pipelines), scan, filter, selection vector, apply selection, projection, aggregate sink, more chunks, rest of the table, combine & finalize, output pipeline |
| 4 | SIMD | Placeholder ("soon") | Owner: Kevin (`simd/`, white paper §3) |
| 5 | Benchmarks | Placeholder ("soon") | Owner: Jeffrey (`benchmarks/`, white paper §4) |

There is also a **View implementation** side panel, toggled by its button or the I key, that shows exact DuckDB C++ excerpts for the current step (see §7).

Treat Storage, DataChunks and Pipelines as **finalized**. Do not change their animations, wording, step order or navigation unless the teammate explicitly asks.

## 2. Sources of truth

1. **The white paper**: `writeup/DuckDB_Vectorized_Execution_White_Paper.pdf`. Every technical claim in the demo must be supported by it. If a request conflicts with the paper, say so and follow the paper. Our owner said of a requested source list: "the coverage that i gave you is kind of inspiration, not the entire thing ... the source of truth is the whitepaper."
2. **DuckDB source at the pinned commit** `87d96b7773a10356b11cc15c352125acdc58a9ce`, checked out at `../duckdb` relative to this repository. Verify it with `git -C ../duckdb rev-parse HEAD`.
3. **Visual style**: the slides in this folder (`DuckDB-Vectorized-Query-Execution.pdf` / `.pptx`) and the existing demo itself.
4. **Data**: `dataset/` (generator and baseline query); `benchmarks/` (scripts and results). For the 10,000-row dataset the query returns **126989.25**.

**Course policy.** The course AI policy (`AGENTS.md` in the course workspace) requires that the student can explain every claim. Never fabricate source lines, line numbers, debugger output or measured results. If you have not seen it, say so. Ask the teammate whether they need an orientation log for their part.

## 3. How to work with the team (what made this go well)

- **Start with `git pull`.** Teammates work in the same file.
- **Read before writing.** Read the relevant paper section and the existing code first. Point to the paper or the source for important claims.
- **Propose, then build in slices.** For a new section, build the first few steps, show screenshots and ask for approval before doing the rest. Use multiple-choice questions for real decisions, such as a design choice or how to handle missing evidence.
- **Minimal, focused changes.** Requests usually say "preserve the existing design, animations, layout, and navigation." Change only what was asked. If something unrelated looks wrong, mention it rather than fixing it silently.
- **Verify in a browser, every time** (checklist in §8). Embed screenshots in your replies.
- **Report plainly.** Lead with the outcome, say what you checked, and say what you could not check. For example, a headless browser cannot judge animation pacing, so ask the teammate to click through.
- **Don't commit or push unless asked.** When asked, commit only the demo files involved.
- **Reword imprecise requests that would be inaccurate, and explain why.** Example: the request "say that downstream operators consume only 1 chunk" became "Downstream operators receive one chunk at a time", because operators do process every chunk, just one at a time.

## 4. Teaching design principles

These come from the owner's requests and corrections:

- **Understandable in about 10 seconds, without reading paragraphs.** One headline and one short subtitle per step. The illustration carries the meaning.
- **Each step builds visually on the previous one.** The same elements move between steps instead of being replaced. For example, table cells regroup into row groups, then separate into segments.
- **Manual control only.** Animation runs when the presenter presses Next/Back. A short, timed sequence inside a step is fine, for example chunks being built one after another. Nothing loops, auto-advances or plays unprompted.
- **One concept per step.** When a step does two things, split it. The query-column highlight became its own Storage step 5 for this reason.
- **Make the key object unmistakable.** After feedback, Vectors became large tinted boxes with titles, column headers, big values and position numbers 0–5. Storage and memory got separate zones with icons: disk/"Storage" in gray, chip/"Memory" in teal.
- **Keep one small, consistent example throughout.** We use the same `cafe_sales` rows, the same 6-row chunk (rows 0–5), and the same values in every section, so students can follow one chunk.
- **Small illustrative numbers, with the real number beside them.** For example: "This example: 6 rows per chunk · DuckDB default: up to 2,048". Always label which is which.
- **Remove inspector clutter:** no byte offsets, compression algorithm names, statistics or debug panels in the animation. Code lives only in the implementation panel.
- **Presentation-sized:** large controls and labels readable from the back of a classroom. It must work at 1920×1080 and at 1280×720 (projector).

## 5. Accuracy rules for content

**Real numbers** (from the paper, our trace and our data):

| What | Value |
|---|---|
| Default row-group size | 122,880 rows |
| 300,000-row illustrative table | row groups of 122,880 + 122,880 + 54,240 |
| Experiment dataset | 10,000 rows |
| Vector / chunk size | up to 2,048 rows (`vector_size.hpp`) |
| Trace: rows passing the filter | 2,048 candidates → 1,638 qualifying |
| Query result | 126989.25 |

**Labeling and wording:**

- Mark every made-up number as an example. The 300,000-row table is labeled "Illustrative ... our café experiment used 10,000 rows". The 18-row aggregate walkthrough explicitly transitions to the full 10,000 rows.
- **Do not imply physical layout we have not verified.** For example, don't suggest a column or row group is one contiguous disk block. Say "each column uses one or more segments, commonly compressed".
- **Animations are illustrations, not debugger traces.** Only show values recorded in the white paper (for example, the LLDB observations in §2.2), and attribute them: "in our trace".
- **Don't add DuckDB internals the paper does not discuss.**

## 6. Code architecture (how to add a section)

Everything is in one file: CSS in `<style>`, markup, then one `<script>`. There are no external dependencies and no network access; the demo must work offline.

**Stage model**

- Each section draws on its own `.stage`: a fixed **1280×600 design space**. `fit()` scales it to the window through a `ResizeObserver`.
- Use design-space pixels inside a stage; never use viewport units.
- Elements are created once with `make(cls, html, parent)`. They get class `el` and are absolutely positioned.
- Each step is a **layout function** that calls `place(el, { x, y, w, h, o, d })`. `o` is opacity and `d` is the transition delay in ms. CSS transitions on `.el` animate between layouts. Hide an element by setting `o: 0`; don't remove it. `vis(el, geom, on, o, d)` is the Pipelines helper.
- `instant(root, fn)` applies a layout with transitions off. Use it to snap into a known state.
- **Every `setTimeout` must be pushed to the global `timers` array.** `stopTimers()` clears them when the presenter navigates; stray timers corrupt the next step.

**Section registry.** Entries live in `SECTIONS` (near `/* ---------- navigation ---------- */`):

```js
{ name: 'Pipelines', stage: stage3, steps: PIPE_STEPS, render: renderPipes, settle: (n) => layoutPipes(PIPE_KEYS[n - 1]) },
{ name: 'SIMD' },        // placeholder: no steps → "soon" tab and placeholder card
```

- `steps`: an array of `{ tab, title, sub }`.
  - `tab` is the short step name in "Step N of M — tab".
  - `title` is the headline.
  - `sub` is the single subtitle line.
- `render(n, prev)`: animate into step `n`.
  - `prev` is `0` when entering the section or replaying step 1. In that case, snap to a sensible start with `instant` first.
  - Back navigation calls `render(n, n + 1)`, so handle both directions.
- `settle(n)`: lay out step `n`'s **final** state synchronously, with no timers. The Replay button (R key) calls `instant(stage, () => settle(step - 1))`, then `render(step, step - 1)`.

**Adding SIMD or Benchmarks**

1. Add `<div class="stage" id="stage4" aria-hidden="true"></div>` inside `#wrap`.
2. Add `const stage4 = document.getElementById('stage4')` and a `make4` helper.
3. Write the steps array, the layout functions, `render` and `settle`.
4. Replace `{ name: 'SIMD' }` with the full entry. The "soon" label and the placeholder disappear automatically.
5. In the init block at the end of the script (`CLAYOUTS.pre(); layoutPipes(0);`), add your section's initial hidden layout so it doesn't flash on first visit.
6. Prefix new CSS classes or scope them to your section. Don't restyle shared classes such as `.cell`, `.hdr`, `.arrow` or `.vbox` in ways that change the finished sections.

**Keyboard and controls (keep them working):** ← and → (also PageUp/PageDown) navigate; R replays; I toggles the panel. At the last step, Next reads "Next section: X →" instead of restarting.

## 7. Implementation panel

All the data lives in the script block `/* ---------- Implementation panel ... */`.

- **`IMPL_SRC`**: excerpts keyed by name. Each has `{ title, file, lines, url, rows }`.
  - `rows` holds `[lineNo, text]` or `['gap', 'label']`; a gap renders as ⋮.
  - `url` is `https://github.com/duckdb/duckdb/blob/87d96b7773a10356b11cc15c352125acdc58a9ce/<path>#L<lo>-L<hi>`.
- **`IMPL_INFO[key]`**: `{ what, why }`. These are one-sentence answers to "What it does" and "Why DuckDB uses it".
- **`IMPL_STEPS['Section:step']`**: either `{ src, hl: [lines], tags: { line: 'label' }, now, trace? }` or `{ note }`.
  - `now` is the "In this step" text.
  - `trace` renders as "Recorded in our LLDB trace (white paper §2.2): …". Use it only for observations the paper records. Name the right paper section if yours differs; the label in `renderImpl` is currently fixed to §2.2.
  - A step with no entry shows "No source excerpt for this section."

**Rules**

- **Excerpts are exact source text** at the pinned commit. Tabs become 2 spaces and blocks are de-indented. Line numbers must match the commit.
  - Copy lines programmatically: read the file in `../duckdb` and emit the rows. Don't retype them.
  - Before finishing, verify every `hl` and `tags` line exists in its excerpt.
- **Use only files and lines the white paper cites for that topic.** When the paper cites only documentation (as for Storage), show a `note` that says so rather than picking source yourself.
- **Keep excerpts short enough** that all highlighted lines are visible without scrolling at 1280×720 with the panel open. Long lines wrap and use extra height.
  - Omit uninteresting lines with labeled gaps. Mirror the paper's own excerpt where it prints one.
- The panel has fixed footer text stating that excerpts come from commit 87d96b7 and that the animation is an illustration, not a debugger trace. Keep both statements true.

**Citations in paper §3 and §4 that are likely starting points** (confirm in the paper before using any):

- **§3 (SIMD):**
  - `scalar_executor.hpp:127–190`
  - `arithmetic.cpp:1495–1500`
  - `planner.cpp:36–58`, `optimizer.cpp:602–631`, `client_context.cpp:487–500`
  - `pipeline_executor.cpp:746–818`
- **§4 (Benchmarks):**
  - `build_variant.sh`, `prepare_data.sh`, `run_bench.sh`, `profile_operators.sh`
  - `times.csv`, `counters.csv`, `correctness.csv`
  - `vector_size.hpp:15–21`, `arithmetic.cpp:1258`, `sum.cpp:500–501`, `decimal.hpp:32`
  - `bitpacking.cpp:29`, `validity_uncompressed.cpp:267`, `types.cpp:1030–1034`, `single_file_block_manager.cpp:369–372`
  - The `-fno-vectorize -fno-slp-vectorize` build flags (LLVM reference [6])
  - Tables 1–2, Figures 5–6
- **Benchmark numbers:** use the values reported in the paper's tables. If the raw files under `benchmarks/results/` seem to disagree, ask; don't choose a value yourself.

## 8. Testing checklist (run before reporting)

1. Serve the folder: `python3 -m http.server 8765` in `presentation/`. Open `http://localhost:8765/duckdb-vectorized-demo.html`.
2. Test at **1920×1080** and **1280×720**, with the panel both closed and open.
3. For every step in your section:
   - There are no JavaScript errors.
   - Nothing overflows the stage.
   - Element edges don't touch container edges. Leave visible padding: a box flush against its background lane was reported as a bug.
   - Text doesn't clip.
4. Navigate forward and backward across section boundaries. Then press Replay on several steps, including step 1.
5. Navigate quickly in the middle of an animation. No stray elements should appear (this catches timers not pushed to `timers`).
6. With the panel open, check that every highlighted line is visible and the panel body doesn't overflow.
7. Check that the finished sections still behave exactly as before. `git diff` should show only additions or intended edits.
8. Stop the server afterwards.

## 9. Don'ts

- Don't redesign or "improve" Storage, DataChunks or Pipelines unasked.
- Don't add external libraries, fonts from a CDN, images from the web, or anything that needs a network connection.
- Don't split the file or introduce a build step.
- Don't add auto-playing, looping or uncontrolled animations.
- Don't put C++ code, debugger output or benchmark tables inside the animations; code belongs in the implementation panel.
- Don't invent numbers, source lines or trace observations. Don't present illustrative values as measured.
- Don't add paragraphs of explanatory text on the stage.
- Don't commit or push unless asked.

## 10. How the existing sections were developed (condensed history)

1. **Storage v1** was an interactive inspector (click row groups, see segments). The owner rejected it as "too technical and cluttered".
2. **Storage redesign:** a four-step animated story (file → table → row groups → segments), using a small example with the real 122,880 default alongside it. Inspector panels, offsets and algorithm names were removed.
3. **Storage refinements:**
   - Segment wording made accurate: "one or more segments, commonly compressed".
   - The 300,000-row table labeled as illustrative, versus our 10,000-row experiment.
   - A file-opening animation between steps 1 and 2.
   - An overflowing chip fixed.
   - The query-column highlight split into its own step 5.
4. **Navigation:**
   - Top tabs became major sections only.
   - A step indicator, "Step N of M — name", was added.
   - Large Back/Next buttons and keyboard support were added.
   - The last step shows "Next section: X →" instead of restarting.
5. **DataChunks:**
   - Continues from Storage's highlighted columns.
   - Scan reads only the needed columns; values become Vectors, and Vectors form a DataChunk. A gold band shows that the same position means the same row.
   - Batches of up to 2,048 rows, shown as 6-row examples.
   - Follow-ups made Vectors more prominent, added position numbers, added the "one chunk at a time" caption, and separated storage and memory zones with icons.
6. **Pipelines:**
   - Construction is built top-down (Aggregate → Projection → Table Scan) and executed bottom-up.
   - Then one 6-row chunk goes through filter, selection vector, projection and aggregate sink, followed by combine, finalize and the 1-row output.
   - Later additions:
     - a Source/Operator/Sink roles intro;
     - the Aggregate's sink/source dual role;
     - an explicit transition from the 18-row example to all 10,000 rows.
7. **Replay button** (R) for each step.
8. **Implementation panel:**
   - A design for the first few steps was approved first; the rest followed.
   - The owner chose to keep the "Recorded in our LLDB trace" lines and to show a docs-only note for Storage.
   - Later polish: highlighted file names, and trimming long excerpts so the highlights fit at 1280×720.
