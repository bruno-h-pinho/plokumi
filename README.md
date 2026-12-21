# Plokumi

A block puzzle with combat. [Game Design Document](docs/gdd/00-overview.md)

## About

Plokumi is an original puzzle game that reimagines the classic tetromino mechanics with combat, survival, and equipment-discovery elements. Tetrominoes are no longer just geometric shapes: They become wooden toy boxes hiding weapons, and every completed line is a chance to break one open, strengthen your arsenal, and push back a toy army attacking your base.

The game is being built for mobile, played vertically with two -thumb controls.

## Why this project

This project is first and foremost a study in software architecture, not just a game. I had already built a tetromino clone once before, during a robotics internship, running on the MakeCode for micro:bit v2 platform. It actually ran on a physical microcontroller and had an original soundtrack I composed myself.

With a better understanding of game development now, gained right after working on the Manna team, I decided to revisit that idea and use it as a vehicle to improve my code — this time guided by a map of architectural debts I detected in my previous project, **Manna Odds & Choices**, by scanning its repository with Google Antigravity. Plokumi is the practical result of applying those lessons: Low coupling, Single Responsibility Principle, proper test coverage, and a clean Git history from the very first commit.

## Why English

The entire repository — code, folders, commits, and documentation — is written in English on purpose, even though my own English is still basic and I rely on AI translation for a good part of it. Writing in English, even in small and imperfect pieces, is how I'm learning from my own mistakes and building real proficiency in practices like Conventional Commits.

## Key features

- **Classic tetromino puzzle** at its core, with the seven standard pieces.
- **A toy army as the enemy**: Planes that drop pieces onto the board and toy soldiers that fire at the stack, both designed with minimal animation (sprite + sfx) to keep scope focused.
- **A living, vital base**: The wooden base at the bottom of the board takes damage when a column is left unprotected, turning every stacking decision into a risk/reward choice.
- **Smart soldier targeting with telegraphed shots**, combined with a soft ceiling that raises the stakes (without ending the game) once the stack gets too tall.
- **Container mechanic with cascading gravity**: Weapon-bearing tetrominoes fall out of the board once triggered by a completed line, instead of requiring every block to be cleared individually.
- **Layered, state-reactive audio** That builds tension as the board fills up and combat intensifies.
- **An event-driven dialogue system** for a single commanding antagonist, the "Toy General," reacting to the player's progress throughout the match.

## Tech stack

- Unity / C#
- Unity Test Runner + NUnit for automated testing
- Original soundtrack ("Kumiplok"), produced and versioned in a separate repository: [BGM-Plokumi](https://github.com/bruno-h-pinho/BGM-Plokumi)

## Documentation

- [Source Concept](docs/gdd/source-concept.md)
- [Game Design Document](docs/gdd)

## Status

Early development. No fixed release date yet — the current focus is on validating the core gameplay loop (fit pieces → break/release → discover → attack → manage risk) with a minimal playable prototype.

## Conventions

- Conventional Commits (`feat`, `fix`, `docs`, `refactor`, `test`, `ci`, etc.)
- Kebab-case file names, no spaces, accents, or parentheses
- All code, folders, commits, and documentation in English.
