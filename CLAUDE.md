# Intro to Synthesis - Slide Deck

Interactive single-file HTML slide deck for a workshop at Synth Library Portland (March 29, 3PM). Uses VCV Rack for demos.

## File Structure

- `intro-to-synthesis-slides.html` - the entire deck (single file, HTML + CSS + JS)
- `intro-to-synthesis-outline.md` - workshop outline (slide inventory + hands-on VCV sequence)
- `talk-track.md` - speaker notes, one section per slide, then the VCV Rack walkthrough
- `signalfunctionset-page.md` - copy of the live page in the `signalfunctionset-web` repo (`src/content/projects/intro-to-synthesis.md`)
- `Patches/` - the six VCV Rack patches used in the workshop
- `Web Export/intro-to-synthesis-slides.html` - deploy copy, must be kept byte-identical to the root file

When the deck changes, re-copy it to `Web Export/` in the same commit.

The site hosts its own copy of the deck at `public/intro-to-synthesis/index.html` in `signalfunctionset-web`. That copy has extra SEO tags in its `<head>`, so port the body across and keep its head.

## Writing Style

All copy follows `WRITING-STYLE.md` in the `signalfunctionset-web` repo: the slides, canvas labels, talk track, outline, README and the Notes modules in the patches. Read it before writing copy, and read each new sentence back against its five questions.

## Browser Testing

The deck **does** load in the in-app Browser pane via its `file://` URL, so it can be verified directly. Working approach:

1. `mcp__Claude_Browser__navigate` to `file:///Users/sfs/code/Intro%20To%20Synthesis/intro-to-synthesis-slides.html` with `force: true` (a plain navigate will not pick up edits).
2. `resize_window` to an explicit 16:9 landscape size (e.g. 1280x720). The pane defaults to a narrow portrait shape that squeezes the layout and makes everything look broken. Re-apply after every navigate.
3. Drive the deck with `javascript_tool`: `goToSlide(n)` then the slide's own `draw*()` function. Read state back as a JSON string from an IIFE.

Known limitations:
- `computer` clicks land on the right element but **do not fire page event listeners**. To exercise a control, call `el.click()` from `javascript_tool` instead.
- `zoom` region cropping is not supported; it returns the full screenshot.
- Reading an `AudioParam.value` in the same tick as `setValueAtTime`/`setTargetAtTime` returns the *old* value. Set the state in one `javascript_tool` call and read it in the next, or the numbers will look off by one step.

Still run `node -c` on the script block as the first check - it catches syntax errors faster than a reload.

## Slide Numbering

Slides are **1-indexed** in conversation (matching the on-screen navigator), but **0-indexed** in code (`data-slide="0"` = slide 1).

### Deep linking

The current slide lives in the URL hash, 1-indexed to match the counter: `...slides.html#slide-6`. A refresh returns to that slide, and browser back/forward step through visited slides. A bare `#6` is accepted and normalised to `#slide-6`; out-of-range or unparseable hashes are ignored.

Query params (`?slide=6`) are **not** an option here. The deck is opened from `file://`, which is a null-origin document, and `history.pushState`/`replaceState` throw `SecurityError` there - so a query param could never be updated without reloading. The hash needs no History API.

Note this also means **the in-app Browser pane cannot test deep linking**: it serves the deck from a `data:` URL, which silently discards hash assignments. To verify, serve over HTTP instead - `preview_start` with `{name: "slides"}` uses the `.claude/launch.json` config, and the hash behaves normally on `http://localhost:8080`. Add a cache-busting query (`?v=2`) when re-testing after an edit; the browser will otherwise serve a stale copy.

| Slide | Code Index | Title |
|-------|-----------|-------|
| 1 | 0 | Intro to Synthesis (title + playable mini synth) |
| 2 | 1 | Three Questions |
| 3 | 2 | Voltage Basics |
| 4 | 3 | CV = Audio |
| 5 | 4 | Four Waveforms |
| 6 | 5 | Fundamentals & Overtones |
| 7 | 6 | The Filter |
| 8 | 7 | Pitch & Frequency |
| 9 | 8 | 1 Volt per Octave |
| 10 | 9 | Controlling Pitch |
| 11 | 10 | Noise |
| 12 | 11 | Clocks |
| 13 | 12 | Gates & Triggers |
| 14 | 13 | Envelopes |
| 15 | 14 | The VCA |
| 16 | 15 | The LFO |
| 17 | 16 | Envelope as Modulation |
| 18 | 17 | Building the Classic Voice |
| 19 | 18 | Build the Voice (7-step interactive builder) |
| 20 | 19 | Next Steps |

Adding or moving a slide means updating `data-slide`, the `switch` in `drawCurrentSlide()`, the `current === 13` checks in the envelope code, the counter's initial text, this table, the outline and the talk track.

## Chart / Visualization Style

All canvas-based charts should follow these conventions consistently:

### Layout
- Use `initCanvas(id, w, h)` helper (handles DPR scaling)
- Standard margins: `mL = 72, mR = 30–60, mT = 40–52, mB = 40–64` (adjust per chart; left margin needs room for y-axis labels)
- Plot area: `pW = w - mL - mR`, `pH = h - mT - mB`

### Border & Grid
- **Light grey thin border** around plot area: `ctx.strokeStyle = '#bbb'; ctx.lineWidth = 1; ctx.strokeRect(mL, mT, pW, pH)`
- **Zero/center line**: `ctx.strokeStyle = '#bbb'` or `'#999'`, lineWidth 1–1.5
- No dark backgrounds, no scope-style green grids - keep it clean on white

