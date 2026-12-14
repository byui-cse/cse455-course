---
title: Mini Lesson: Model Context Protocol
body-class: index-page
---
## Model Context Protocol

> Model Context Protocol (MCP), a new standard for connecting AI assistants to the systems where data lives, including content repositories, business tools, and development environments.

![MCP Infographic]({{URLROOT}}/shared/img/mcp.webp)

## MCP Architecture

- **MCP Hosts**: Applications such as Claude Desktop, an IDE, or this lab’s Python application that use MCP to access tools and data
- **MCP Clients**: Components that communicate with an MCP server on behalf of a host
- **MCP Servers**: Lightweight programs that each expose specific capabilities through the standardized Model Context Protocol (tools, resources, prompts)
- **Local Data Sources**: Your computer's files, databases, and services that MCP servers can securely access
- **Remote Services**: External systems available over the internet (e.g., through APIs) that MCP servers can connect to

## Lab: Build an MCP Campus Resource Finder

## Goal

Build a local assistant that can find BYU-Idaho student services and City of Rexburg information. You will inspect two source-linked directories, use the Python MCP SDK v2 to connect a client and server, observe protocol negotiation, and let a local Ollama model choose which tool to call. No API key is needed.

The directories are teaching snapshots compiled from official BYU-Idaho and City of Rexburg pages. Contact information, policies, eligibility, locations, and hours can change. Each entry links to its source; check the official page before relying on details.

## What you will see

<!-- Mermaid source retained for future editing:
```mermaid
sequenceDiagram
  actor U as Student
  participant C as Python client
  participant L as Local Ollama model
  participant S as Local MCP server
  participant D1 as Campus resources
  participant D2 as Rexburg information
  C->>S: server/discover over stdio
  S-->>C: Supported protocol versions and capabilities
  C->>S: tools/list
  S-->>C: Tool names, descriptions, and input schemas
  U->>C: Student question
  C->>L: Prompt and two tool definitions
  L->>C: Choose a tool and return arguments
  C->>S: MCP tool call over stdio
  alt Campus tool selected
    S->>D1: Search campus resources
    D1->>S: Matching entries
  else Rexburg tool selected
    S->>D2: Search Rexburg information
    D2->>S: Matching entries
  end
  S->>C: Tool result
  C->>L: Tool result and conversation
  L->>C: Answer with official link
  C->>U: Final answer
```
-->

![MCP tool-call sequence after discovery](sequence-diagram-mcp.png)

The MCP server and client use **stdio**. The client starts the server as a child process and exchanges protocol messages over its input and output streams. Before the shown tool-call sequence, the client negotiates a protocol version with `server/discover` and requests tool definitions with `tools/list`. Ollama runs in Docker and decides whether a tool is useful for a question.

!!! note "Another transport option"

    For remote deployments, MCP uses [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/index). The 2026-07-28 revision removes protocol sessions. Older clients can still use the legacy handshake and session model with a compatible server. Stdio fits this lab because the client launches the server locally.

## Files

| File | Purpose |
| --- | --- |
| `campus_resources.json` | Small directory of official campus services and source links |
| `rexburg_information.json` | Short, source-linked snapshot of City of Rexburg utilities and parking pages |
| `server.py` | MCP server with `search_campus_resources` and `search_rexburg_information` tools |
| `client.py` | MCP client, local model call, and tool-call routing loop |
| `compose.yaml` | Local Ollama container and persistent model volume |
| `compose.gpu.yaml` | Optional NVIDIA GPU access for the Ollama container |
| `requirements.txt` | Python dependencies |

## Set up

Install Python 3.11 or newer and Docker Desktop (Windows or macOS) or Docker Engine (Linux). Complete the [Contextual Retrieval lab](rag.html) first. From that lab’s folder, run `docker compose down` to free port `11435` and keep the downloaded models. CPU inference works but may be slow.

[Download mcp-campus-resources-lab.zip](../course/data/mcp-campus-resources-lab.zip)

