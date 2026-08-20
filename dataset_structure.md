# Dataset Structure — `nikah_dataset.json`

This document describes the schema so an animation agent can branch its rendering logic per entry, without needing to inspect the whole file first.

## Top level

```json
{
  "book_title": "string",
  "topic": "string",
  "note": "string — source disclaimer",
  "entries": [ {...}, {...} ]
}
```

Everything the agent needs to render lives inside `entries`. Iterate that array; each element is one self-contained "scene."

## Fields present on every entry

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Unique key, e.g. `"nikah-007"`. Use as a stable animation/scene ID. |
| `section` | string | Chapter grouping (e.g. `"صداق (مہر)"`, `"حرمتِ مصاہرت — زنا"`). Group scenes under this for navigation/chapters. |
| `type` | enum | Structural shape of the entry — drives *which fields exist*. See below. |
| `content_type` | enum | Drives *animation style*. See mapping below. |
| `proposition` | string | The question/topic — use as the scene's title/headline. |

`type` values in this dataset: `ruling` (20), `definition` (2), `table` (4), `list` (2), `clarification` (2).

`content_type` values: `disagreement` (17), `consensus` (4), `table_comparison` (4), `summary` (2), `definition` (1), `list` (1), `narrative_list` (1).

---

## `type: "ruling"` — the core, most common shape

The default "scholars disagree/agree on X" entry.

```json
{
  "type": "ruling",
  "content_type": "disagreement | consensus",
  "proposition": "...",
  "consensus": "string or null",
  "positions": [
    { "holder": "جمہور", "view": "..." },
    { "holder": "ظاہریہ", "view": "..." }
  ],
  "evidence": [
    { "type": "quran | hadith | athar | reasoning", "text": "...", "translation": "optional", "used_by": "optional" }
  ],
  "reason_for_difference": "string or null — the سببِ اختلاف analysis",
  "table": "object or null — see table shape below",
  "notes": "string or null"
}
```

**Optional extra fields** appear on a handful of `ruling` entries for richer debates — check for these before assuming the shape above is exhaustive:
- `background` — scene-setting context paragraph before the positions.
- `detail_positions` — array of extra explanatory bullet strings (used once, for the 5-way واجب/مستحب/مباح/مکروہ/حرام breakdown).
- `evidence_debate` — array of `{ dalil_number, text, side/holder_reading fields, ..._response }` for entries structured as "dalil → rebuttal → counter-rebuttal" (e.g. `nikah-016`, `nikah-017`, `nikah-023`). This is the richest field — good candidate for a "debate volley" animation (claim bounces to response).
- `objection_and_response` / `objection_and_tarjih` — a closing `{objection, response/rajih_qawl}` pair, use for a "verdict" beat at the end of a scene.
- `further_hanafi_note_on_aisha_hadith` — array of follow-up strings.
- `example` — `{ scenario, answers: [{holder, view}] }`, a worked example (e.g. `nikah-030`). Good for a narrative/story animation.

**Animation cue:** if `positions.length === 1` or `consensus` is non-null → converging/agreement animation. If `positions.length > 1` → branching paths, one per `holder`.

---

## `type: "definition"`

```json
{
  "type": "definition",
  "content_type": "definition",
  "term": "النکاح",
  "meanings": [
    { "kind": "لغوی (پہلا معنی)", "meaning": "...", "example": "string or null" }
  ]
}
```
**Animation cue:** sequential reveal, one meaning unfolding into the next (etymological → technical).

---

## `type: "table"`

Used when the source document itself had a literal table as the primary content.

```json
{
  "type": "table",
  "content_type": "table_comparison",
  "proposition": "...",
  "scenario": "optional narrative setup before the table",
  "table": {
    "title": "optional",
    "columns": ["col1", "col2", ...],
    "rows": [
      { "label": "row name", "values": ["✓", "✗", null, "free text"], "note": "optional per-row explanation" }
    ]
  },
  "notes_list": ["optional array of closing clarification bullets"],
  "evidence": []
}
```

**Important:** `values` array entries can be `"✓"`, `"✗"`, `null` (cell intentionally empty — check the row's `note` field, it usually explains *why*, e.g. "single-condition trigger, other columns not applicable"), or a free-text string (a scholar's name, a conditional answer, etc. — not every cell is boolean).

**Animation cue:** grid/matrix reveal, cell by cell or column by column. `null` cells should render as visually empty, not as an error — pair with `note` as a tooltip/callout if present.

---

## `type: "list"`

```json
{
  "type": "list",
  "content_type": "list | narrative_list",
  "proposition": "...",
  "items": [ /* shape varies — see two variants below */ ],
  "notes": "optional",
  "evidence": []
}
```

Two `items` shapes exist in this dataset — check keys before rendering:
- **Plain list** (`content_type: "list"`): `{ "label": "...", "status": "متفق علیہ | مختلف فیہ" }`
- **Narrative list** (`content_type: "narrative_list"`): `{ "number": 1, "example": "a little story/scenario", "mane": "the named legal impediment" }` — this one is written as a running scenario (see `nikah-025`), so it animates well as a sequential storyline, one numbered scene per impediment.

---

## `type: "clarification"`

Summary/synthesis entries — not a live scholarly dispute, but a wrap-up or cross-cutting analysis.

```json
{
  "type": "clarification",
  "content_type": "summary",
  "proposition": "...",
  "background": "optional",
  "points": ["optional array of strings"],
  "positions": "optional array, same shape as ruling.positions",
  "table": null
}
```
**Animation cue:** calmer/slower pacing than `disagreement` scenes — this is a "here's where things land" beat, good for a recap or transition screen between chapters.

---

## Suggested `content_type` → animation style mapping

| `content_type` | Suggested animation |
|---|---|
| `consensus` | Single path, converging lines, "all agree" visual |
| `disagreement` | Branching paths, one branch per `holder` in `positions` |
| `table_comparison` | Animated grid/matrix, row or column reveal |
| `definition` | Sequential unfold (etymology → usage) |
| `list` | Simple stacked/checklist reveal |
| `narrative_list` | Story-mode, one scenario per item, sequential |
| `summary` | Slower "landing" beat, recap style, transition |

## Practical notes for the agent

- Always branch on `type` first (what fields exist), then `content_type` (how to animate).
- `positions[].holder` names repeat across entries (جمہور، حنفیہ، مالکیہ، شافعی، ظاہریہ, etc.) — safe to assign each a consistent color/icon across the whole app for visual continuity between scenes.
- Not every entry has every optional field — always null-check before rendering (`evidence`, `table`, `notes`, etc. are frequently `null` or `[]`).
- `evidence[].type` values seen: `quran`, `hadith`, `hadith_narrative`, `athar`, `reasoning` — Qur'an/hadith text could get distinct visual treatment (e.g. different font/frame) from `reasoning`.
