# Dev-cli

A Cursor-style coding agent for your terminal, built on the [Claude Agent SDK](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk). Start an interactive streaming chat, pick how much freedom the agent gets (**agent / ask / plan**), and switch modes mid-session.

![wakeup](docs/screenshots/wakeup.png)

## Features

- **Three modes** that map to Agent SDK permission modes and tool allow-lists
- **Interactive streaming chat** with a spinner and live agent output
- **Slash commands** inside chat: `/mode`, `/help`, `/context`, `/exit`
- **`wakeup` flow**: banner → environment preflight → mode picker → chat
- **One-shot prompts** with `talk`
- **`doctor`** to check that Node and credentials are set up

## Modes

| Mode    | Permission mode | Tools                                    | What it does                                   |
| ------- | --------------- | ---------------------------------------- | ---------------------------------------------- |
| `agent` | `acceptEdits`   | Read, Edit, Write, Bash, Glob, Grep      | Full loop — reads, edits files, runs commands  |
| `ask`   | `dontAsk`       | Read, Glob, Grep, WebSearch, WebFetch    | Read-only exploration, never changes files     |
| `plan`  | `plan`          | Read, Glob, Grep, WebSearch, WebFetch    | Explores and proposes a plan, no edits applied |

In `ask` and `plan`, `Edit`, `Write` and `Bash` are explicitly disallowed. Every session is capped at 25 turns and a US$1.00 budget (see [src/agent/modes.ts](src/agent/modes.ts)).

## Requirements

- Node.js 18 or newer
- An API token and base URL for an Anthropic-compatible endpoint

## Setup

```bash
git clone https://github.com/hemant-kushwaha/dev-cli.git
cd dev-cli
npm install
```

Create a `.env` file in the project root (it is git-ignored):

```env
ANTHROPIC_BASE_URL=<your endpoint>
ANTHROPIC_AUTH_TOKEN=<your token>
```

Then verify the setup:

```bash
npm run dev -- doctor
```

![doctor](docs/screenshots/doctor.png)

## Usage

During development, run through `tsx`:

```bash
npm run dev -- <command>
```

Or build and run the compiled output:

```bash
npm run build
npm start -- <command>
```

![help](docs/screenshots/help.png)

### Commands

| Command                    | Description                                              |
| -------------------------- | -------------------------------------------------------- |
| `wakeup`                   | Banner, preflight checks, mode picker, then chat         |
| `chat [-m <mode>] [-v]`    | Interactive streaming chat (`agent` by default)          |
| `talk <prompt> [-v]`       | Send a single prompt and print the response              |
| `doctor`                   | Check Node version and API credentials                   |
| `banner`                   | Show the welcome banner                                  |
| `hello`                    | Print a greeting                                         |

`-v, --verbose` prints the agent loop's message types.

### Chat

```bash
npm run dev -- chat --mode ask
```

![chat](docs/screenshots/chat.png)

Slash commands available in a chat session:

| Command                | Description                          |
| ---------------------- | ------------------------------------ |
| `/mode agent\|ask\|plan` | Switch permission mode mid-session |
| `/help`                | Show slash commands                  |
| `/context`             | Show context window usage            |
| `/exit`                | End the chat session                 |

## Project structure

```
src/
├── index.ts            # entry point
├── cli.ts              # commander command definitions
├── agent/
│   ├── create-session.ts   # builds the SDK query + input queue
│   ├── run-query.ts        # one-shot `talk` runner
│   ├── message-handler.ts  # renders SDK messages to the terminal
│   ├── input-queue.ts      # async queue feeding user turns to the SDK
│   ├── modes.ts            # agent / ask / plan configuration
│   └── permissions.ts      # interactive tool-approval prompt
├── commands/
│   ├── chat.ts             # chat loop and slash commands
│   └── wake-up.ts          # wakeup flow
├── config/
│   ├── constants.ts        # modes, descriptions, slash commands
│   └── env.ts              # env loading and preflight checks
└── ui/                     # banner, formatting, spinner
```

## Tech stack

TypeScript · [Claude Agent SDK](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk) · [commander](https://github.com/tj/commander.js) · [@inquirer/prompts](https://github.com/SBoudrias/Inquirer.js) · [chalk](https://github.com/chalk/chalk) · [boxen](https://github.com/sindresorhus/boxen) · [figlet](https://github.com/patorjk/figlet.js) · [ora](https://github.com/sindresorhus/ora) · [execa](https://github.com/sindresorhus/execa)

## License

ISC
