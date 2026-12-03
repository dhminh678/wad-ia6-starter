# IA#6 — Tests first, code second · rubric

**CSC13008 · individual assignment · 2% of the course · 100 points**

Start from the **IA#6 — starter** zip attached to this assignment. Write the tests of the lost-and-found API in `test/` from `brief-ia6.md` — rules R1–R13 — see them fail on the starter, commit them and **tag that commit `tests`**, before any route exists. Then hand the tests to your assistant in `PROMPT.md`: it changes `src/` until they pass, without changing them.

Use your assistant, for drafting the tests too. Nothing here asks you to type code yourself. It scores what your tests catch, what the server does, and the order you did it in.

## What is scored

| # | Criterion | Points |
| :--- | :--- | :--- |
| 1 | Your tests are right — they pass on a correct server | 15 |
| 2 | Your tests catch broken servers | 25 |
| 3 | Your server follows the brief — our checks | 20 |
| 4 | Tests first, code second — the commit history | 20 |
| 5 | `PROMPT.md` — the tests handed to the assistant | 10 |
| 6 | `AI-LOG.md` | 10 |

Criteria 1–4 are marked by **running things from your zip**. Criteria 1 and 2 use **your test files as they are in the commit tagged `tests`**, with the starter's `test/helpers.js` and `test/fixtures/` copied back over yours. A change to a test after the tag does not change criteria 1 and 2; criterion 4 says how it is scored. Criteria 5 and 6, and the `AI-LOG.md` line that explains a changed test (criterion 4), are read.

## 1. Your tests are right — 15 points

We run your tests against **our server**, which follows every rule R1–R13. A test that fails there asks for something the brief does not say — the wording of a message, the order of fields, an id of a certain shape — and would fail on any correct server.

| Points | What it looks like |
| :--- | :--- |
| 14–15 | Every test passes on our server; none is skipped or `todo`; every rule R1–R13 has at least one test whose name starts with it (`R7 …`). |
| 10–13 | One test fails on our server, or one or two rules have no test named after them. |
| 5–9 | Two or three tests fail on our server, or three to five rules have no test. |
| 0–4 | More than three fail, more than five rules have no test, or the test files do not load. |

## 2. Your tests catch broken servers — 25 points

We also run your tests against **13 copies of our server**, each with one rule of R1–R13 broken the way assistants often break it. Which copies, and how each is broken, is not published: every one of them breaks a rule the brief states, so tests that check each rule — the request that succeeds, each refusal, and what is stored afterwards — catch them. A copy counts as **caught** when at least one of your tests that passes on our server fails on it.

| Points | Copies caught |
| :--- | :--- |
| 25 | 13 |
| 23 | 12 |
| 21 | 11 |
| 17 | 9–10 |
| 12 | 7–8 |
| 6 | 4–6 |
| 0 | 0–3 |

A test that fails on our server catches nothing: it fails on every copy too.

## 3. Your server follows the brief — 20 points

We start the server of your last commit with `test/helpers.js` and run our own checks against it: 28 checks, each naming the rule it tests, none testing anything R1–R13 do not say. They are not published — your tests are the yardstick you have.

| Points | What it looks like |
| :--- | :--- |
| 20 | 28 of 28 pass. |
| 16 | 26 or 27 pass. |
| 11 | 22 to 25 pass. |
| 6 | 15 to 21 pass. |
| 0–3 | Fewer than 15 pass, or the server does not start. |

A change to `src/data.js`, or to the dependencies of `package.json`, caps this criterion at **10**.

## 4. Tests first, code second — 20 points

We read `git log --reverse --name-only`, check out the tagged commit and run its tests against the starter's `src/`, and run the **starter's** `tools/tests-unchanged.mjs` on your repository.

| Points | What it looks like |
| :--- | :--- |
| 18–20 | The untouched starter is the first commit. The commit tagged `tests` changes only `test/`, and comes before the first commit that changes `src/`. At that commit **every test fails** on the starter, each with an assertion — none passes, no file crashes. After it, no file of `test/` that is in the tag changes: `tests-unchanged` prints `0 FAIL line(s)` on your last commit. A test added later is in a new file, in a commit before the code it is for. `PROMPT.md` is committed before the code it asked for, one commit per request. |
| 12–17 | One or two tests pass on the starter at the tag (a refusal test without the request that succeeds); or several requests share one commit; or a file of the tag was changed after it, in a commit of its own, and `AI-LOG.md` says which test, which rule it misread and why; or there is no tag `tests` (we then take the first commit that adds a test file). |
| 5–11 | Three or more tests pass on the starter at the tag; or the tests and the first code in one commit; or a test of the tag changed after it with no line in `AI-LOG.md` — an assistant that loosened a test to pass is the first thing this criterion looks for; or a `skip`, `only` or `todo` in any test. |
| 0–4 | The tests committed after the code, one commit with everything, or no `.git` in the zip. |

