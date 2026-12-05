# Filing Diff

**Paste two periods of the same filing section. Every change in the wording, redlined sentence by sentence.**

Put last year's 10-K Risk Factors on the left, this year's on the right. Filing Diff lays the new document out as a redline — deleted words struck through in red, added words in green, vanished sentences reinserted where they used to sit — and also sorts everything into an audit list you can check group by group. Deterministic alignment, no AI, no account, no server: the same input always gives the same output. It does not fetch anything from EDGAR and stores nothing; you bring the text.

## What it shows you

- **A redline view first.** The new filing in its original section order. Changed sentences are marked in place, word by word; new sentences are shaded whole; gone sentences are struck through and put back at their original position, anchored after the previous paired sentence in the same section. Jump between changes with the Prev / Next buttons or the J / K keys, and fold away every paragraph that did not change
- **An audit view, same counts.** The four groups as lists — the same mental model as Transcript Diff. Number-carrying changes sit in their own group at the top. Every changed sentence in the redline carries an anchor that jumps to its audit entry, and every audit entry links back to its place in the redline. The overview band and both views read one shared counts object, so the numbers cannot disagree. A proportional bar in the overview shows where the changes concentrate, Item section by Item section; click a segment to jump to that section
- **The number rule, stated up front.** Page numbers, Item numbers and table numbers are noise — and so are bare years and fiscal-year labels, the same rule Transcript Diff uses: a year rolling from 2024 to 2025 is not, by itself, a number change. Percentages, dollar amounts, durations and counts are signal, extracted by type: any sentence still carrying a signal number after the noise is stripped belongs to the number group, and the entry shows which values moved. A customer-concentration move from 31% to 38% lands there, reported as 31% → 38% — that is the first thing you check. The number group overlaps the other groups on purpose: a number change is also a change, and is counted in both, as in Transcript Diff
- **Boilerplate in a grey drawer.** Sentences matching the filing-boilerplate pattern library (forward-looking statements notices, safe-harbor language, incorporation by reference, and the like) are set aside in a collapsible drawer, each with the reason it was set aside. So is a pure cross-reference update — a "see Note 12" sentence whose only change is the note number and the fiscal year rolling over. A substantive sentence that merely mentions Note 12 is never set aside. Boilerplate never enters the four groups, so a reworded legal notice cannot drown the real changes

## How the pairing works

Alignment runs in two stages: paragraphs are paired first, then sentences inside them — in order, so two similar sentences that swap places inside a paragraph cannot be cross-paired. Similarity is a unigram-plus-bigram Dice score, sensitive to word order and word frequency. A sentence that survives pairing nowhere is re-paired across the whole document at a stricter similarity bar; if it lands in a different Item section than it started in, it is listed as **moved**, with both section names shown, instead of splitting into one gone and one new — and a move is not counted as a change, so renaming a whole section no longer inflates the changed count. What still cannot pair lands in Gone or New, so read those two groups as candidates to check, not verdicts.

## Also in the file

- A copyable plain-text summary of the whole comparison, including the change distribution by Item section, the moved sentences listed separately, and the values behind every number change
- Paste one period only and it returns the sentence list instead, grouped by section, with number sentences tagged and boilerplate set aside
- Tables are read as plain text; there is no structured table parsing in v1
- English filings only in v1

## Use it

- **In the browser, nothing to install:** open the tool page at miaobuilds.com/filing-diff/
- **As a file:** download `filing-diff-en.html` and open it in any browser

One file, about 48 KB. It runs entirely on your machine, makes no network calls, and uploads nothing. Your filings never leave your computer.

## What changed in v1.1

v1.1 is a merge. A second, independent build of the same spec was produced with a different AI tool, the two were run against the same acceptance probes, and the better engine parts of the other build were folded into this one: typed number extraction that reports which values moved, a Dice similarity score in place of set overlap, order-preserving sentence alignment inside paragraphs, a proportional section-distribution bar, and jumps that run in both directions between the redline and the audit list. Three counting rules were also settled: the number group overlaps the change groups (a number change is also a change); a bare year change alone is noise, not a number signal; and moved sentences are listed separately and no longer counted as changes.

## The demo

The built-in demo is a fictional company, NorthPeak, with two periods of its 10-K Risk Factors and five planted changes: a sentence that changes (one fabrication partner becomes two), a sentence that disappears (rapid technological change), a sentence that appears (cybersecurity threats), a number that moves (largest customer concentration, 31% → 38% of revenue), and a boilerplate tweak ("risks and uncertainties" becomes "substantial risks and uncertainties" in the forward-looking statements notice). The demo run reports 2 changed, 1 gone, 1 new, and 1 number sentence — the number change is one of the two changed pairs, sits in the number group, and is reported with its values, 31% → 38% (the fiscal year rolling over in the same sentence is noise and is not reported) — plus the boilerplate tweak in the grey drawer, where it belongs. Load it and check the checker.

## Origin

Tool No.004 from [MiaoBuilds](https://miaobuilds.com). The Transcript Diff engine pointed at filing sections instead of earnings calls, built in public, one tool at a time.

## License

MIT for this free version.
