## Homework

- Level chosen: Basic
- What I did: Added one line to app/mcp_server.py, under the TODO line, to publish the second tool:
  server.tool()(tools.get_lecture_summary)
  I did not change app/mcp_agent.py or app/mcp_servers.json for this.
- Result:
  - `uv run python -m app.mcp_agent --list-tools` now shows 2 tools: glossary_search_glossary and glossary_get_lecture_summary (argument: lecture, an integer).
  - `uv run python -m app.mcp_agent --trace "What do we learn in Lecture 2?"` called:
    glossary_get_lecture_summary({'lecture': 2})
    The tool returned the Lecture 2 summary, and the model answered with the Lecture 2 topics (fine-tuning and LoRA). Model responses: 2 (one to call the tool, one to read the result and answer).
  - `uv run pytest -q`: 21 passed in 4.81s.
- Notes and questions:
  - The agent code did not change, but it found the new tool automatically. That is because the agent asks the server for its list of tools every time it starts.
  - The tool description comes from the function's docstring and type hints in tools.py, and the model chose the right tool and the right argument (lecture = 2) from that description alone.
  - With the new tool the model saw 2 tools. I wonder how the model chooses between tools when two descriptions overlap, for example a question about a term that is also a lecture topic.
  ## Homework

- Level chosen: Implementation
- What I did:
  - Wrote a new tool, make_quiz(lecture, count=3), in app/tools.py (my copy had no make_quiz from Lecture 3). It reads the numbered key points in data/lectures/NN.md and turns each into a fill-in-the-blank question with an answer.
  - Published it in app/mcp_server.py with: server.tool()(tools.make_quiz)
  - Out-of-range handling: if the lecture number has no file in data/lectures, it returns "第N回の資料はありません。クイズを作れる回: ..." and lists the lectures that exist. If count is not between 1 and 5, it returns a message asking for a number in that range.
- Result:
  - --list-tools now shows 3 tools. The new one is glossary_make_quiz, and its description and arguments (lecture, count with default 3) came from the docstring and type hints.
  - "Create a quiz for Lecture 3 with 2 questions." called glossary_make_quiz({'count': 2, 'lecture': 3}). The tool returned 2 questions with answers, and the model showed me the questions with hints.
  - "Create a quiz for Lecture 99." called glossary_make_quiz({'count': 3, 'lecture': 99}). The tool returned "第99回の資料はありません。クイズを作れる回: 1, 2, 3, 4, 6, 7…". The model read it, told me Lecture 99 does not exist, and listed the lectures I can choose from.
  - uv run pytest -q: 21 passed.
- Notes and questions:
  - The out-of-range message reaches the model as an ordinary tool return (plain text), not as a special error. The model decided by itself to apologize and rephrase it, so the wording of my message matters. Because I listed the valid lectures, the model could give me useful next options.
  - In the Lecture 3 run, the tool returned the answers (答え: ...), but the model left them out and wrote hints instead. So the model changes how the tool result is presented, and I can't control that from the tool alone.
  - I used the count argument with a default value. The model chose count=3 by itself in the Lecture 99 run, because I didn't specify it.
  - Question: if I want the model to show the answers too, should I change the tool's docstring or the agent's INSTRUCTIONS?