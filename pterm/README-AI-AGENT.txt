Pterm 6.0.4 (MSYS2 build) with AI agent control
================================================

Unzip anywhere and run pterm.exe. No installer, no other software needed
(Windows 10 or 11, 64-bit).

Portable: settings (pterm.ini), profiles (*.ppf), logs (logs\) and
agent.txt are kept in this folder, not in the registry or %APPDATA%.
On its first run Pterm copies over settings and profiles from a Pterm
installed the usual way.  (If this folder isn't writable, e.g. under
Program Files, Pterm uses the registry and %APPDATA%\Pterm as before.)

Letting Claude Code use Pterm on this computer
----------------------------------------------
1. In Pterm: File -> Set Up Claude Code...  -> Register.
   This turns on File -> Allow AI Agent Control (MCP), registers Pterm's
   MCP server with Claude Code for this Windows user, and adds a /pterm
   command.  (Needs Claude Code installed; if it isn't found, the command
   to run is copied to the clipboard instead.)
2. Start a NEW Claude Code session (MCP servers load at session start).
3. Type   /pterm <what to do>   or just ask Claude to use Pterm.

Pterm must be running, with agent control on, before the Claude session
starts.  If it wasn't, reconnect the "pterm" server with /mcp.

The server only listens on 127.0.0.1 (this computer) and needs a token
that is generated per machine.  URL, token and the registration command
are in agent.txt in this folder.  If the port (17890) is busy, Pterm
picks the next free one and remembers it; run Set Up again after that.

Tools: list_windows, read_screen, read_transcript, type_text, press_key,
touch, wait_for.

Logs
----
File -> Log Session Text / Log Session I/O (raw); File -> Open Log Folder
(logs\ in this folder).
