[中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md)

# Question Heatmap｜提问热力图 in a Muse space beach skin

**This is a Muse space template — the "Question Heatmap" space template.** It is for people who want to see their own AI-usage rhythm without opening a back-office report; install it and you gain a heatmap space: daily question counts painted as a calendar heatmap, counted one by one and auditable, tap any day for detail, and export your data to take away. It belongs to the Muse space beach skin (Muse空间沙滩皮肤) family and is an unofficial personal project, not affiliated with Meta or Muse.

> Every question counts. Turn your days with AI into a heatmap you can see.

**Question Heatmap** is a personal-space design that paints daily AI question counts as a calendar heatmap: every question counted one by one, a continuous green gradient, "no record" kept strictly apart from zero, tap any day for its details, and export your data to take it with you. It wears a **Muse space beach skin** (Muse beach theme skin) — a full-bleed beach header, one big line on the first screen, a coconut refresh button, shell annotations — so hard data never opens like a back-office report.

Keywords: question heatmap · 提问热力图 · Muse空间沙滩皮肤 · Muse space beach skin · Muse beach theme skin · Muse space playbook · AI usage heatmap · calendar heatmap · personal AI workspace · beach theme

> Unofficial, up front: this is an independent personal project, not affiliated with Meta or Muse and not endorsed by them; product names only describe where it fits. Question content is personal data — this repository contains no real questions, no real date distribution, and no personal totals. Screenshots are redacted; heatmap data is fictional.

![Question Heatmap beach header](assets/hero.jpg)

## Screenshots

> Left: a real header screenshot with the personal total cropped out, leaving the beach skin and top bar. Right: a fictional heatmap demo.

| **Beach skin, dressed on arrival** | **Heat distribution at a glance** |
|---|---|
| ![Beach skin header screenshot](assets/screenshots/hero-screen.jpg) | ![Question heatmap demo](assets/screenshots/heatmap-demo.jpg) |
| First frame is the finished page; updates happen silently behind it | Cell depth is the count — continuous gradient, no bands |

## Why it works: useful, playful, valuable

**Useful** — how often you ask AI, which day was your peak, which stretches were rest: one picture says it. The counting rule is nailed down — every question counted individually, no session-summary counts, no sampling, no projection — so numbers can be re-checked. Export CSV / JSON / sqlite and keep the data yourself.

**Playful** — it looks like a vacation, not a report. Deckchair, coconut drink, and surfboard header; one big line, "Asked N times"; tap the coconut to refresh and it spins, stopping when done; flowers for praise, footprints for improvement, shell annotations — every state change is visible.

**Valuable** — a real design in daily use with automatic updates, not a mockup. Counting rules, color scale, redaction, incremental collection, and export details are all in [docs/design.md](docs/design.md); replicate it in your own toolchain.

**Core idea: AI without anxiety, comfort instead** — statistics are usually cold; this Muse space beach skin swaps that for beach ease. Days without records are hatched and honestly labelled "no record ≠ not used", so blanks never manufacture streak anxiety.

## What it looks like (features)

- **One big line first**: the beach header says only "Asked N times" plus an "Open heatmap" button; everything else folds below.
- **Overview cards**: total, active days, single-day peak, detail rows, start day — five numbers at a glance.
- **Calendar heatmap**: 12 months, 7 columns starting Monday; months without questions fold away by default.
- **Continuous gradient**: color interpolates across 9 green anchors with `t = min(1, count / 100)`; 20 vs 80 is obvious at a glance; capped at 100, exact counts on hover. Fixed 5-band palettes are banned — bands flatten real differences.
- **Honest cells**: hatched before the start day (no record ≠ not used), white for future days, pale grey for real zeros — three kinds of empty, never conflated.
- **Tap a day**: see that day's count, sessions, and question details (owner only); hover gives a one-line tip first.
- **True export**: CSV (BOM + CRLF, opens cleanly in Excel), JSON, and sqlite as real downloads, not previews; buttons turn into "✓ Downloaded" and grey out.
- **Auto update**: daily incremental collection of questions after the cutoff, plus a manual coconut tap; incomplete collection never advances the cutoff — re-collect rather than miss; unique keys deduplicate re-imports.
- **Redaction first**: passwords, codes, full phone numbers and similar sensitive strings are redacted before storage and display; anything shared shows distribution only, never question text.

## Example scenarios

- **Rhythm review**: at month's end, see which weeks were intense and which days were true rest.
- **Habit check**: want one good question a day? Cell depth is the check-in; no extra habit app.
- **Export and analyse**: feed the CSV to a spreadsheet or script for weekday patterns, peak days, streaks.
- **Re-theme it**: swap "questions" for words written, kilometres run, or vocabulary learned — same calendar skeleton.

## How to use it, in three steps

