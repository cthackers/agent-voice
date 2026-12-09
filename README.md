# Agent Voice

Let your coding agents talk to you.

Agent Voice is a small tray app that runs the [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)
text-to-speech model locally and serves it to coding agents as an MCP server. When an agent
finishes a task or needs you for a question, a permission or an error it's stuck on, it tells you
out loud in a sentence or two, in its own voice.

- **Each agent has its own voice.** An agent picks a name and calls `introduce(name, gender)`.
  Agent Voice mixes two or three of Kokoro's voices into a new one that sounds different from your
  other agents, and the same name gets the same voice next time.
- **One server for all sessions.** It runs once on `http://127.0.0.1:47110/mcp`, and every agent
  session shares it, so the model is loaded only once.
- **Runs locally.** Speech is generated on your machine. The only download is the model, on first
  start. The server only listens on localhost.
- **Tray menu** with the status, Mute, Settings… and Quit.
- **Settings window** with volume (and a Test button), mute, start at login, and a checkbox for
  each coding tool it finds on your machine to add or remove the server.

## Requirements

### Building

- **[ADM](https://adm-lang.dev)**. Agent Voice is written in ADM. Install the toolchain from
  [adm-lang.dev](https://adm-lang.dev) and make sure `adm --version` works. Developed with adm
  0.1.2611.

Everything else comes from ADM's standard library: the Kokoro runtime (ONNX, on the GPU if there
is one, otherwise the CPU), the MCP server, the window and tray, and audio. There's nothing else
to install.

### Running (Linux)

- A desktop session with OpenGL (Mesa or your GPU vendor's driver).
- PipeWire or PulseAudio for sound.
- `libayatana-appindicator3` (GTK 3) for the tray icon. Most desktops already have it. On Fedora
  the package is `libayatana-appindicator-gtk3`; on Debian and Ubuntu, `libayatana-appindicator3-1`.
  Without a tray the app still works; start it with `--settings` so its window shows up.
- About 330 MB of disk space for the model.

I've only built and tested it on Linux (Fedora, KDE Plasma on Wayland). There's code for macOS
and Windows (autostart, settings locations), but it hasn't been tried yet.

## Building

Clone [the repository](https://github.com/cthackers/agent-voice), then run this in its folder:

```sh
adm build . --release
```

Use `--release` for the build you actually run: speech synthesis is heavy, and the release build
is compiled with `-O3`. Plain `adm build .` uses `-O2`, which is fine while you're working on the
code. The `AgentVoice` binary ends up in the current folder; use `--out <folder>` to put it
somewhere else.

## Running

```sh
./AgentVoice
```

On first start it downloads Kokoro-82M (the `onnx-community/Kokoro-82M-v1.0-ONNX` export, pinned
to one revision) to `~/.local/share/AgentVoice/models/kokoro` and checks each file's size and
SHA-256. The tray shows the progress, then "Ready".

| Flag | Default | Description |
| --- | --- | --- |
| `--port <n>` | `47110` | Port for the MCP server (on `127.0.0.1`). |
| `--models <folder>` | the folder above | Where the model is, or where to download it. |
| `--settings` | off | Show the settings window on startup. |

To start it with your session, turn on **Start automatically when I log in** in the settings.

## Connecting your coding tools

Open **Settings…** from the tray and tick the tools you want to use it. Agent Voice looks for
Claude Code, Codex, GitHub Copilot (CLI and VS Code), Cursor, Gemini CLI, opencode, Devin Desktop
(Windsurf) and Zed. For Claude Code and Codex it uses their own CLIs. For the others it edits the
one entry in their settings file and leaves the rest of the file, comments and formatting
included, as it was. New sessions of the tool pick up the server.

To add it by hand to Claude Code:

```sh
claude mcp add --transport http --scope user agent-voice http://127.0.0.1:47110/mcp
```

For other tools, add a remote (Streamable HTTP) MCP server named `agent-voice` with the same URL.
[docs/requirements.md](docs/requirements.md) lists the settings file and entry format for each
tool.

## How agents use it

The server's MCP instructions tell agents when to speak. There are two tools:

- `introduce(name, gender)` gives the agent its voice. Agents call it once per session, after
  picking a name. A name it has seen before keeps its voice.
- `speak(name, text)` queues a line and returns right away. Lines are spoken one at a time, and
  the next one is generated while the current one plays. While muted, lines are dropped.

The voices are English, with American and British accents.

### Make agents speak reliably

The server's instructions are only a suggestion, and agents do forget them, especially in long
sessions or after their context is compacted. A rule in your own instructions file works better,
since agents give it more weight. For Claude Code, add this to `~/.claude/CLAUDE.md` (other tools
have their own equivalent, such as `AGENTS.md` for Codex):

```markdown
## Agent Voice

After picking your name, call `introduce` (agent-voice MCP) with it once. Then call `speak` with
your name at the end of every turn in which you finished a task or need me: a question, a
decision, a permission, or a blocker. One or two spoken sentences, no code or paths. This applies
after a context compaction too.
```

If your agents don't pick a name by themselves, add a line such as "Pick a common English first
name for yourself at the start of each session."

## Development

```sh
adm run . -- --settings   # build and run
adm test .                # run the tests
adm check .               # type check
adm lint .                # lint
adm fmt *.adm             # format
```

The requirements are in [docs/requirements.md](docs/requirements.md).

## License

[MIT](LICENSE). The Kokoro model it downloads is licensed separately under Apache 2.0 (see
Credits).

## Credits

- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache 2.0), via the
  [onnx-community ONNX export](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX). The
  model is downloaded at run time and isn't included in this repository.
- Built with [ADM](https://adm-lang.dev).
