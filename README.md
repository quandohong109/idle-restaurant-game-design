# Idle Restaurant – Game Design Project

An original mobile idle restaurant management game concept combining incremental progression, resource management, and roguelite-inspired Runs.

Players manage a Restaurant, operate a persistent Factory, meet daily financial Quotas, and unlock permanent upgrades through Research.

> **Project status:** Concept Design  
> **Project type:** Independent Game Design Project

## Key Features

- **Run-based progression:** Complete daily Quotas while managing limited resources and financial risks.
- **Restaurant management:** Upgrade operations, manage raw materials, and optimize revenue.
- **Persistent Factory:** Produce a single type of raw material continuously, including while the player is offline.
- **Quota and debt system:** Make payment decisions, carry unpaid obligations as debt, and manage the risk of Run failure.
- **Boost system:** Use temporary effects to accelerate Factory production and Restaurant operations.
- **Permanent research:** Unlock upgrades that improve future Runs.

## Documentation

| Document | Description |
|---|---|
| [Game Design Document](docs/GDD.md) | Overall game concept, gameplay loop, mechanics, and systems |
| [System Design & Flow Diagrams](docs/SYSTEM_DESIGN_AND_FLOWS.md) | Gameplay flows, state transitions, and system interactions |
| [Design Rationale](docs/DESIGN_RATIONALE.md) | Design decisions, trade-offs, risks, and validation considerations |

## Core Gameplay Loop

1. Start a Run and load permanent upgrades and persistent Factory inventory.
2. Operate the Restaurant and earn Coins.
3. Manage raw materials, upgrades, and temporary Boosts.
4. Pay the daily Quota or carry an unpaid amount as debt.
5. Complete more days or eventually end the Run.
6. Earn Research Points and improve permanent upgrades.
7. Start another Run with improved progression.

## Project Structure

```text
idle-restaurant-game-design/
├── README.md
└── docs/
    ├── GDD.md
    ├── SYSTEM_DESIGN_AND_FLOWS.md
    └── DESIGN_RATIONALE.md
```

## Design Notes

The project is currently at the concept-design stage. Core systems have been outlined, but detailed numerical balancing and some edge-case rules still require validation.

Planned next steps:

- Build an economy and balance spreadsheet.
- Simulate daily income, Quota progression, debt, Factory production, and upgrade costs.
- Refine detailed state transitions and payment rules.
- Develop a small gameplay prototype to validate the core loop.

## Scope

This repository focuses on game design documentation and system analysis. It does not currently contain a playable game or production source code.