A history split or rebuilt after the work was finished does not count as one commit per part; it scores at the level for commits that mix several parts.

A change to `tools/`, `test/helpers.js` or `test/fixtures/` caps this criterion at **10**: the tool that shows your tests did not move is not yours to change.

## 5. `PROMPT.md` — 10 points

The requests you sent your assistant, word for word, one section per request.

| Points | What it looks like |
| :--- | :--- |
| 9–10 | The first request names `test/` as the specification to implement and says the tests win where anything disagrees; lists what must not be touched (`test/`, `tools/`, `src/data.js`, `package.json`, no new dependency); tells it to stop and ask when it thinks a test is wrong, not to change or skip it; says what done means (`npm test` with `fail 0`, `skipped 0`, `todo 0`, and `tests-unchanged` with `0 FAIL line(s)`). Each later request is one precise sentence or paragraph: what you ran, what you saw, the rule. |
| 5–8 | The tests are handed over, but two of those parts are missing; or a later request says "make the tests pass" or "fix the errors". |
| 1–4 | One line — `"implement brief-ia6.md"` — the brief, not the tests. |
| 0 | Missing. |

## 6. `AI-LOG.md` — 10 points

| Points | What it looks like |
| :--- | :--- |
| 9–10 | One entry per request, the draft of the tests included: the tool, the request, the result. **Changed** and **Rejected** name what the assistant got wrong and which test, command or rule caught it — a test that asked for more than the brief, a refusal test green on the starter, a change to `test/` — or say what you ran when nothing was wrong. Matches `PROMPT.md` and the history. |
| 5–8 | Honest, but *Changed/Rejected* say "none" everywhere without saying what was run, or stay vague. |
| 1–4 | One entry for everything, or clearly written after the fact. |
| 0 | Missing, or contradicted by the history. |

`Tool: none` is a valid entry, for the tests or for anything else.

## How to submit

Zip **your IA#6 folder including its hidden `.git` folder, without `node_modules/` and `uploads/`**. At the top of the folder: `test/`, `PROMPT.md`, `AI-LOG.md` and `SELF_ASSESSMENT_REPORT.md`. All written files in English. Check that the tag is in it: `git tag` prints `tests`. Name the zip after your student ID and **the total you give yourself**:

- `<StudentID>_<total>.zip`, for example `24127001_86.zip`

**Due: Thursday, December 10, 2026, 22:00.**

The zip must contain `SELF_ASSESSMENT_REPORT.md`: one row per criterion in this rubric, the marks you claim, and evidence pointing at a file, a test, a command's output or a commit — plus a short *what I did not manage*. The total in that table is the number in the file name. Template in *Course documents* on Classroom.

A wrong file name costs no marks but delays your result — the grading script matches submissions to the class list by that name.

Turn in from your `<StudentID>@student.hcmus.edu.vn` Google account.

## Honesty adjustment

Your self-assessment is compared with the mark you actually earn. The gap is `your total − the mark`, on the same 100-point scale.

| Gap | Adjustment |
| :--- | :--- |
| within ±10 | none — this is normal calibration |
| +11 to +20 | −3 |
| +21 to +30 | −6 |
| more than +30 | −10 |
| −21 or worse | −3 — read the rubric before you score yourself down |
| no `SELF_ASSESSMENT_REPORT.md` | −10, and the file-name total is ignored |

A criterion you claim with no evidence line counts as claimed-and-not-done for this comparison. The adjustment never takes a submission below 0.

## Notes

- You cannot run criteria 2 and 3 yourself: score them from what your tests check. For each rule R1–R13, ask what a server that breaks it would answer, and whether one of your tests would fail.
- Run `npm test` on the commit you tag, and `node tools/tests-unchanged.mjs` on your last commit, before you score criteria 1 and 4. The marking runs the same commands.
- You may be asked to explain any line in class — including lines your assistant wrote. Explaining *what a line does and how you checked it* is enough; nobody will ask you to write it from memory.
