# AI Sticky Notes (MCP Server)

A small [Model Context Protocol](https://modelcontextprotocol.io) server built with Python. It lets Claude Desktop save notes to a local text file through a tool call, so you can say "add a note: finish React hooks tutorial" in chat and have it stored on your machine.

## Features

- `add_note` tool: appends a note to `notes.txt`, one note per line
- Runs locally over stdio, with no network or API keys involved
- Creates `notes.txt` automatically on first use

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/) package manager
- Node.js (only needed for the MCP Inspector)
- Claude Desktop (to use the server from chat)

## Setup

```powershell
# 1. Install uv (Windows PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 2. Go to the project folder
cd "C:\Users\soura\MCP Server"

# 3. Install dependencies
uv add "mcp[cli]"
```

Close and reopen your terminal after installing `uv` so it is picked up on PATH.

## Project structure

```
MCP Server/
├── main.py          # MCP server and tools
├── notes.txt        # created automatically when you add your first note
├── pyproject.toml   # project config managed by uv
└── README.md
```

## Run and test locally

Use the MCP Inspector to test the server before connecting it to Claude Desktop:

```powershell
uv run mcp dev main.py
```

A browser tab opens. Go to **Tools → List Tools**, select `add_note`, enter a message, and click **Run Tool**. A `notes.txt` file should appear in the project folder.

Press `Ctrl+C` in the terminal to stop the Inspector.

## Connect to Claude Desktop

Open the config file from **Settings → Developer → Edit Config**, and add `mcpServers` as a top-level entry. Do not put it inside `"preferences"`:

```json
{
  "mcpServers": {
    "ai-sticky-notes": {
      "command": "C:\\Users\\soura\\.local\\bin\\uv.exe",
      "args": [
        "--directory",
        "C:\\Users\\soura\\MCP Server",
        "run",
        "main.py"
      ]
    }
  }
}
```

Notes on the config:

- Use double backslashes in Windows paths, or the JSON breaks.
- If the file already has content, add a comma after the previous entry.
- Using the full path to `uv.exe` avoids PATH problems, since Claude Desktop does not always inherit your terminal's PATH. Find yours with `where.exe uv`.

Then fully quit Claude Desktop from the system tray (not just close the window) and reopen it. Check **Settings → Developer**, where the server should show as running.

## Usage

In a new Claude Desktop chat, try:

```
Add a note: finish React hooks tutorial
```

Claude asks for permission to run `add_note`. Click **Allow**, and the note is appended to `notes.txt`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `uv` is not recognized | Install uv, then open a new terminal |
| `No module named 'mcp.server.fastmcp'` | You are on mcp 2.x. Use `from mcp.server.mcpserver import MCPServer` instead of `FastMCP` |
| Server disconnects right after `initialize` | `main.py` is missing `mcp.run(transport="stdio")` at the bottom, or it crashes on startup. Run `uv run main.py` to see the traceback |
| Server breaks after adding `print()` | stdout is used by the protocol. Print to stderr: `print("...", file=sys.stderr)` |
| `mcp install` says "Claude app not found" | Edit the config file manually as shown above |
| Notes saved in the wrong folder | `main.py` uses an absolute path next to itself, so check that folder |

Server logs are at `%APPDATA%\Claude\logs\mcp-server-ai-sticky-notes.log`.

## How it works

`main.py` creates an `MCPServer` instance and registers `add_note` with the `@mcp.tool()` decorator. Claude Desktop launches the script as a subprocess and talks to it over stdin/stdout. When you ask Claude to save a note, it calls the tool with your message, and the function appends it to `notes.txt`.

## Roadmap

- [ ] `read_notes` tool to list saved notes
- [ ] `clear_notes` tool
- [ ] A resource that exposes `notes.txt` contents
- [ ] Timestamp each note

## Author

Sachin Raghuwanshi