Extract the ZIP and open a terminal in the folder containing `client.py` and `compose.yaml`.

This lab reuses the Docker image `ollama/ollama:0.12.11`, the volume `cse455-ollama-models`, and the language model `qwen3:1.7b` from the Contextual Retrieval lab. Compose may report that the shared volume was created by the earlier project. The `ollama pull` command below reuses the existing model files. If you run this lab on its own, the same command downloads the roughly 1.4 GB model.

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
docker compose up -d
docker compose exec ollama ollama pull qwen3:1.7b
```

If PowerShell blocks environment activation, skip that line and use `.\.venv\Scripts\python.exe` in place of `python` in the remaining Python commands, including the dependency install.

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
docker compose up -d
docker compose exec ollama ollama pull qwen3:1.7b
```

The container publishes Ollama only on `127.0.0.1:11435`; the Python client uses that same address. Both downloadable labs use this port and the shared model volume. Run only one lab's Ollama container at a time. Docker reuses the same Ollama image, while the shared volume keeps each lab's downloaded models available. Avoid `docker compose down -v`: it deletes the shared model volume, so both labs will need to download their models again.

To stop Ollama after working, run `docker compose down` from the lab folder. This stops and removes that lab's container while keeping the shared models on the machine. Start the other lab when you are ready to switch.

Confirm that the model is available:

```bash
docker compose exec ollama ollama list
```

### Optional: use an NVIDIA GPU

