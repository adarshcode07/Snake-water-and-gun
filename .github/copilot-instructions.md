# Copilot Instructions for JavaScript Workspace

## Project Overview
This is a mixed-language learning project containing:
- **Web Game**: A "Snake Water Gun" game (Rock-Paper-Scissors variant) built with vanilla HTML/CSS/JavaScript
- **C Program**: Standalone C programs for practice (compiled with clang)

## Architecture & Key Files

### Web Game Component
- **`game.html`**: Entry point with game buttons (Snake, Water, Gun). References `game.js` for logic and links stylesheet.
- **`game.js`**: Currently empty - needs game logic implementation (player move handling, AI logic, result comparison)
- **`game.css`**: Styling file (currently empty)

**Pattern**: Vanilla JS - no frameworks. Game mechanics need to be implemented in `game.js` handling button click events (IDs: "snake", "water", "gun").

### C Program Component
- **`class.c`**: Simple C program demonstrating basic I/O with printf
- **Build Configuration**: Uses `.vscode/tasks.json` with clang compiler
- **Build Command**: `C/C++: clang build active file` (default task) outputs binary to current directory

## Development Workflows

### Building C Files
Run the default build task on active C file - generates executable in same directory:
```bash
# Via VS Code task or direct clang:
/usr/bin/clang -fcolor-diagnostics -fansi-escape-codes -g class.c -o class
```

### Running Web Game
Open `game.html` in a browser - no build step required. Game logic should use:
- Event listeners on button elements (IDs: `snake`, `water`, `gun`)
- Match result logic: win/lose/draw based on game rules
- DOM updates to display results

## Project Conventions

- **Mixed Language**: This workspace mixes JavaScript and C. Keep components isolated.
- **No Package Manager**: Pure HTML/CSS/JS - no npm/build tools for web game
- **Minimal Setup**: Direct clang compilation for C, browser-native for web
- **Incomplete Game**: `game.js` is empty - focus on implementing game logic and event handling when working on the web component

## Notes for AI Agents
- When extending the game, implement click handlers and game logic in `game.js`
- CSS in `game.css` can be enhanced for UI/UX
- C and web components are separate concerns - avoid cross-contamination
- The `class.dSYM` directory contains debug symbols from previous clang builds (auto-generated)
