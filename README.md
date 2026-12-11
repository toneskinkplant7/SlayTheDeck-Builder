# SlayTheDeck-Builder

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0d9488?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

**SlayTheDeck-Builder** is an open‑source deck‑building toolkit designed to help developers and hobbyists create, manage, and test card‑based games with ease. Whether you are prototyping a new collectible card game (CCG), building a custom board‑game companion, or exploring procedural card generation, this repository offers a robust set of features, clear configuration options, and a straightforward workflow.

The project is built with modularity in mind: the core engine handles card logic and deck manipulation, while a set of optional plugins add visual editors, export utilities, and analytics. All components are written in **TypeScript** and run in modern browsers or Node.js environments.

Below you will find an in‑depth guide to the repository, covering installation, configuration, usage, troubleshooting, and frequently asked questions. Feel free to contribute, report issues, or suggest enhancements—your feedback is essential to keep the toolkit evolving.

---

## Overview

In any card‑based system, the ability to define card properties, enforce deck‑building rules, and simulate gameplay is essential. **SlayTheDeck‑Builder** addresses these needs through:

- A **schema‑driven card definition** system that allows you to describe abilities, costs, and interactions declaratively.
- A **rule engine** that validates deck composition, ensures legal play, and checks for conflicts.
- A **simulation framework** that can run turn‑by‑turn battles, generate statistics, and support automated testing.
- A **visual editor** (optional) that lets designers drag and drop cards, preview effects, and export decks in JSON or CSV formats.
- A **plugin architecture** that lets you extend the core with custom rendering engines, analytics dashboards, or integration with external services (e.g., game servers, cloud storage).

The toolkit is suitable for a wide range of projects:

- Indie developers creating a new card game prototype.
- Game designers who want to iterate quickly on card balance.
- Educators using card games to teach programming concepts.
- Hobbyists who enjoy building custom tabletop experiences.

---

## Key Features

- **Declarative Card Definitions**
 Define cards using JSON or TypeScript objects, including properties such as `name`, `type`, `cost`, `abilities`, and `metadata`. The schema supports nested abilities, triggers, and conditional effects.

- **Comprehensive Deck‑Building Rules**
 Enforce constraints like maximum copies per card, total deck size, rarity restrictions, and archetype limits. Rules can be customized per game mode or tournament format.

- **Turn‑Based Simulation Engine**
 Simulate entire matches with a deterministic engine. Supports random events, card draws, damage resolution, and status effects. Export simulation logs for debugging and analytics.

- **Statistical Analysis Toolkit**
 Generate win‑rate charts, card‑frequency heatmaps, and synergy matrices. Export results as JSON, CSV, or visual charts using D3.js or Chart.js.

- **Modular Plugin System**
 Load plugins for rendering (React, Vue, Canvas), analytics dashboards, or external API integrations. Plugins are optional; the core runs without them.

- **Cross‑Platform Compatibility**
 Works in Node.js (for server‑side simulations or CI pipelines) and in modern browsers (for interactive editors and demos).

- **Extensible Ability Language**
 Define custom abilities using a small DSL or JavaScript functions. Abilities can reference game state, modify card attributes, or trigger other abilities.

- **Automated Testing Support**
 Unit tests for card logic, integration tests for deck validation, and end‑to‑end tests for simulation flows. Uses Jest and Playwright for headless browser testing.

- **Internationalization (i18n)**
 Card text, UI labels, and tooltips can be translated using JSON locale files. The editor automatically switches languages based on user settings.

- **Open‑Source Licensing**
 Released under the MIT license, encouraging commercial and non‑commercial use.

---

## Configuration

### Project Structure

```
slaythedeck-builder/
├─ src/
│ ├─ core/ # Engine logic
│ ├─ editor/ # Optional UI components
│ ├─ plugins/ # Plugin implementations
│ ├─ assets/ # Images, icons, etc.
│ └─ types/ # TypeScript type definitions
├─ tests/ # Jest and Playwright tests
├─ config/
│ ├─ deckRules.json # Deck‑building constraints
│ ├─ gameRules.json # Global game rules
│ └─ locales/ # i18n files
├─ package.json
├─ tsconfig.json
└─ README.md
```

### `deckRules.json`

Defines the constraints applied to any deck built with the toolkit. Example:

```json
{
 "minDeckSize": 30,
 "maxDeckSize": 60,
 "maxCopiesPerCard": 4,
 "rarityDistribution": {
    "common": 0.6,
    "rare": 0.25,
    "epic": 0.1,
    "legendary": 0.05
 },
 "archetypeLimits": {
    "fire": 20,
    "water": 20,
    "earth": 20
 }
}
```

### `gameRules.json`

Specifies global game parameters, such as turn limits, health values, and special conditions.

```json
{
 "startingHealth": 20,
 "turnLimit": 30,
 "drawOnStart": true,
 "specialAbilities": [
    "FirstBlood",
    "LastStand"
 ]
}
```

### Internationalization

Create locale files in `config/locales/`. For example, `en.json`:

```json
{
 "card": {
    "name": "Fireball",
    "description": "Deal 3 damage to target."
 },
 "ui": {
    "deckBuilderTitle": "Deck Builder",
    "validateButton": "Validate Deck"
 }
}
```

Add more languages as needed (e.g., `es.json`, `fr.json`). The editor loads the appropriate file based on the user’s language preference.

---

## Usage Steps

Below is a step‑by‑step guide to get the toolkit up and running, create a simple deck, and run a simulation.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/SlayTheDeck-Builder.git
cd SlayTheDeck-Builder
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Compile the TypeScript Sources

```bash
npm run build
# or
yarn build
```

The compiled JavaScript will appear in `dist/`.

### 4. Create a Card Collection

Define your card set in `src/cards/index.ts`. Example card:

```ts
import { Card } from '../core/types';

export const cards: Card[] = [
 {
    id: 'fireball',
    name: 'Fireball',
    type: 'Spell',
    cost: 2,
    rarity: 'common',
    abilities: [
      {
        name: 'DealDamage',
        params: { amount: 3 },
        trigger: 'onCast'
      }
    ],
    metadata: {
      archetype: 'fire'
    }
 },
 // Add more cards...
];
```

### 5. Build a Deck

Create a deck JSON file in `decks/sample-deck.json`:

```json
{
 "name": "Pyromancer's Fury",
 "cards": [
    { "id": "fireball", "quantity": 4 },
    { "id": "waterbolt", "quantity": 2 }
 ]
}
```

### 6. Validate the Deck

Run the validation script:

```bash
node dist/validateDeck.js decks/sample-deck.json
```

The script will output whether the deck satisfies all rules in `deckRules.json`. If errors are reported, adjust the deck accordingly.

### 7. Run a Simulation

Execute a simulation using the `simulateMatch` function:

```ts
import { simulateMatch } from '../src/core/simulation';
import { cards } from '../src/cards';
import deck from '../decks/sample-deck.json';

simulateMatch({
 deckA: deck,
 deckB: deck,
 gameRules: require('../config/gameRules.json'),
 cardSet: cards
}).then(result => {
 console.log('Match Result:', result);
});
```

The output includes win/loss statistics, damage per turn, and any triggered special abilities.

### 8. Launch the Editor (Optional)

If you want to use the visual editor:

```bash
npm run dev
# or
yarn dev
```

Open `http://localhost:3000` in your browser. From the UI, you can drag cards into a deck, see live validation, and export the deck to JSON or CSV.

---
