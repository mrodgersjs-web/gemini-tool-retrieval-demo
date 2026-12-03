# gemini-tool-retrieval-demo

This repo has the demo agent from the Prompt Engineering video on Gemini API tool retrieval and code mode. One agent runs the same data-heavy task three ways, so you can compare how many input tokens each setup uses:

1. **All tools loaded.** All 150 tool definitions are sent on every request, and the model calls tools directly.
2. **Tool retrieval.** The tools are marked `defer_loading`, and the model uses `tool_search` to load only the definitions it asks for.
3. **Tool retrieval plus code mode.** Tool retrieval finds the tools, and the model writes a Python program that calls them inside a sandbox. Only what the program prints comes back to the model.

The repo also has the file slicing tests from the end of the video, which load one page of a PDF or one range of a spreadsheet instead of the whole file.

All data is synthetic. Northwind Robotics is a made-up company, so every answer has a known value.

## The task

> Count the open support tickets from our gold-tier customers in EMEA, broken down by priority, and post the counts to the #support-leads Slack channel.

To answer it, the agent has to join two paged APIs: 240 customers and 1,500 tickets, 100 records per page. In the first two setups those pages flow through the model's context window. With code mode they stay in the sandbox.

## Results from the video

These are single runs on Gemini 4 Hydrogen. All three posted the correct counts.

| Setup | Input tokens | Turns | API calls run | Cost at list price |
|---|---|---|---|---|
| All tools loaded | 563,592 | 6 | 34 | $0.34 |
| Tool retrieval | 325,857 | 8 | 29 | $0.18 |
| Tool retrieval + code mode | 30,249 | 5 | 43 | $0.04 |

The full logs are in `demo/runs/`. Each `.json` file holds the summary and every step of the run, and each `.calls.jsonl` file lists the API calls that ran. Your numbers will change with your model, your tools and your data.

## Set up