The default setup works on a CPU. If Docker can access a supported NVIDIA GPU, combine the base Compose file with `compose.gpu.yaml` to let Ollama use it. On Windows, Docker Desktop must use its WSL 2 backend, and the NVIDIA driver must support WSL 2 GPU access. On Linux, configure the NVIDIA Container Toolkit for Docker. See [Docker Desktop GPU prerequisites](https://docs.docker.com/desktop/features/gpu/) and [Ollama's Docker instructions](https://docs.ollama.com/docker). This override requests NVIDIA GPUs; it does not configure other GPU types.

After the default setup above, run:

```bash
docker compose -f compose.yaml -f compose.gpu.yaml up -d --wait
```

Compose may recreate the Ollama container to apply the GPU setting. The named model volume is retained. Both CPU and GPU modes use the same local address and port. To switch back to CPU mode, run `docker compose up -d`. When starting Ollama manually after selecting GPU mode, include both files in the command each time; starting with only `compose.yaml` can recreate it without GPU access.

To check whether Ollama is using the GPU, load the model and inspect its processor allocation while it is still loaded:

```bash
docker compose -f compose.yaml -f compose.gpu.yaml exec ollama ollama run qwen3:1.7b "Say hello in one sentence."
docker compose -f compose.yaml -f compose.gpu.yaml exec ollama ollama ps
```

The `PROCESSOR` column shows the CPU/GPU allocation. An empty list means no model is loaded; run the first command again. If Compose reports that it cannot select an NVIDIA device driver, check the Docker and NVIDIA prerequisites or continue using the CPU setup.

## Walkthrough

### 1. Inspect the resource data

Open `campus_resources.json`. Each record includes a name, category, description, searchable keywords, contact details, and an official source URL. The search tool returns these records so the model can answer from the directory instead of inventing campus details.

Try tracing a few example questions to entries in the JSON:

- “Where can I get help understanding my calculus homework?”
- “My laptop cannot connect to campus Wi-Fi. Who can help?”
- “I want to change my major. Who should I talk to?”
- “Where can I find a transcript?”

The directory intentionally omits a definitive schedule for services whose hours change. The assistant links to official pages for current details.

### 2. Read the MCP server and tools

In `server.py`, `MCPServer` creates a server. The `@mcp.tool()` decorator exposes both `search_campus_resources` and `search_rexburg_information` to MCP clients. Their Python type hints become the tool input schemas, and their docstrings explain what each tool does and what its arguments mean.

Each function loads its local JSON file, scores keyword overlap, and returns the best matches as JSON text. The functions are ordinary Python; MCP provides the standard way for a client to discover and call them. At the bottom, `mcp.run(transport="stdio")` starts the server using stdin and stdout.

In this lab, “campus resources” means the services in the directory. The server exposes search tools. An MCP resource would expose content that a client can read by URI. [Python SDK resources](https://py.sdk.modelcontextprotocol.io/servers/resources/)

### 3. Follow tool discovery in the client

In `client.py`, find `main()`:

1. `StdioServerParameters` tells the client how to run `server.py`.
2. Entering `async with Client(...)` starts the subprocess. The client sends `server/discover` to negotiate a protocol version and learn the server’s capabilities. With an older server it can fall back to the `initialize` handshake.
3. `client.list_tools()` sends `tools/list` to get the available tool names, descriptions, and input schemas.
4. `tool_specs()` converts those tool definitions into the format Ollama's chat API accepts.

Run a direct check of both tools over stdio. This command can run before Ollama is ready.

```bash
python client.py --check
```

Record the reported protocol version, expected to be `2026-07-28`, and the two discovered tool names. The check should return Academic Success and Tutoring and City Utilities and Billing, each with its official URL.

To compare with the older handshake against the same server, run `python client.py --check --legacy`. Compare the reported protocol version and the tool results. [Python SDK protocol versions](https://py.sdk.modelcontextprotocol.io/protocol-versions/)

Notice that the client does not hard-code the search tool's parameter schema. It reads it from the MCP server. A different model host could use the same server and tool definition with an adapter for that host's tool format.

### 4. Follow a model-selected tool call

Run the client:

```bash
python client.py --show-results
```

Ask one question from each group and watch which tool the model selects:

- **Campus:** “Where can I get help understanding my calculus homework?”
- **Rexburg:** “How do I get a parking permit for streets near campus?”
- **Rexburg:** “How can I pay my water bill?”

The terminal prints `[MCP call]` with the selected tool name and arguments. In `ask()`:

1. The client sends the question and discovered tool definitions to Ollama with `tool_choice` left to the model.
2. If Ollama returns a tool call, the client reads its name and arguments.
3. `client.call_tool(...)` sends that request to the MCP server. With `--show-results`, the client prints the tool output before passing it to Ollama.
4. The client adds the tool result to the conversation and asks Ollama to produce the student-facing answer.

Try “Tell me a joke” too. The model may answer without calling either search tool. This makes the tool-choice step visible: the model receives two available capabilities, then decides which one fits the request—or whether neither is needed.

### 5. Trace the data and inspect the answer

In the parking answer, check whether any reported hours refer to the Police Department office or to when a parking restriction applies. Compare each claim against the record and its official source.

Ask: “I need help with stress and anxiety. What campus resource can I contact?” Check the printed MCP call, arguments, returned JSON, and final answer. Does the answer link to the Counseling Center? Did it avoid claiming a current appointment slot or unsupported eligibility?

Now try “Does BYU-Idaho have an observatory? Search the campus directory for observatory.” Check the actual tool query and result. If the tool returns no matches, look for an answer that says the directory has no match. The client system prompt gives a general BYU-Idaho support contact for missing campus services.

The dataset contains health and counseling links for navigation. The assistant is not a medical or crisis service: the prompt directs emergencies to 911 and after-hours mental health crises to call or text 988.

### Optional: Try a tool that asks you a follow-up question

```bash
python client.py --parking-demo
```

The client directly calls `find_parking_source`. Choose `campus` when the server asks where you plan to park, then run the demo again and choose `city`. Compare the two official links. This exercise runs without Ollama.

In `server.py`, a `Resolve` function returns an `Elicit` question. The server replies with `input_required`. The client calls `handle_parking_question` and retries the tool call with your answer. [Python SDK multi-round-trip requests](https://py.sdk.modelcontextprotocol.io/handlers/multi-round-trip/)

## Build on the example

The Rexburg data is a compact snapshot, not a live connection to the city website. Its two entries summarize the [City Utilities & Billing page](https://www.rexburg.org/o/cor/page/city-utilities) and the [Rexburg Parking page](https://www.rexburg.org/o/police/page/parking). Policies and contact information can change; check the original page before relying on details.

Pick one small change and make it, then restart the client:

- Add another official BYU-Idaho resource to `campus_resources.json`, including its source URL and useful search keywords.
- Add another Rexburg city topic to `rexburg_information.json`, then see whether `search_rexburg_information` can find it without changes to the client.
- Improve ranking so an exact phrase match in a service name ranks above a broad keyword match.
- Add another MCP tool, such as `list_resource_categories`, and inspect how the client discovers it.
- Change the client prompt so the assistant asks a brief follow-up question when the student's need is too vague to search well.

For each change, ask a test question, inspect the tool output, and check it against its source page.

As an optional exercise, write an Agent Skill that explains how to choose a directory, verify the result, and cite the official page. A skills-capable host can load a local `SKILL.md` and follow its instructions with available tools, such as a browser or this lab’s MCP search tools. This lab’s Python client would need a skill loader to activate it automatically. [Agent Skills specification](https://agentskills.io/specification)

The MCP Skills extension lets a server publish that same skill to hosts that support the extension. Local skills can be used independently of MCP. [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/)

## What to submit

1. A brief description of the change you made and the file or function you changed.
2. The question you used to exercise it, the MCP tool name and arguments shown in the terminal, and the assistant's answer.
3. The matching source entry or official page, with a short explanation of whether the answer is supported by that evidence. If you added a new directory entry, include its source URL.
4. The negotiated protocol version and two discovered tool names from the direct check, plus one observation about tool discovery or tool choice.
5. In your own words, what did this activity teach you about what an MCP server provides and how a client uses its tools?

## Troubleshooting and cleanup

- **Connection refused:** Check `docker compose ps`, then start the container with `docker compose up -d`.
- **Model not found:** Run `docker compose exec ollama ollama pull qwen3:1.7b`.
- **Slow answers:** The first prompt can be slower while the model loads. CPU generation can be slow; give the command time to finish.
- **Server messages corrupt the protocol:** MCP stdio uses stdout for protocol messages. Keep debug `print()` calls out of `server.py`; write diagnostics to stderr instead.
- **Resource details look stale:** Follow the entry's `source_url` and refresh the JSON from the official page.

Stop the container with `docker compose down`; the model remains available to both labs. Avoid `docker compose down -v` unless you want to delete the shared Ollama models and download them again for both labs.

## Source pages used for the sample directory

- [Career and Academic Advising](https://www.byui.edu/advising/)
- [Academic Success and Tutoring](https://www.byui.edu/academic-success-and-tutoring/)
- [Walk-Up IT Help Desk](https://td.byui.edu/TDClient/79/ITHelpCenter/KB/Article/13523/The-Walk-Up-IT-Help-Desk)
- [Financial Aid](https://www.byui.edu/financialaid/)
- [Student Health Center services](https://www.byui.edu/health-center/services)
- [Counseling Center](https://www.byui.edu/counseling-center/)
- [Disability Services contact information](https://www.byui.edu/legal/ada)
- [David O. McKay Library](https://library.byui.edu/)
- [Student Records](https://www.byui.edu/student-records/)
- [Campus resources directory](https://www.byui.edu/mentoring/campus-resources)
- [BYU-Idaho office hours](https://www.byui.edu/contact-us/hours)
- [City Utilities & Billing](https://www.rexburg.org/o/cor/page/city-utilities)
- [Rexburg Parking](https://www.rexburg.org/o/police/page/parking)

The source pages were reviewed on **November 19, 2026**. This activity is a learning example, not an official BYU-Idaho or City of Rexburg directory.
