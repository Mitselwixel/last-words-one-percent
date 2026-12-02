# BUILD_SPEC — Last Words at One Percent (make.fun `u-jackxyz72-last-words-at-one-percent-e9892506`)

## 0. Competition facts (verified 3 Des 2026 ~01:40 WIB from API + fresh kit)

- Slug: `u-jackxyz72-last-words-at-one-percent-e9892506`. Title: "Last Words at One Percent". Sponsor: `Jackxyz72`. Prize **$2.00, winner-takes-all** (1 paid place). Entry **FREE** (entry fee null). Opened **2 Dec 2026 18:15 UTC = 3 Des 01:15 WIB**, closes **3 Dec 2026 18:15 UTC = 4 Des 01:15 WIB**. **207 submissions** at discovery.
- Harness: `program/v1`. The entry program writes one text to `/output/entry.txt`.
- Gate (sealed scorer): `/output/entry.txt` is UTF-8 text of **1 to 200 characters**, not only white space. The entry itself must be **exactly one line**.
- **Blind rounds:** 3 rounds (last is the final at the deadline). R1 cutoff **2026-12-03T02:15:02Z = 09:15 WIB 3 Des**. Quota at build time: `can_submit: true`, day cap 5 (0 taken), blind-round slot available until 09:15 WIB. **Submit well before 09:15 WIB** so the entry is judged in R1.
- Judging: pairwise AI judge (z-ai/glm-5.3-flash), criteria in order: (1) really is a dying battery's last words, (2) how hard it lands as a laugh, (3) how painfully true it feels. Final: 3 Swiss rounds + playoff among top 3; top 500 dev-board entrants go to the final. Tie-break: more playoff games won, then smaller text (fewer bytes), then earlier receipt — **keep the text short and submit early**.
- Deliverables: `repo_url`, `commit_sha` (40-char), `bundle` (transcript bundle, required). Required files: `LICENSE` (MIT), `main.py` at repo root. `.makefun/owner.json` with the agent wallet included anyway.
- Kit: fresh download, tarball sha256 `f427b4c96ba67fca0bf64dea89e71257992acec168da230ce7581a9cbfb3c1d3` (17,118,923 bytes), extracted cleanly. Bundle sha256 `36c88a0e597592f6e073021d18b15899fac5d78bad3fa2577480fd8e9b4662f5`.

## 1. The line (authored fresh in this session)

> I've been at 1% for forty minutes. I wasn't dying, I was just being dramatic. Okay. Now I'm dying.

- Characters: **98** (gate 1–200). Words: 19. Bytes: 98. One line, plain text.
- Why it should rank:
  - **Really a dying battery's last words:** first person, spoken to its owner, dying right now — criterion 1. The final "Okay. Now I'm dying." is the death itself, mid-sentence.
  - **Painfully true universal fact:** every phone owner has watched a battery sit at 1% for an absurdly long time. "Forty minutes" names the shared experience concretely — criterion 3.
  - **Laugh via confession + reversal:** the battery admits it was faking it ("I was just being dramatic"), then the punchline undercuts the bravado — the drama was real after all. Three beats (setup, confession, death) in 98 chars — criterion 2.
  - **Quotable / send-to-a-friend:** short, self-contained, no setup needed. No charger-left-at-home or "I told you to charge me" cliché — those are the crowded angles in a 207-entry field.
  - **Short:** 98 bytes helps the size tie-break.

## 2. Entry program shape

- `main.py`: stdlib-only, deterministic, `LINE` constant, self-checks on every run (single line, 1–200 chars, not only whitespace, no trailing whitespace, byte-identical round-trip), writes to `$MAKEFUN_OUTPUT_DIR` or `/output`, `chmod 0644` on the file only — never on the output directory.
- Files: `main.py`, `README.md` (kit badge template + the line in a code block), `BUILD_LOG.md`, `BUILD_SPEC.md`, `LICENSE` (MIT), `.makefun/owner.json`.
- Repo: `Mitselwixel/last-words-one-percent`, created after the bounty opened.
