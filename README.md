# Vibecode3D

A 3D engine written entirely in xTalk, the HyperCard family of languages: glowing wireframes drawn as line graphics, with no graphics card code (0.9, early access).

<!-- PICTURE SLOT: Canyon or Hunter playing in the engine's own window, menu open -->

**You need:** an xTalk IDE such as OXT-Beyond. Nothing else to look at the engine; to play all the newer games, use [LIB_GAMES](https://github.com/OXTBox/LIB_GAMES) instead.

**Start it:**

**Players**
1. Go to [LIB_GAMES](https://github.com/OXTBox/LIB_GAMES): its first page starts a game on this engine.

**Developers**
1. Clone or download this repo and open `livecode/VIBECODE3D_LIB_MCP_11_11_2026_742PM.livecode` in the IDE. It is the engine in its own window, as it was on 11 November 2026, with the games Canyon, Hunter and Demo inside.
2. In the Message Box type `Game.Select "Canyon"`, then `Game.Play`. Escape pauses.
3. Read the engine as it is today in `livecode/VIBECODE3D_LIB_MCP_11_11_2026_647PM.livecodescript`, and how to write a game in `LiveCode_Claude_Kit/kit/docs/game-cards.md`.

**Ask or report:** [Issues](https://github.com/OXTBox/Vibecode3D/issues) for bugs, [Discussions](https://github.com/orgs/OXTBox/discussions) for questions.

---

## More about this project

The owner's 3D engine and editor written entirely in LiveCode script: vector wireframes in
the style of the 1983 Star Wars arcade and the Vectrex, drawn with LiveCode graphics.
Games: Canyon, Hunter, Demo. Contains **LIB_LLM** (card `LIB_LLM`): an async LM Studio /
OpenAI-style client for local models.

| Path | What it is |
|---|---|
| `3DSCENE_v111092026d_LIB_LLM_548AM.livecode` | The engine stack (2026-11-09 build) |
| `Vibecode3D_STACK_SCRIPT_11112026g.txt` | Its stack script as text (about 8,000 lines) |
| `XTJSON/` | A full harvest of the stack (LIB_XTJSON format): cards, controls, scripts as JSON and text |
| `xtjson_rebuilder.livecode` | The round-trip launcher stack used on this harvest |
| `LiveCode_Claude_Kit/` | The working kit for Claude Code on this engine: `LIB_DEVSERVER` + `tools/lc.sh` (the origin of LIB_MCP) and this engine's `CLAUDE.md` |

Working notes for the engine (world axes +Y down, game card hooks, rebuild of game
cards, LiveCode 9.6.3 pitfalls) are in `LiveCode_Claude_Kit/kit/CLAUDE.md`.

Part of the family of separate libraries listed in `~/projects/LIB_MCP/README.md`.
Repository started 2026-11-11 with the files as they were; nothing was moved or changed.

## Licence

GPL-3.0 (see `LICENSE`), because the xTalk work here is built on the GPL-licensed LiveCode Community 9 engine. Copyright (c) 2026 xAction.
