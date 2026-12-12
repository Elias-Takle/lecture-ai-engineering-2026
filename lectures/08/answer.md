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
