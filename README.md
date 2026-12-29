# Local Minecraft AI Agent

This is a staged Mineflayer project. Phase 2 provides a separate local Paper world and direct bot controls. Phase 3 adds local Ollama reasoning to addressed Minecraft chat without giving the model access to JavaScript, shell commands, or unrestricted bot operations.

## Phase 2 environment

- TLauncher test client: Minecraft `26.1.2`, isolated game directory `phase2-client`.
- Paper server: `phase2-server/paper-26.1.2-74.jar`, Java 25, bound to `127.0.0.1:25565`.
- World: `phase2-server/phase2-test-world`; the `One life` world is separate and unused.
- Bot: `ChatGPT`, configured for Minecraft `26.1.2` and default follow target `KcubixPero`.

The Minecraft server uses offline authentication because the local TLauncher test client connects without Microsoft authentication. The listener must stay on `127.0.0.1`; do not set `server-ip` to a LAN address or forward the port.

## Ollama and model

Ollama runs locally at `http://127.0.0.1:11434`. The selected model is `qwen2.5:3b-instruct-q4_K_M`, a roughly 1.9 GB Q4_K_M quantization. The Ollama registry lists that quantization and size at [Qwen2.5 tags](https://ollama.com/library/qwen2.5/tags).

For a fresh setup, install Ollama from its [official Windows download page](https://ollama.com/download/windows), start the Ollama app, then run:

```powershell
ollama pull qwen2.5:3b-instruct-q4_K_M
ollama list
ollama ps
```

This project keeps requests on loopback, sets a 2,048-token context, one in-flight chat request, a 60-second request timeout, and a three-minute model keep-alive. On this 16 GB laptop, the 3B model used about 2.1 GB while loaded and left about 1 GB available with Minecraft and Paper running. `ollama ps` shows whether the model is using CPU or an available accelerator and its current memory use.

## Start

Start the local Ollama app first. If the Paper server is not already running and its EULA has been accepted, start it in its own PowerShell window:

```powershell
.\phase2-server\start-server.ps1
```

Then start the bot from the project directory:

```powershell
npm start
```

The bot connects as `ChatGPT` to `127.0.0.1:25565`. Its direct operator console remains available for Phase 2 commands.

## Minecraft chat commands

Only the configured player `KcubixPero` is allowed to address the AI. Start a message with `ChatGPT,` or `ChatGPT:`. Examples:

- `ChatGPT, follow me.`
- `ChatGPT, stop following me.`
- `ChatGPT, come here.`
- `ChatGPT, what is your health?`
- `ChatGPT, where are you?`

The model chooses one action from this allowlist: `moveForward`, `moveBackward`, `jump`, `lookAround`, `followPlayer`, `stopFollowing`, `getPlayerPosition`, and `getBotStatus`. Ollama's native structured function calls carry the selection. The tool registry checks the selected name and rebuilds arguments from a narrow schema: follow and position always target `KcubixPero`, movements are limited to five seconds, and the other tools accept no arguments. The model never supplies code or shell commands. Responses about health and position are composed from actual Mineflayer state. Unsupported or invalid plans produce a safe message and do not crash the bot.

Follow navigation replans with pathfinder `GoalNear` as the target moves. A jump pauses the follow goal briefly and resumes it after the jump input. The upstream `GoalFollow` implementation has a reported obstacle issue on newer Minecraft versions, so this project avoids that dynamic goal for following; see the [upstream report](https://github.com/PrismarineJS/mineflayer-pathfinder/issues/366). Verify changes against the live world before relying on obstacle navigation.

Messages from `ChatGPT` itself, other players, and chat not addressed to `ChatGPT` are ignored. The controller processes one request at a time and rate-limits requests, so its reply cannot trigger another model call.

## Tests

Run:

```powershell
npm test
```

This covers structured Ollama tool calls, timeout and API handling, each allowlisted tool, invalid tool rejection, chat filtering, self-message suppression, and the Phase 2 movement commands. Live inference and Minecraft chat checks are recorded in [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md).

## Configuration

Copy `.env.example` to `.env` if needed. The current settings keep Minecraft and Ollama on localhost, use the Q4_K_M model, and set `KcubixPero` as the default follow target. Do not change `OLLAMA_URL` to a public address.
