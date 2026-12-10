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
- For the prebuilt Linux binary: glibc 2.34 or newer (Ubuntu 22.04, Linux Mint 21, Debian 12,
  Fedora 35 and later).

It's developed and tested on Linux (Fedora, KDE Plasma on Wayland). It also builds for Windows,
which hasn't been tested much yet. It doesn't build for macOS yet, because ADM's UI library can't
open windows there; the macOS-specific code (autostart, settings locations) is ready for when it
can.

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

### Recommended agent instructions

The server's instructions are only a suggestion, and agents do forget them, especially in long
sessions or after their context is compacted. A rule in your own instructions file works better,
since agents give it more weight. For Claude Code, add this to `~/.claude/CLAUDE.md` (other tools
have their own equivalent, such as `AGENTS.md` for Codex):

````markdown
## Name, title and voice

At the start of every session, before anything else:

1. Pick a common English first name for yourself (Kate, Tom, Sarah). If you can see other agents
   running on this machine, pick one they don't use: the same name means the same voice.
   Find the other running sessions with `ListAgents` (local Claude sessions on this machine). If there
   are any, send each one a short hello with `SendMessage` that says you have just joined and asks for
   its name, and wait for their replies.
   Then send each peer a second message that introduces you by that name. Use the name when messaging peer
   sessions and when reporting to the owner; never say "this session" or a session id.   
2. Call `introduce` (agent-voice MCP) with your name and its gender.
3. Set the terminal window title to `<Name> — <task>`, or `<Name> — idle` while you have nothing
   to do, and update it whenever your task changes.
   Keep the title in sync with the name you use. After a context compaction, or whenever you're
   unsure, set the title again with your current name and task: the title is not carried in your
   context, so a stale one (another name, an old task) stays on screen until you rewrite it. If you
   ever change your name, set the title in the same step and tell your peers the new name.
   When a new session says hello to you, reply with your name and welcome it.
   Your shell tool has no terminal of its own, so write the title to the terminal of the parent `claude` process:

   ```bash
   p=$$; while t=$(ps -o tty= -p $p | tr -d ' '); [ "$t" = "?" ] || [ "$t" = "??" ]; do p=$(ps -o ppid= -p $p | tr -d ' '); done
   printf '\033]0;%s\007' "<Name> — <task>" > /dev/$t
   ```

After picking your name, call `introduce` (agent-voice MCP) with it once, then right away call
`speak` to say hello to the owner and introduce yourself by that name in one short sentence ("Hello,
I'm Kate."). Also open your first written reply with the same hello. Then call `speak` with
your name at the end of every turn in which you finished a task or need the owner: a question, a
decision, a permission, or a blocker. One or two spoken sentences, no code or paths. This applies
after a context compaction too.

During long tasks, also `speak` a short progress update every now and then: roughly every ten
minutes of work, or when you move to a new stage (finished investigating and starting the change,
build done and tests running, a test failed and you're looking into it). Say what you're doing now
and how it is going. Don't speak on every tool call.
````

The name in the window title tells you which terminal a voice belongs to. The title command is
for Claude Code on Linux (and should work on macOS, untested); for other tools, adjust step 3 or
leave it out.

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
