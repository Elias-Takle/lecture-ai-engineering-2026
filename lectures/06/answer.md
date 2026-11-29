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