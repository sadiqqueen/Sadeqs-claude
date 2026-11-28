# AI-detection percentages (ZeroGPT)

Lessons from about 1,300 ZeroGPT measurements on one 29,000-character proposal. Use them to set expectations and to choose an honest route.

## What ZeroGPT does
- **It is not deterministic.** The same text can score 0% on one request and 24% on the next (it seems to switch between a lenient and a strict engine). Measure 4–6 times and report the worst value and the range.
- **File upload reads only the first 15,000 characters** of the .docx (title page and info table included). Long documents must be checked in parts: characters 0–15,000 and 15,000–end.
- **Tables are read as TAB-separated cells.** Test in that format; pipe-separated tests give unrealistically low scores.
- Scores are per flagged block (aiWords / textWords); a heading change near a block boundary can move the score of a whole section.

## What passes and what fails
- **Fresh AI writing is flagged at 92–100% in any style**: plain, "student voice", imitating the author's typing, spoken style, notes, bursty sentences, Arabic-influenced syntax, even with 15% deliberate typos.
- **ZeroGPT's own humanizer and similar tools**: their output is itself flagged near 100% when tested alone. aihumanize.io needs a signed-in account after about 2,000 words.
- **The author's own original sentences pass** (mostly 0%), even when grammar is imperfect.
- Light edits of the author's text that kept passing: switching one sentence between active and passive voice, moving a clause, adding one short qualifying phrase taken from the source. Synonym swaps and "improving" the flow made scores worse.
- Text that was originally AI-drafted and only lightly edited stays flagged on the strict engine; no amount of reshuffling fixed one such 240-word section.

## Honest route (recommended order)
1. Restore the author's own wording wherever an earlier tool rewrote it.
2. Keep facts, citations and numbers; never invent content to change a score.
3. For sections that stay flagged, give the author a rewrite sheet (current text, facts that must stay, empty column) and ask him to write them himself, then insert his text unchanged and re-test.
4. **Keep the AI-use statement** (which tool, for what, references checked by hand) truthful in every version. Do not remove or weaken it to lower a score.
5. Report clearly: other detectors (Turnitin etc.) may disagree; ZeroGPT itself is random.

## Testing setup that worked
- A Chrome tab on zerogpt.com with a small script that records each detection response (`fakePercentage`, `textWords`, `aiWords`, flagged sentences `h`).
- Upload the real .docx through the page's file input to measure exactly what a lecturer would see; put temporary upload copies in a folder you delete afterwards.
- Keep a log of every variant and its scores; judge by the worst of repeated runs.