### Axes
- **Y-axis labels**: `ctx.font = '600 12–13px Source Code Pro, monospace'; ctx.fillStyle = '#1a1a1a'`, right-aligned at `mL - 10`
- **Y-axis title** (vertical, rotated): `700 12px Source Code Pro`, colored by meaning (green for amplitude)
- **X-axis labels**: centered, `'600 13px Source Code Pro'`, `#1a1a1a` for primary, `#888` for secondary
- **X-axis title**: `700 12px Source Code Pro`, colored by meaning (blue for time/frequency)
- **Tick marks**: `#1a1a1a`, lineWidth 2

### Color Coding (semantic)
- **Blue `#0066cc`**: pitch, frequency, time - anything related to "how fast"
- **Green `#2e7d32`**: amplitude, level, dynamics - anything related to "how loud"
- **Orange `#cc4400`**: waveshape, timbre, control signals - anything related to "what shape"
- Waveform-specific colors are defined in `WAVE_HARMONICS` objects with `.color` and `.rgb` properties

### Signal Traces
- Line width: 2–2.5 for primary traces, 1.5 for secondary
- Optional subtle fill under curves: `rgba(r, g, b, 0.06–0.1)`

### Annotations
- **Period brackets** (top or bottom): colored line with end caps showing one cycle width, labeled with period/frequency
- **Amplitude brackets** (right side): green vertical bracket with voltage label
- Font for annotations: `'600 11–12px Source Code Pro, monospace'`

### Do NOT use
- Dark/black scope backgrounds
- Green phosphor glow effects
- Shadow/blur effects on traces
- Non-standard color schemes

## Typography Tiers

All text sizes are standardized. Do NOT add inline `font-size` overrides - use the CSS classes instead.

| Tier | Size | CSS | Usage |
|------|------|-----|-------|
| h1 | 56px | `h1` | Title slide only |
| h2 | 24px | `h2` | Slide titles |
| h3 | 28px | `h3` | Major sub-headings (rarely used) |
| h4 | 20px | `h4` | Sub-headings within slides |
| Body | 20px | inherited from `body` | Primary slide text (paragraphs, explanations) |
| Callout | 18px | `.slide-callout` | Bottom-of-slide takeaway lines |
| Description | 15px | `.desc-text` | Helper text below controls, secondary descriptions |
| UI controls | 13px | `.wave-btn`, `.audio-btn`, `.slider-row label/val` | Buttons, slider labels, value readouts |
| Micro-label | 11px | `.micro-label` | Uppercase faint section labels ("Time Domain", "Target:", etc.) |
| Section marker | 13px | `.section-marker` | "Timbre", "Pitch", "Rhythm" etc. Topic only, no "Part N" prefix |

### Fonts
- **EB Garamond** (serif): all body/heading text
- **Source Code Pro** (monospace): UI controls, data readouts, canvas labels, section markers

### Special-purpose (OK to inline)
- Pitch note display: 32px (data readout, slide 8)
- Pitch freq readout: 16px (monospace data, slide 8)
- Envelope ADSR labels: 12px (tight control panel, slide 14)
- Canvas axis/annotation labels: 10–13px Source Code Pro (chart-specific)

## HTML Slide Style Rules

These rules apply when writing slide HTML. Follow them for every new or modified slide to avoid recurring issues.

### Text sizing
- **Primary explanatory text** uses bare `<p>` tags (inherits 20px body size). Do NOT use `desc-text` for substantive content - only for genuinely secondary helper text (e.g. "Sweep the cutoff to hear harmonics disappear").
- **Never add inline `font-size`** unless listed in Special-purpose above. Use the CSS classes.
- If two adjacent paragraphs look like different sizes, one probably has `desc-text` when it shouldn't.

### Color in HTML
- **Do NOT use `style="color: var(--accent-blue)"` or any inline color** on body text, `<strong>`, or `<span>` tags. Body text is always `#1a1a1a` (inherited).
- `<strong>` is for bold emphasis only, never colored.
- Headings use inherited color by default. The **only exception** is a heading acting as a legend key for an adjacent diagram, where the color must match the corresponding element in the canvas. Current legend headings:

  | Slide | Element | Colors |
  |-------|---------|--------|
  | 2 Three Questions | `h3` Timbre / Pitch / Rhythm | orange / blue / green |
  | 3 Voltage Basics | `h4` Amplitude / Time / Waveshape | green / blue / orange |

  If you add color to a heading, the matching canvas element must already use that color. Never color a heading for emphasis alone.

### Canvas text color
- **Data labels** (voltages, notes, values): `#1a1a1a`
- **Secondary values** (frequencies, dim info): `#888`
- **Column/axis headers**: `#999`
- **Semantic color** (blue/green/orange) is reserved for chart elements: signal traces, axis titles describing a dimension, annotation brackets. Never use semantic color on table data text.

### `.slide-callout em` pattern
- Used for the key takeaway phrase at the bottom of a slide.
- The `<em>` highlights a short phrase (2-5 words), not single words like "the" or "a".
- CSS makes it non-italic with slightly heavier weight. No color - callouts stay dim.

### Punctuation
- **No em dashes, and no spaced hyphen (` - `) standing in for one** in anything a reader sees. Recast the sentence with a colon, a comma, parentheses or a full stop. Code comments are exempt from the hyphen rule.
- Numeric ranges use `to` or a plain hyphen (`20 Hz to 15 kHz`, `1-10 ms`), never an en dash, in anything user-visible.

### Checklist before finishing a slide
1. No inline `font-size` except special-purpose items
2. No inline `color` on body text, `<strong>`, `<h3>`, or `<h4>`
3. Canvas text uses `#1a1a1a` / `#888` / `#999` only (no semantic color on data)
4. `desc-text` only on genuinely secondary helper text, not main content
5. No em dashes anywhere, and no ` - ` used as a dash in visible copy
6. JS syntax validates: `sed -n '/<script>/,/<\/script>/p' file | sed '1d;$d' | node -c`
