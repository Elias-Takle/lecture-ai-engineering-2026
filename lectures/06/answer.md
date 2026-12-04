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

  # Lecture 6 Answer

## Exercise

- STEP 1 tool name: glossary_search_glossary
- STEP 2 [tool call]:
  - glossary_search_glossary({'query': '3 levels'})
  - glossary_search_glossary({'query': 'レベル'})
- STEP 3 [tool call]: fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 [tool call]: aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning'})
- Notes and questions:
  - In STEP 2, the first search for "3 levels" found nothing in the glossary. The model rephrased it to "レベル" (Japanese for "level") and called the tool again, so "model responses" was 3 instead of 2.
  - MCP tool names are the server name + "_" + the tool name. The AWS tools look like aws_aws___search_documentation because the server name (aws) comes first and the tool's own name also starts with aws___.
  - Adding the aws server increased the tools visible to the model from 2 to 7. More tools means more descriptions sent to the model, so I wonder whether the input token count goes up.
  - The glossary and fetch servers run inside my Codespace, but aws is connected by URL, so the content of my question is sent to AWS.

## Homework

- Level chosen: Advanced
- What I did:
  - Chose VS Code (my Codespace runs VS Code) and read its official documentation on how MCP servers are configured. I compared it with app/mcp_servers.json from the exercise.
  - Date checked: 2026-11-29
  - Documentation referred to:
    - https://code.visualstudio.com/docs/agent-customization/mcp-servers
    - https://code.visualstudio.com/docs/agents/reference/mcp-configuration
- Result:

| Point | app/mcp_servers.json (exercise) | VS Code |
|---|---|---|
| Where to write it | One file in the project (app/mcp_servers.json) | .vscode/mcp.json in the workspace, a user-profile mcp.json (command "MCP: Open User Configuration"), or the portable files: .mcp.json at the workspace root and ~/.copilot/mcp-config.json |
| Top-level key | "mcpServers" | "servers" in the VS Code format; "mcpServers" in the portable format |
| Server started by command (counterpart of "command") | "command": "uv" / "uvx" with "args"; no type field | "type": "stdio" with "command" and "args" (e.g. npx with @playwright/mcp) |
| Server connected by URL (counterpart of "url") | "url": "https://..."; no type field | "type": "http" (or "sse") plus the server address; VS Code tries HTTP Stream first and falls back to SSE |
| Scope | That one project only | Workspace files apply to that workspace; the user-profile file applies to all workspaces |
| Extras | Nothing beyond command/args/url | Input variables (${input:...}) work only in the VS Code format, not in the portable files |

  Summary: my file is almost the same as VS Code's portable format (same "mcpServers" key). The main difference is that mine tells command servers from URL servers by whether the entry has "command" or "url", while VS Code's own format states the kind explicitly with "type" and uses "servers" as the top-level key.

- Notes and questions:
  - The documentation is changing: one page recommends the portable files and lists .vscode/mcp.json as deprecated, while other pages still describe it as the main file. This is why the date and URLs matter.
  - Both VS Code and the lecture warn about trust: add servers only from trusted sources and review the publisher and configuration before starting one. This matches the lecture's supplement on checking an external server before adding it.
  - Scope is a real difference: my file works for one project, but VS Code can keep servers in a user profile that works in every workspace.
  - Question: if the same server name is defined at both workspace level and user level, which one does VS Code use?