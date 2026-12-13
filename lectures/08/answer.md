# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：

## Exercise

### Verdicts of STEP 1-3
- **STEP 1: Pass.** Stage 0: 28 tests passed. "Changed from the baseline: none". All 3 regression cases passed all 4 rules (Citation, Search, No search error, Expected lecture). Regression pass rate 1.00 and citation rate 1.00 (baseline 1.00 ± 0.00). Instructions fingerprint: `b922c00126d0`.
- **STEP 2: Fail** (Citation and Expected-lecture rules). After deleting the citation instruction, Stage 0 still passed (28 tests passed), but it reported "Changed from the baseline: instructions". In Stage 1 all 3 cases (lec01-5steps, lec02-lora, lec03-loop) failed, so the regression pass rate and citation rate both dropped from 1.00 to 0.00. The gate stopped the change. Instructions fingerprint: `f5b3ae3f5037`.
- **STEP 3: Pass.** After `git restore app/agent.py`, the gate showed "Changed from the baseline: none" and all 3 cases passed again (pass rate 1.00, citation rate 1.00). The fingerprint was back to `b922c00126d0`.

### Why STEP 2 failed
- The only change from the baseline was `instructions` (`b922c00126d0` → `f5b3ae3f5037`). The model (`gemini-3.5-flash-lite`), the eval set (`lec08_regression.jsonl` v1) and the search setup were unchanged.
- The Search rule and the No search error rule still passed in all 3 cases, and the search error rate stayed at 0.00. In the STEP 1 trace, the `search_materials` span returned `lecture` and `page` for each result (for example, lecture 3, pages 12, 10 and 14). So the search side was working and gave the agent page numbers.
- Only the Citation and Expected-lecture rules failed. The answers began with text like "According to the Lecture 1 materials..." but no longer cited "Lecture N · PDF p.N". This means the evidence was available but the answer did not cite it, so the cause was on the answer side: deleting the citation line from `INSTRUCTIONS`.
- The tests passed because they use a fake model (TestModel) that returns fixed responses, so they cannot see that citations disappeared. Only Stage 1, which calls the real model and checks the answers with rules, caught it.
- Other numbers stayed about the same: model responses per question 2.33 and mean time about 2.6 s. So this was a quality drop with no change in cost or speed, which is why it is easy to miss without a gate.

### What I noticed
- A change can pass all tests and still lower quality. The gate's Stage 1 caught it, and Stage 0 only flagged "instructions changed".
- Because the run records `instructions_sha`, I could compare the runs and point to the exact cause.
- Reverting restored the baseline result, which shows the failure came from that one line.

## Homework

I completed all three levels: Basic, Implementation and Advanced.

---

### Basic: run the same gate with a backup model

**What I did**
Ran the gate 3 times with only the model changed (no code change):
`AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name backup-model`

The gate showed "Changed from the baseline: model", so the model was the only difference
(instructions stayed `b922c00126d0`, eval set v1). Stage 0: 28 tests passed.

**Result** (3 repeats x 3 cases = 9 answers)

| Value | Baseline / STEP 1 (gemini-3.5-flash-lite) | Backup (gemini-3.1-flash-lite) |
|---|---|---|
| Regression pass rate | 1.00 ± 0.00 | 1.00 ± 0.00 |
| Citation rate | 1.00 ± 0.00 | 1.00 ± 0.00 |
| Search error rate | 0.00 | 0.00 |
| Model responses per question | 2.33 | 2.00 |
| Time per question, mean | 2.6 s | 3.5 s |
| Time per question, median | 3.11 s (STEP 1 run) | 3.2 s |
| Time per question, max | 3.12 s (STEP 1 run) | 5.1 s |

All 9 answers passed all 4 rules. In repeat 3 the gate hit the rate limit twice and
waited 30 seconds each time before continuing.

**Decision: it can serve as a fallback during an outage.**
- Quality held: pass rate and citation rate were 1.00 in all 3 repeats, with no spread,
  and it needed fewer model responses (2.00 vs 2.33).
- The cost is speed: the mean was about 35% slower (3.5 s vs 2.6 s) and the slowest answer
  took 5.1 s vs about 3.1 s. This is acceptable for a learning-support agent but not for
  something that needs very fast replies.
- Limits of this check: only 3 regression cases and rule-based judging, so it checks that
  the answer has the right form (citations, search) but not that the content is correct.
  Before relying on it, run the full evaluation set (Stage 2) with LLM grading on it.
  The lecture also notes that this model is the fallback under heavy load and is retired
  no earlier than 2027-05-07, so it should be re-evaluated before then.

