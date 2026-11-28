# Tenzies Game

An interactive dice game built with React and JavaScript. Roll the dice, hold matching values, and try to get all ten dice showing the same number to win!

![Project ScreenShot](/src/assets/link-preview-screenshot.png)

## Live Demo

[Play Tenzies Game](https://mohammed-soliman144.github.io/Tenzies-Game/)

## Overview

Tenzies is a simple yet engaging dice game where players roll ten dice and attempt to make every die display the same number.

Players can hold individual dice to preserve their values between rolls while randomizing the remaining dice. The game ends when all ten dice are held and display the same value, triggering a celebration animation.

## Features

- **Random Dice Generation:** Generates ten dice with random values between 1 and 6.
- **Interactive Dice Selection:** Click individual dice to hold or release them.
- **Persistent Dice Values:** Held dice retain their values across subsequent rolls.
- **Dynamic Game State:** Updates dice values and selection states using React state.
- **Win Detection:** Automatically detects when all ten dice are held with matching values.
- **Celebration Animation:** Displays a confetti effect when the player wins.
- **Automatic Game Reset:** Starts a new round automatically after the winning celebration.
- **Manual Game Restart:** Allows players to start a new game using the New Game button.
- **Responsive Design:** Provides an interface designed for different screen sizes.
- **Accessibility:** Uses semantic buttons, descriptive ARIA labels, and pressed states for interactive dice.

## Technologies Used

| Technology | Purpose |
|---|---|
| React 19 | Component-based UI development |
| JavaScript (ES6+) | Game logic and interactivity |
| Vite 7 | Development server and production build |
| HTML5 | Semantic application structure |
| CSS3 | Styling and responsive layouts |
| nanoid | Generating unique identifiers |
| react-confetti | Winning celebration animation |
| react-use | Tracking browser window dimensions |

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js (LTS recommended)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Mohammed-Soliman144/Tenzies-Game.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Tenzies-Game
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL provided by Vite in your browser.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates an optimized production build |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Previews the production build locally |
| `npm run deploy` | Builds and deploys the application to GitHub Pages |

## Learning Objectives

This project provides practical experience with:

- Managing component state using React Hooks.
- Implementing interactive UI components.
- Working with arrays and object-based state.
- Using immutable state updates.
- Generating random values and implementing game logic.
- Passing data and callback functions between parent and child components.
- Implementing conditional rendering.
- Working with React refs and lifecycle effects.
- Integrating third-party React libraries.
- Improving accessibility through semantic HTML and ARIA attributes.

## Author

**Muhammed Soliman**

- **GitHub:** [@Mohammed-Soliman144](https://github.com/Mohammed-Soliman144)
- **LinkedIn:** [Muhammad Soliman](https://www.linkedin.com/in/muhammad-soliman144/)
- **Portfolio:** [Muhammed Soliman – Frontend Developer](https://muhammed-soliman-portfolio.vercel.app/)

---

If you enjoyed the project, consider giving the repository a ⭐.