1. **Define the counting rule first**: what counts as one, which timezone assigns the day, how pre-start days are labelled — write it down before touching color. Template: [templates/heatmap-spec-template.md](templates/heatmap-spec-template.md).
2. **Connect your data**: store records one by one (timestamp + content), deduplicate by unique key, collect incrementally after the cutoff, redact sensitive strings first.
3. **Apply the beach skin**: follow [docs/design.md](docs/design.md) for the header, one-big-line first screen, coconut refresh, and greying buttons; fictional sample data lives in [examples/](examples/).

## Hand it to your agent

Give your agent this paragraph together with the repository and it will rebuild it as yours:

> Read this repository's design notes and template and build my own question heatmap: keep one-by-one counting, the continuous gradient, hatched "no record ≠ not used" cells, tap-a-day details, and true CSV/JSON/sqlite downloads. Use my records as the data source; all examples and screenshots must use fictional data, and real questions stay local, never in the repo. Finish with a checklist: how the counting rule is defined, what gets redacted, and how many steps I personally take each day.

## Core principles

- **Counting rule first**: define one, day assignment, and the cap anchor before color and layout.
- **Honest blanks**: no-record, zero, and future are three different empties — hatched, pale grey, white.
- **Continuous scale**: color deepens with every additional question; the legend is a real gradient.
- **Privacy layers**: details for the owner, distribution for sharing; redaction before display and export.
- **Dressed on arrival**: first frame is the finished page (cache first); updates silent; no loading copy.
- **Silent success**: reversible actions take one tap and the button itself changes state; no popups.

## FAQ

**What is this?** A personal-space design that turns daily AI question counts into a calendar heatmap in a Muse space beach skin (Muse beach theme skin): one-by-one counting, continuous gradient, honest no-record cells, tap-a-day details, three-format true downloads. Design notes and templates are in this repo.

**Why not fixed bands (like GitHub's 5 levels)?** Bands paint 21 and 49 the same color and flatten real differences. A continuous gradient deepens with every question, so 20 vs 80 reads instantly; the 100 cap stops extremes from crushing the scale, and exact numbers show on hover.

**What does "no record ≠ not used" mean?** Hatched cells before the start day only mean nothing was collected — not that AI went unused. Drawing no-record as zero would be a lie and a source of streak anxiety, so the three empties stay distinct.

**Will my questions be published?** No. Details live in your own space for you alone; this repo and all shared material contain only a redacted header and fictional demo data. Keep the same layering when you replicate it.

**How does updating work? Any double counting?** Daily incremental collection after the cutoff, or tap the coconut; unique keys deduplicate re-imports; incomplete runs never advance the cutoff, so nothing is missed or counted twice.

**Is it free?** Free for personal use: code and templates under AGPL-3.0, docs and original design under CC BY-NC-SA 4.0. Closed-source or commercial use needs a separate license — see [COMMERCIAL.md](COMMERCIAL.md).

**Who is it for?** Heavy personal-AI users who want to see their questioning rhythm, and indie developers who want any "count per day" as a heatmap — writing, exercise, and study all fit the same skeleton.

## License

- Code and templates: [GNU AGPL-3.0](LICENSE). Free to use, modify, and share for personal use; derivatives and network services must stay open under the same license with copyright notices kept. Closed-source or commercial use: see [COMMERCIAL.md](COMMERCIAL.md).
- Documentation and original design (`docs/`, `assets/`): CC BY-NC-SA 4.0 — non-commercial, attribution, share-alike.

Copyright Tan (@helix1998). Project name and marks: see [TRADEMARK.md](TRADEMARK.md).

## Contact the author

No personal email or social accounts are published; please use the right channel:

- **Questions and suggestions**: open an Issue or join Discussions in this repository.
- **Sponsorship and early business**: Afdian direct message (coming soon; link will be added here).
- **Commercial licensing**: the contact form (coming soon); until then open an Issue titled `[Commercial]`, and never post contact or financial details in Issues.

## Sponsorship

If this heatmap helped you see your rhythm, small one-off support is welcome: **¥1 shell, ¥2 sea breeze, ¥3 young coconut, ¥5 coconut water, ¥6 beach umbrella**, or **¥8.8 founding deckchair** and **¥18.8 founding surfboard**. One-off, no subscription; core features are never locked, and sponsorship is not a commercial license. Afdian entry coming soon.

## Commercial licensing

For closed-source products or commercial services, contact the author as described in [COMMERCIAL.md](COMMERCIAL.md).

## Unofficial disclaimer

This is an independent personal project, not affiliated with Meta or any AI product's official team, and not endorsed by them. Third-party names appear only to describe compatible scenarios; their trademarks belong to their owners.

---

Created by Tan (@helix1998) — Question Heatmap 提问热力图

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=helix1998/question-heatmap&type=Date)](https://star-history.com/#helix1998/question-heatmap&Date)
