# System Design & Flow Diagrams

**Project:** Idle Restaurant Management\
**Document version:** 1.0 -- Concept Design

This document describes the main gameplay state transitions and system
interactions. These diagrams represent intended behavior, not a
finalized technical architecture.

## 1. Run Lifecycle

``` mermaid
flowchart TD
    A([Start New Run]) --> B[Initialize Run]
    B --> C[Load Permanent Research]
    C --> D[Load Factory Inventory]
    D --> E[Apply Starting Bonuses]
    E --> F[Start Daily Operation]
    F --> G[Restaurant Management]
    G --> H[End of Day]
    H --> I[Quota Payment]
    I --> J{Quota Fully Paid?}
    J -->|Yes| K[Complete Day]
    K --> L{Continue Run?}
    L -->|Yes| F
    L -->|No| M[End Run]
    J -->|No| N[Debt State]
    N --> O{Debt Day 3?}
    O -->|No| P[Next Debt Day]
    P --> F
    O -->|Yes| Q{Full Payment?}
    Q -->|Yes| K
    Q -->|No| R[Run Failure]
    M --> S[Calculate Research Points]
    R --> S
    S --> T[Apply Research]
    T --> A
```

## 2. Daily Quota and Payment Flow

``` mermaid
flowchart TD
    A([Daily Timer Ends]) --> B[Display Quota and Debt]
    B --> C[Player Selects Payment]
    C --> D{Full Obligation Paid?}
    D -->|Yes| E[Deduct Coins]
    E --> F[Complete Day]
    F --> G[Start Next Day]
    D -->|No| H[Deduct Selected Payment]
    H --> I[Calculate Outstanding Debt]
    I --> J[Increase Existing Debt by 20%]
    J --> K[Add New Daily Quota]
    K --> L[Increment Debt Day]
    L --> M{Debt Day 3?}
    M -->|No| G
    M -->|Yes| N[Final Repayment Deadline]
    N --> O{Paid in Full?}
    O -->|Yes| F
    O -->|No| P[Run Failure]
```

**Debt formula:**

`Next Debt = Previous Debt × 1.2 + Current Quota − Payment`

The 20% increase applies only to outstanding debt carried from the
previous day. The new Quota is added without multiplication.

> Implementation note: the exact order of payment, debt interest, new
> Quota addition, and debt-day counting must be specified before
> implementation. The diagram is a conceptual flow.

## 3. Quota Extension Flow

``` mermaid
flowchart TD
    A([Quota Deadline]) --> B[Payment Phase]
    B --> C{Player Has Enough Coins?}
    C -->|Yes| D[Player Pays Required Amount]
    D --> E[Continue Run]
    C -->|No| F[Offer Extension]
    F --> G{Extensions Remaining?}
    G -->|No| H[Resolve Debt or Run Failure]
    G -->|Yes| I[Display Next Gem Cost]
    I --> J{Player Confirms?}
    J -->|No| H
    J -->|Yes| K[Spend Gems]
    K --> L[Add Half Day]
    L --> M[Continue Current Day]
    M --> N[Extension Timer Ends]
    N --> B
```

**Extension schedule:**

  Extension     Gem cost
  ----------- ----------
  1                   10
  2                   25
  3                   50
  4                   75
  5                  100

Maximum five extensions per Run. The counter resets at the beginning of
a new Run.

## 4. Factory Production Flow

``` mermaid
flowchart TD
    A([Factory Active]) --> B{Storage Full?}
    B -->|Yes| C[Stop Production]
    C --> D{Storage Space Available?}
    D -->|No| C
    D -->|Yes| E[Resume Production]
    B -->|No| E
    E --> F[Apply Production Speed]
    F --> G[Apply Production Value]
    G --> H[Add Raw Materials to Storage]
    H --> B
```

Factory production is independent of Run state and continues offline.
Production stops when storage is full.

## 5. Factory and Restaurant Interaction

``` mermaid
flowchart TD
    A([Restaurant Operating]) --> B{Enough Raw Materials?}
    B -->|Yes| C[Serve Customers]
    C --> D[Consume Raw Materials]
    D --> E[Generate Coins]
    E --> B
    B -->|No| F[Stop Sales]
    F --> G{Player Decision}
    G -->|Buy Supplies| H[Purchase from Supplier]
    H --> I{Enough Coins?}
    I -->|Yes| J[Add Raw Materials]
    I -->|No| F
    G -->|Factory Boost| K[Accelerate Production]
    K --> L{Materials Available?}
    L -->|Yes| M[Transfer Factory Inventory]
    L -->|No| F
    G -->|Go Offline| N[Wait for Factory Production]
    N --> L
    J --> A
    M --> A
```

The Factory transfer action moves all available Factory inventory to the
Restaurant in one action. The player must manually choose whether to buy
supplies, use Factory Boosts, or wait.

## 6. Boost Activation and Lifecycle

``` mermaid
flowchart TD
    A([Select Boost]) --> B[Check Active Boost Type]
    B --> C{Same Type Already Active?}
    C -->|Yes| D[Activation Unavailable]
    C -->|No| E[Choose Coins or Gems]
    E --> F[Pay Cost]
    F --> G[Activate Boost]
    G --> H{Boost Category}
    H -->|Factory| I[Timer Continues Online and Offline]
    H -->|Restaurant| J[Timer Runs Online]
    I --> K{Run Ends?}
    J --> K
    K -->|No| L[Continue Boost]
    L --> K
    K -->|Yes| M[Remove Active Boost]
```

Rules:

-   One active Boost per effect type.
-   Different Boost types can be active simultaneously.
-   Factory Boost timers continue offline.
-   Restaurant Boost timers pause offline.
-   All active Boosts are removed at the end of a Run.

## 7. Research Progression Flow

``` mermaid
flowchart TD
    A([Run Ends]) --> B[Calculate Progress]
    B --> C[Calculate Research Point Reward]
    C --> D[Add Research Points]
    D --> E[Open Research Tree]
    E --> F[Select Permanent Upgrade]
    F --> G{Enough Research Points?}
    G -->|No| H[Cannot Purchase]
    G -->|Yes| I[Deduct Research Points]
    I --> J[Apply Permanent Upgrade]
    J --> K[Start Next Run]
```

Research upgrades affect future Runs and persist between Runs.

## 8. Important State and Data Concepts

### Run State

-   Current day.
-   Current Quota.
-   Current Coins.
-   Outstanding debt.
-   Debt day count.
-   Last successfully completed day without debt.
-   Number of extensions used.
-   Active Boosts.
-   Restaurant inventory.

### Factory State

-   Current raw material inventory.
-   Storage capacity.
-   Production Speed.
-   Production Value.
-   Temporary upgrades.
-   Permanent upgrades.
-   Active Factory Boosts.

### Persistent State

-   Gems.
-   Research Points.
-   Research Tree unlocks.
-   Permanent Factory upgrades.
-   Permanent Restaurant upgrades.
-   Factory raw material inventory.

### State Separation

Run-level state resets when a Run ends. Factory inventory and permanent
progression persist. Gems and Research Points are also persistent
currencies.

## 9. Implementation Notes

The diagrams describe intended gameplay behavior, not a finalized
technical architecture.

The following require additional specification:

-   Exact timing and ordering of Quota and debt calculations.
-   How partial payments are stored and displayed.
-   Whether payment is allowed only at the end of a day or at other
    times.
-   Handling of Gems during extension confirmation.
-   Offline timestamp and production calculation.
-   Storage overflow and production rounding.
-   Exact Boost effect interactions across different categories.
-   Run-end cleanup and persistent state saving.