You need Python 3.11 or later and a Gemini API key.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then put your key in .env
```

You can also set `GEMINI_API_KEY` in your shell instead of using `.env`.

## Run the demo agent

```bash
python demo/agent.py --mode static
python demo/agent.py --mode retrieval
python demo/agent.py --mode retrieval_code
```

Each run prints every turn, the `tool_search` calls, the programs the model writes and a summary, and saves its log to `demo/runs/`. To try another model, add `--model gemini-4-neon`.

## How it works

- `bench/catalog.py` builds 150 tool definitions across 15 services (CRM, support, Slack, billing and others). `deferred()` adds one `{"type": "tool_search"}` entry and marks every tool with `"defer_loading": true`.
- `demo/mockapi.py` is the fake backend. Every tool is a Python function with the same name and arguments, so the agent loop and the sandbox call the same code.
- In code mode, the agent gets one extra tool, `run_code`, which stays loaded. The system prompt tells the model to read tool parameters with tool search but to put the calls in a program instead of calling the tools directly.
- The mock backend implements only the five tools this task needs. If the model's program calls another tool, such as `slack_list_channels`, the sandbox returns a `NameError`, and the model rewrites the program without it.
- The sandbox in `demo/agent.py` is a separate Python process with a temporary directory and a 60-second timeout. That's enough for a demo, but it isn't a security boundary. For production, run model-written code in a properly isolated environment, such as a dedicated container.

## File slicing tests

`bench/make_data.py` builds a 160-page annual report PDF with 14 charts, and a 5-tab workbook. `bench/bench_files.py` asks questions whose answers sit in one chart or one cell range, and compares sending the whole file with loading only a slice through `processing.page_options` and `processing.spreadsheet_options`.

```bash
python bench/make_data.py
python bench/bench_files.py --arms pdf_whole,pdf_toc_zoom,xlsx_whole,xlsx_slice --runs 1
```

The arm the video shows is `pdf_toc_zoom`. The model reads the contents pages as text, finds the page with the chart, and then loads only that page as an image. A text-only slice can't see a chart, so when the answer is in a figure, load that page as an image.

## Tool count tests

`bench/bench_tools.py` compares loading every tool against tool retrieval at catalog sizes of 13, 30, 80 and 150 tools, across five agent tasks. `bench/summarize.py` turns the run CSVs into median tables.

```bash
python bench/bench_tools.py --sizes 13,30,80,150 --runs 1
python bench/summarize.py bench/runs/tools_<tag>.csv
```

## Limitations

- Tool retrieval is in preview, and only on the Interactions API (`v1beta`).
- Once a tool is loaded, it stays loaded for the rest of the conversation, and you send the full tool list on every turn.
- According to Google's docs, don't defer any tool that you name in your system prompt.
- With fewer than about 20 tools that rarely change, Google's docs say loading them all up front is the better fit.

## Links

- [Gemini API docs, Tool retrieval](https://aistudio.google.com/docs/tool-retrieval)
- [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/)
- [Cloudflare, "Code Mode"](https://blog.cloudflare.com/code-mode/)
- [Anthropic, "Code execution with MCP"](https://www.anthropic.com/research/code-execution-with-mcp)

## Install on the RIG estate (Rodgers Intelligence Group)

Forked 2026-12-02 to `mrodgersjs-web/gemini-tool-retrieval-demo` (parent `PromtEngineer/gemini-tool-retrieval-demo`),
pinned at `61cf13d1a226842454b9ffe662c3e6b2f4a126df`. Vendored at `~/Developer/vendor/gemini-tool-retrieval-demo`
(`origin` = RIG fork, `upstream` = PromtEngineer).

Used as the reference implementation behind the estate's code-mode + tool-retrieval invariant
(`~/.rig/agent-doctrine/CODE_MODE_GEMINI_INVARIANT.md`). Agent surfaces installed from it:

- `/toolretrieval` - Aside command and AgentsRoom skill (`skill-library/toolretrieval`, mirrored to `~/.claude/skills/`).
- `/codemode` - the sibling command for the vendored `code-mode` repo (`mrodgersjs-web/code-mode` @ `e5fdc31`).
- Gate: `~/.rig/bin/rig-code-mode-preflight`, plus `--aside` to require the browser agent's own wiring.

The launcher `~/.local/bin/utcp` must keep two guards or the gate goes red: `cd "$HOME"` (a `.utcp_config.json`
in the spawn cwd otherwise hijacks the tool catalog) and scrubbing inherited `PYTHON*` (Aside/Homebrew's Python
env kills spawned child-Python MCP manuals, silently zeroing the catalog). Both traps were found the hard way on
2026-12-02.

Local re-measure is blocked until billing is enabled on the API key in `~/.rig/secrets/litellm-gemini.env`:
Google currently serves it on the free tier, so the large retrieval prompts return 429. Token figures in the
table above are upstream's single runs, not ours.

Measured without any model call, on our own catalog of 9 UTCP manuals / 121 tools: tool names alone cost 4,444 bytes,
every tool declaration costs 89,304 bytes (~22K estimated tokens at chars/4), and a retrieved set of six cost 11,596
bytes in the run quoted here and 7-16KB across several queries - so retrieval puts roughly 8-18% of the static payload
in front of the model. Manual-vocabulary queries rank correctly under the pinned `tag_and_description_word_match` strategy; natural
English can miss, because it scores raw word overlap with no stopword list, no length normalisation and no tags from
these servers. In practice: `list` (cheap), then `info` on the two or three tools you actually want, then one program
that calls them. Servers that require the strict MCP 2 handshake must be wrapped (`mcp2-bridge -- <server>`) or the
legacy initialize gets rejected with error -32022 and the manual silently contributes zero tools. Wrap only those:
the bridge refuses legacy-protocol servers by design, so a server negotiating `2024-11-05` belongs unwrapped, and
throwaway stderr makes that refusal look like silence. Adding manuals is nearly free - all nine boot inside the same ~31s window the single manual took.
