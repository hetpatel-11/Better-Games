# Better Games

Play classic Nintendo games in the browser and **modify them in real-time with AI**.

Ask the AI to remake any game with custom modifications — "make Mario fly", "give Pac-Man a gun", "make Tetris upside-down" — and it generates a complete, playable HTML5 game on the fly.

## How It Works

1. **Pick a game** from the cartridge rack (Mario, Pac-Man, Pokemon, Tetris, Zelda, etc.)
2. **Open the AI chat panel** and describe your modification in plain English
3. **Claude rebuilds the entire game** as a self-contained HTML5 Canvas game with your mod baked in
4. **If it crashes, it auto-retries** — sends the error back to Claude, which fixes the code and tries again (up to 3 times)
5. **Stack modifications** — ask for more changes and Claude modifies the running game

## Tech Stack

- **Next.js 16** (App Router, Turbopack)
- **Anthropic Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) — powers the AI game generation loop
- **Claude Sonnet 4** — generates complete playable games from natural language
- **EmulatorJS** (`react-emulatorjs`) — plays original ROMs (NES/GBA) as the base experience
- **React 19** + **TypeScript** + **Tailwind CSS** + **shadcn/ui**

## Architecture

```
User: "make mario fly"
        │
        ▼
  ChatbotPanel ──POST──▶ /api/mod (Claude Agent SDK)
        │                     │
        │                Claude Sonnet 4 generates
        │                complete HTML5 Canvas game
        │                (~250 lines, ~3KB)
        │                     │
        ◄──── { gameHtml } ───┘
        │
        ▼
  GameRenderer (iframe srcdoc)
        │
        ├── Game loads → postMessage('game-ready') ✓
        │   └── User plays the modded game!
        │
        └── Game crashes → postMessage('game-error')
            └── Retry loop: send error back to Claude
                → Claude fixes code → reload → up to 3 retries
```

## Getting Started

```bash
# Clone
git clone --recurse-submodules https://github.com/hetpatel-11/Better-Games.git
cd Better-Games/v0-nintendo-arcade-theme

# Install
pnpm install

# Set your Anthropic API key
echo "ANTHROPIC_API_KEY=your-key-here" > .env.local

# Run
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000)

## Example Prompts

| Prompt | What happens |
|--------|-------------|
| "make a mario game where mario can fly" | Full platformer with flight controls |
| "give pac-man a gun that shoots ghosts" | Pac-Man with projectile mechanics |
| "make tetris but gravity is reversed" | Blocks fall upward |
| "pokemon battle but pikachu has 9999 HP" | Turn-based battle with overpowered Pikachu |
| "now also make it underwater" | Modifies the running game — adds water physics |

## Project Structure

```
Better-Games/
├── v0-nintendo-arcade-theme/       # Main Next.js app
│   ├── app/
│   │   ├── page.tsx                # Main page — Game Boy UI, game switching
│   │   └── api/mod/route.ts       # AI endpoint — Claude generates games
│   ├── components/
│   │   ├── chatbot-panel.tsx       # Chat UI + retry loop
│   │   ├── games/
│   │   │   ├── GameRenderer.tsx    # Renders AI-generated HTML5 games
│   │   │   └── GameEmulator.tsx    # EmulatorJS wrapper for ROMs
│   │   ├── cartridge-rack.tsx      # Game selection shelf
│   │   └── nes-cartridge.tsx       # Cartridge visual component
│   └── public/assets/roms/         # NES/GBA ROM files
└── README.md
```

## License

MIT
