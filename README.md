# AI Chess LLM

AI Chess LLM is a single-page browser chess application called **Aether Chess**. It combines an interactive chess board, local move validation, real-time move evaluation, timers, and Gemini-powered AI features for player-vs-AI, AI-vs-AI, coaching, and hints.

## Features

- Player vs Gemini, player vs player, AI vs AI, and random mid-game arena modes
- Interactive chess board with legal-move highlighting, check highlighting, board flipping, and undo support
- Configurable time controls: 3, 5, 10, and 30 minutes
- AI difficulty presets: Beginner, Intermediate, and Grandmaster
- Gemini-generated moves and short move commentary
- Coach and hint actions for position advice and best-move suggestions
- Move history, material tracking, captured-piece display, and move-quality feedback
- Light, dark, and futuristic themes
- Self-contained HTML/CSS/JavaScript app with CDN dependencies

## Project Structure

```text
.
|-- ai_chess_engine (1).html   # Main Aether Chess web app
`-- README.md                  # Project documentation
```

## Tech Stack

- HTML, CSS, and vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) through CDN
- [chess.js](https://github.com/jhlywa/chess.js) through CDN for chess rules and legal move generation
- Google Gemini API for AI move selection, commentary, coach, and hint responses

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/rakeshreddyannem/AI_Chess_LLM.git
   cd AI_Chess_LLM
   ```

2. Open the app in a browser:

   ```text
   ai_chess_engine (1).html
   ```

   You can double-click the file or serve it with any static file server.

3. Configure the Gemini API key for AI features.

   In `ai_chess_engine (1).html`, find:

   ```javascript
   const apiKey = "";
   ```

   Replace the empty string with your Gemini API key, or inject the key through your hosting/runtime environment if you adapt the app for deployment.

## Usage

1. Launch the HTML file in a modern browser.
2. Choose a mode from the splash screen:
   - **Player vs AI** to play against Gemini
   - **Player vs Player** for local two-player chess
   - **AI vs AI Battle** to watch Gemini play both sides
   - **Random Arena** to start from a mid-game position
3. Select time control, difficulty, and side where available.
4. Start the game and use the side controls for undo, hints, coaching, resigning, or resetting.

## Notes

- Internet access is required for the CDN scripts and Gemini API calls.
- If the Gemini API key is empty or invalid, local chess features still work, but AI moves, coaching, and hints may fail or fall back where implemented.
- Do not commit real API keys to the repository. Use local-only edits, environment injection, or a backend proxy for production use.

## License

No license file is currently included. Add a license before distributing or reusing this project publicly.
