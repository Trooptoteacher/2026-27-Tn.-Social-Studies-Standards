# 2027-28 — the 2024-adopted standards (IN PROGRESS: U.S. History only)

Adopted by the Tennessee State Board of Education on **2024-02-16** and
implemented in the **2027-28** school year, per the TDOE social studies
standards page: *"The revised social studies standards will be implemented
during the 2027-2028 school year."*

**This folder does not replace `standards/`.** 2026-27 is the live year until
it is not, and a consumer switches years by switching files.

| file | course | prefix | codes | standards | status |
|---|---|---|---|---|---|
| `hs-us-history.json` | United States History and Geography: Post-Reconstruction to the Present | US | US.01–US.94 | 94 | ✅ verified |
| grades 6, 7, 8, GC, W, TN | | | | | ⬜ not yet ingested |

Source: the **published** file from the TDOE standards page,
`TN Academic Social Studies Standards_25.pdf`, pp. 225–243. Verified identical
in extracted text to the SBE adoption attachment of 2024-02-16 on all 269 pages
but one, and that one differs only in whitespace.

Parser: `history-hack-web-app/scripts/standards/ingest_us_2024.py`. It refuses
to emit anything it has not verified.

## What changed for U.S. History

The course title and span are unchanged. The numbering is not.

- **95 standards → 94.**
- **12 era headings**, and Unit 1 now carries a second level —
  **Reconstruction · Westward Expansion · Gilded Age** — which the 2016 set did
  not have. Those are in `subcluster`; `cluster` stays the era, as in the
  2026-27 files.
- **The course now opens with Reconstruction.** US.01 summarizes
  Reconstruction's major events and the Compromise of 1877 *including the
  founding of the Ku Klux Klan and lynching*; US.02 takes the 14th and 15th
  amendments and the resistance to them (Jim Crow, disenfranchisement methods,
  Plessy); US.03 takes Pap Singleton and the Exodusters. **One 2016 standard —
  US.03 — became those three.**
- Old US.01 and US.02 are now **US.04** and **US.05**.

The old→new mapping is **the state's own**, not ours:
`history-hack-web-app/docs/standards/us-history-crosswalk-2016-to-2024.json`.

## Why the parser is written the way it is

Three readers were written for this file before one was trustworthy, and
**every one of them returned 94 standards with no gaps and no duplicates** —
which is exactly what a correct reader returns. A row count proves nothing
here. What they actually did:

- matching on line shape returned US.01's strand as `TCA` alone (`C, G, H, P,
  T,` wraps onto its own line), silently dropped `(T.C.A. § 49-6-1006)` from
  US.02, and let a clause from the next era's Overview bleed into US.10;
- splitting on measured column x-positions lost the first clause of every
  standard that shares a line with its own code;
- reading the ruled grid but taking the list from the cell's **text** put
  US.07's named elements in the wrong order, because that list is set in two
  columns and every text reader interleaves it by line. The words after
  *"including"* are a content checklist a deck is measured against, so their
  order is part of what we copied.

The checks that mean something are closure and fixtures, and each fixture is a
defect that was actually observed and watched to fail: the three standards on
p. 225 character for character, the two-column lists of US.07 and US.16 in
reading order, the Unit 1 sub-headings on the right standards, every strand
letter from the legend, and SSP.05's stem — which came back as
*"Develop historical awareness by: time, with historical empathy vs. present-
mindedness reaction"*, three wrapped bullet tails stitched onto the sentence.