**What I noticed**
Same instructions and same eval set, so the only change was the model, and the gate
recorded it as a run I can compare. Also, 9 answers is a small sample, and the rate limit
shows that repeated runs on the free quota need budgeting.

---

### Implementation: add one rule to the gate

**What I did**
In `app/gate.py`, inside `check_answer`:
1. At the TODO, extracted every (lecture, page) pair from citations like
   「第N回・PDF p.A, p.B」 into `cited_pages`, using a regex that handles several pages.
2. Added the rule `"cited_pages": all(c in retrieved for c in cited_pages)`, which passes
   only if every cited page is among the pages the search returned.
3. Added `"cited_pages": "引用ページ"` to `CHECK_NAMES` so it shows in the output.

**Result**
- `第2回・PDF p.52` with retrieved `{(2, 52)}` gave `cited_pages: True`.
- `第2回・PDF p.99` with retrieved `{(2, 52)}` gave `cited_pages: False`.
  The other four rules stayed True.
- Extra test: `第3回・PDF p.10, p.12` with retrieved `{(3, 10)}` gave `False`, because
  p.12 was cited but not retrieved. So multi-page citations are checked page by page.
- Gate run (`--name new-rule`): 28 tests passed, and all 3 regression cases passed with
  `引用ページ ✓` (pass rate 1.00, citation rate 1.00). It reported
  "Changed from the baseline: none", because editing the gate does not change what
  determines the answers.

**What I noticed**
The rule catches an agent citing a page the search never returned, which is a sign of an
invented citation. It checks only that the page was retrieved, not that the page supports
the claim, so content correctness still needs LLM grading (Lecture 4). Also, it matches
the Japanese citation format used in this repo, so the regex must change if the
citation format changes.

---

### Advanced: run the gate on every PR with GitHub Actions

**What I did**
1. On GitHub I created `.github/workflows/gate.yml` on the `lec08` branch (copied from
   `lectures/08/gate.yml`), then ran `git pull` in the Codespace.
2. Enabled Actions and added `GEMINI_API_KEY` as a repository secret (separate from the
   Codespaces secret).
3. Created branch `lec08-gate-test`, deleted the citation line from `app/agent.py`,
   committed (`e797496`) and pushed it, and opened PR #9.
4. Checked the result on the PR page and in the Actions log, then ran
   `git revert --no-edit HEAD` (commit `5aa0bab`), pushed, and checked the result again.
5. Closed the PR without merging.

**Result**
- **Bad change (✗):** the check turned red ✗ and the job ended with exit code 1.
  Stage 0 (tests, no API key) passed with 28 tests and noted that the instructions changed
  (fingerprint `f5b3ae3f5037`). Stage 1 failed: all 3 regression cases failed the citation and
  expected-lecture rules (出典 ✗, 根拠の回 ✗), giving a pass rate of 0.00 and a citation
  rate of 0.00 against a baseline of 1.00. The search rules still passed (検索 ✓,
  検索エラーなし ✓), so the search worked and the answers just stopped citing pages.
- **After the revert (✓):** the check turned green ✓. Stage 1 took 1m 16s because it really
  called the model, and the gate passed, so the change was no longer stopped. The step
  "notice for a missing API key" was skipped, which shows the secret was found.
- **First attempt, before the secret:** both runs were green ✓ in about 15-18 s, because
  only Stage 0 ran. The bad change passed. After I added `GEMINI_API_KEY` and re-ran, the same
  change failed in Stage 1.

**How to stop people rewriting the gate**
The gate only protects quality if the author of a change cannot weaken it. A change could
pass by lowering thresholds, deleting regression cases, or editing the workflow itself.
- **Branch protection** on `main` (and `lec08`): require the gate check to pass before merge,
  require a pull request with an approving review, and block direct pushes (including for admins).
- **CODEOWNERS**: list the gate files (`app/gate.py`, `data/eval/*`, `.github/workflows/`,
  and the thresholds in `lec08_gate.json`) with a human owner, and turn on "Require review from
  Code Owners", so any change to them needs human approval even if a coding agent wrote it.
- **Tests that check the gate**: for example a test that fails if the number of regression
  cases or a threshold goes down.

**What I noticed**
- The first green run was a false sense of safety: Stage 0 uses a fake model, so it cannot see
  missing citations. Without the secret the gate looked healthy but was only partly running.
  A green check is only meaningful if you know which stages actually ran.
- Once Stage 1 ran, the same change that the tests allowed was stopped automatically on the PR
  page, so quality no longer depends on someone remembering to run the gate by hand.
- Stage 1 costs time and API quota (1m 16s here vs 8 s for Stage 0), which is why the lecture
  splits the gate into cheap and expensive stages.