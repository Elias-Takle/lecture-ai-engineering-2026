# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン / Codespaces） / Quri（quri.omnicamp.us）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

- 原因がありそうなところ（一言）：
- 失敗の分類と件数：

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：
- 比べた質問：
- 変更前の回答（要点）とトレースの `prompt=`：
- 変更後の回答（要点）とトレースの `prompt=`：
- 違い（変わらなかった場合も、そのまま書く）：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
# Lecture 9 Answers

## Environment

- Environment: open-quri (Codespaces)
- Model: gemini-3.5-flash-lite (some requests failed with 503 "high demand")

## Questions and judgments

○ = correct, △ = partly correct, × = wrong

| # | Question | Judgment | Note |
|---|---|---|---|
| 1 | How do I create the lec08 branch in the Lecture 8 exercise? | ○ | Correct commands, including the lec08-start option. Trace: Lecture 8 chunks returned, grounded, 1 citation. |
| 2 | Is Lecture 7 homework complete if I do only one level? | × | Said the materials have no such information and used general knowledge. Correct: do the 4 levels in order and submit as far as you got. |
| 3 | Which MLflow version does the Lecture 8 exercise use? | ○ | 3.18.0. Trace: grounded, 1 citation. |
| 4 | Which command runs the tests in Lecture 1? | △ | Command `uv run pytest -q` is right, but it was explained from Lectures 3 and 6, not Lecture 1. |
| 5 | How many homework levels must I complete for Lecture 5? | ○ | Any one of three. It described this as the usual rule for the course, which does not hold for Lecture 7. |
| 6 | Which option shows the agent's tool calls in Lecture 3? | △ | Mentions `--trace`, but the explanation is confusing and the option is buried. |
| 7 | How do I list the MCP agent's tools in Lecture 6? | ○ | `uv run python -m app.mcp_agent --list-tools` |
| 8 | How do I run the Tree search in the Lecture 5 exercise? | × | Generic advice about tree search. Correct: `uv run python -m app.agent --tree --trace "$AIE_QUESTION"` |
| 9 | How do I create lec08 starting from lec08-start? | ○ | Correct fetch, switch and sync commands. |
| 10 | What if the lec08 branch already exists? | ○ | `git switch lec08` |

Result: ○ 6, △ 2, × 2

## Failure categories

| Category | Count | Questions |
|---|---|---|
| Needed lecture content apparently not retrieved | 3 | 2, 4, 8 |
| Confusing explanation | 1 | 6 |

- Likely cause (not confirmed): retrieval does not separate lectures well, so the needed chunk may be missing from the top 5. I did not check the traces for questions 2, 4 and 8.

## Change and before/after comparison

- One change: added this sentence to `_ANSWER_RULES`: "Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement."
- Question compared: #1
- Before (`prompt=e8bc154203bc`, two runs): correct branch commands for both starting situations, plus the MLflow check. 752 and 902 characters, 6.2 s and 6.9 s, 6,438 input tokens, 402 and 456 output tokens.
- After (`prompt=657aa0594389`, one run): the same commands. 666 characters, 6.5 s, 6,537 input tokens, 369 output tokens.
- Difference: no supplement label appeared and the content did not meaningfully change. The commands are in the Lecture 8 materials, so there was nothing to label. The shorter answer is within what one run can vary, so I do not credit it to the change.

## Homework

- Level: Basic
- Results: 10 questions; 6 correct, 2 partly correct, 2 wrong.
- Observations: Questions about Lecture 8 commands were answered well. The weaker answers were about other lectures. A prompt sentence about labelling additions cannot be tested on a question whose answer is fully in the materials.