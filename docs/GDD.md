# Game Design Document (GDD)

**Project:** Idle Restaurant Management\
**Document version:** 2.0 -- Concept Design\
**Status:** Draft

## 1. Game Overview

### 1.1 Concept

A mobile idle restaurant management game combining incremental
progression, resource management, and roguelite-style Runs.

Players manage a restaurant, improve its operations, produce and manage
raw materials through a separate Factory, and meet increasingly
demanding daily Quotas.

Each Run represents a series of operating days. Players must earn and
manage Coins carefully to meet daily financial obligations. Failure to
meet a Quota can lead to debt, while premium currency (Gems) provides
limited opportunities to extend the available time.

At the end of a Run, players receive Research Points (RP), which are
used to unlock permanent upgrades and improve future Runs.

### 1.2 Core Design Pillars

-   **Idle progression:** Players make progress through active play and
    offline Factory production.
-   **Resource management:** Coins, raw materials, storage capacity, and
    time must be managed carefully.
-   **Strategic decisions:** Players choose between upgrading,
    purchasing supplies, activating Boosts, paying Quotas, or accepting
    debt.
-   **Roguelite progression:** Each Run provides temporary progression,
    while Research upgrades persist across Runs.
-   **Optional premium acceleration:** Gems provide convenience and
    acceleration without being directly convertible into Coins.

### 1.3 Currencies and Resources

  -----------------------------------------------------------------------
  Currency/resource       Purpose                 Persistence
  ----------------------- ----------------------- -----------------------
  Coins                   Restaurant upgrades,    Resets between Runs
                          temporary Factory       
                          upgrades, supplier      
                          purchases, Coin Boosts, 
                          and Quota payments      

  Gems                    Premium Boosts, Quota   Persists between Runs
                          extensions, and         
                          additional Puzzle       
                          attempts                

  Research Points (RP)    Permanent Research Tree Persists between Runs
                          upgrades                

  Raw Materials           Restaurant operations   Factory inventory
                          and sales               persists; Restaurant
                                                  inventory resets
  -----------------------------------------------------------------------

Gems cannot be converted directly into Coins.

## 2. Core Gameplay Loop

1.  Start a new Run.
2.  Load permanent Research upgrades and persistent Factory inventory.
3.  Operate and upgrade the Restaurant.
4.  Produce or transfer raw materials from the Factory.
5.  Earn Coins through Restaurant sales.
6.  Manage Coins between upgrades, Boosts, supplies, and Quota payments.
7.  Pay the daily Quota before the deadline.
8.  Progress to the next day or manage outstanding debt.
9.  Continue until the Run ends.
10. Receive Research Points and purchase permanent upgrades.
11. Start another Run with improved permanent progression.

## 3. Restaurant Management

### 3.1 Restaurant Operations

The Restaurant is the primary active gameplay system. It generates Coins
by serving customers and selling products. Players improve its
performance through upgrades and temporary Boosts.

Potential upgrade categories include:

-   Customer quantity and arrival rate.
-   Selling price.
-   Service speed.
-   Revenue and other operational bonuses.

Exact upgrade categories, levels, and numerical effects are TBD.

### 3.2 Raw Material Consumption

The Restaurant uses one common type of raw material. There are no
individual recipes or separate ingredient requirements for different
products.

Raw material consumption follows a shared rule across Restaurant sales.
The exact consumption rate is TBD.

### 3.3 Insufficient Raw Materials

When the Restaurant runs out of raw materials:

-   Restaurant sales stop.
-   The player can purchase raw materials from an external supplier
    using Coins.
-   The player can activate Factory Boosts to accelerate production.
-   The player can go offline and wait for Factory production.

The game does not automatically purchase external supplies. If the
player cannot afford external supplies, the Restaurant remains unable to
sell until more raw materials become available.

## 4. Factory System

### 4.1 Overview

The Factory is a separate production system that continuously produces
the game's single raw material. Unlike the Restaurant, the Factory is
not tied to the current Run.

### 4.2 Production Attributes

Factory production has three main parameters:

-   **Production Speed:** Determines how frequently production occurs.
-   **Production Value:** Determines how much raw material is produced
    per production cycle.
-   **Storage Capacity:** Determines the maximum amount of raw material
    that can be stored.

Production Speed and Production Value are separate upgrade attributes.

### 4.3 Storage and Transfer

-   Factory inventory persists between Runs.
-   The player can transfer all available Factory inventory to the
    Restaurant with one action.
-   When Factory storage reaches capacity, production stops.
-   Production resumes when storage becomes available.
-   Storage capacity also determines the effective maximum offline
    production time.

### 4.4 Offline Production

The Factory continues producing while the player is offline and after a
Run ends. Production stops when storage is full.

Factory Boost timers continue running even when the Factory cannot
produce because its storage is full.

### 4.5 Factory Upgrades

**Temporary upgrades** - Purchased using Coins during the current Run. -
Can affect Production Speed, Production Value, and Storage Capacity. -
Reset when the Run ends.

**Permanent upgrades** - Purchased using Research Points. - Persist
across Runs. - Can improve Production Speed, Production Value, and
Storage Capacity.

### 4.6 Starting Factory Inventory

A permanent Research upgrade can automatically fill Factory storage at
the beginning of each Run. The amount is limited by the current Factory
storage capacity.

## 5. Run and Daily Quota

### 5.1 Run Structure

A Run consists of multiple operating days. Each day has a fixed
duration, a required Quota, and a payment phase at the end of the day.

The day timer advances only while the player is online. Going offline
pauses the current day's timer. Factory production continues
independently.

### 5.2 Quota

Quota is a mandatory payment rather than a cumulative revenue target.

Players must accumulate and retain enough Coins to pay the required
amount. At the end of each day:

1.  The game displays the required payment.
2.  The player manually selects how many Coins to pay.
3.  The payment is deducted from the player's Coins.
4.  Paying the full amount completes the day.

Coins spent on upgrades, supplies, or Boosts do not count toward Quota
payment.

### 5.3 Debt System

If the player pays less than the required amount, the unpaid amount
becomes debt.

Existing debt increases by 20% when carried into the next debt
calculation. The new day's Quota is added at its normal value.

**Debt calculation:**

`Next Debt = Previous Debt × 1.2 + Current Quota − Payment`

Where:

-   `Previous Debt` is the outstanding debt carried from the previous
    day.
-   `Current Quota` is the new day's required payment.
-   `Payment` is the amount of Coins paid by the player.

Only existing debt receives the 20% increase. New Quota is not
multiplied.

### 5.4 Debt Duration

-   Debt can continue for a maximum of three consecutive debt days.
-   On the third debt day, the player must pay the entire outstanding
    obligation.
-   If the player cannot pay the full amount by the end of the available
    time, the Run ends.
-   Debt is cleared when the full outstanding obligation is paid.
-   New daily Quotas continue to be added while the player is in debt.

### 5.5 Quota Extension

Players can extend the current day by spending Gems. Each extension adds
half a day.

  Extension     Gem cost
  ----------- ----------
  1                   10
  2                   25
  3                   50
  4                   75
  5                  100

Rules:

-   A maximum of five extensions is allowed per Run.
-   The extension counter resets when a new Run begins.
-   Extensions can be used during normal days or debt days, including
    the third debt day.
-   The player must still satisfy the payment requirement after the
    extension expires.
-   The cost is determined by the number of extensions already used in
    the current Run.

### 5.6 Run Failure and Progress

A Run ends when the player fails to satisfy the required payment after
exhausting the available time and extension opportunities.

Progress is based on the last day successfully completed without debt.

Days spent in debt do not count toward completed-day Progress. If the
player successfully clears all debt, normal progression resumes and
subsequently completed days count toward Progress.

## 6. Boost System

### 6.1 Overview

Boosts provide temporary improvements to different game systems. Players
can purchase Boosts using either Coins or Gems.

The same Boost has the same effect and duration regardless of payment
currency.

Using Coins creates an opportunity cost because those Coins could
otherwise be used for Restaurant or Factory upgrades. Using Gems allows
players to obtain the same effect without spending Run Coins.

### 6.2 Boost Categories

Potential Boost types include:

-   Customer quantity.
-   Factory Production Speed.
-   Factory Production Value.
-   Restaurant selling price.
-   Restaurant service speed.
-   Other operational bonuses.

### 6.3 Stacking Rules

-   Different Boost types can be active simultaneously.
-   Only one Boost of each type can be active at a time.
-   The same Boost type cannot be activated multiple times concurrently.
-   Players can stockpile Boosts for later use.

### 6.4 Offline Behavior

  Boost system       Offline behavior
  ------------------ ------------------
  Factory Boost      Timer continues
  Restaurant Boost   Timer pauses

Factory Boosts continue consuming their duration even if storage is full
and production has stopped.

### 6.5 Run Reset

All active Boosts are removed when a Run ends. Boosts do not carry over
into the next Run.

The game must clearly communicate this rule when introducing Boosts and
when players activate them near the end of a Run.

## 7. Research System

### 7.1 Overview

Research Points are permanent progression currency earned at the end of
a Run. They are used to unlock and improve permanent upgrades that
affect future Runs.

### 7.2 Research Categories

**Early-game improvements** - Starting staff. - Starting Coins. - Early
upgrade discounts. - Free initial upgrades.

**Late-game improvements** - Bonuses unlocked or activated at specific
item or system levels. - Examples include selling price, service speed,
quality, and revenue bonuses.

**Global improvements** - General selling price. - Service speed. - VIP
customer chance. - Ingredient cost. - Other global operational bonuses.

**Factory improvements** - Production Speed. - Production Value. -
Storage Capacity. - Automatically filling Factory storage at the
beginning of a Run.

### 7.3 Persistence

Research upgrades remain unlocked across Runs.

Research Points cannot be purchased directly using Gems and are not
awarded through the Puzzle mini-game.

The exact Research Point reward formula and upgrade costs are TBD.

## 8. Puzzle Mini-game

The game includes a Puzzle mini-game as an additional activity.

Current design direction:

-   Players receive a limited number of attempts per day.
-   Additional attempts can be purchased using Gems.
-   Rewards include Coins and/or Boosters.
-   Rewards scale with Restaurant progression.
-   Rewards are capped to avoid trivializing daily Quotas.

Puzzle rewards do not include Research Points. Puzzle rules, reward
formulas, and attempt limits are TBD.

## 9. Economy and Monetization

### 9.1 Currency Roles

-   Coins support Run-level economic decisions.
-   Gems provide premium convenience and acceleration.
-   Research Points support permanent progression.
-   Raw Materials support Restaurant operations.

### 9.2 Monetization Principles

-   Gems are purchased using real money.
-   Gems are not directly exchangeable for Coins.
-   The same Boost can be purchased using either Coins or Gems.
-   Premium purchases should provide acceleration or convenience rather
    than mandatory progression.
-   Players should be able to complete Runs without purchasing Gems.

### 9.3 Rewarded Ads

Potential rewarded-ad placements include:

-   Doubling selected rewards.
-   Additional Puzzle attempts.
-   Other optional convenience rewards.

Forced advertising interruptions are not part of the preferred design
direction.

## 10. Offline Progression

The Factory is the primary offline progression system.

-   Factory production continues while offline.
-   Production is limited by storage capacity.
-   Factory production continues between Runs.
-   Restaurant Boost timers pause while offline.
-   Factory Boost timers continue while offline.
-   Daily Quota timers pause while offline.
-   The Restaurant does not continue normal sales while the player is
    offline.

## 11. Balance and Simulation

The following values require balancing and simulation:

-   Daily Quota progression.
-   Day duration.
-   Restaurant revenue per unit of time.
-   Raw material consumption.
-   Factory production rate.
-   Factory storage capacity.
-   External supplier prices.
-   Upgrade costs and effects.
-   Boost costs and durations.
-   Debt pressure.
-   Research Point rewards.
-   Puzzle rewards.

These values should be tested together because changes to one system can
significantly affect the others.

## 12. UX Principles

-   Display current Quota, outstanding debt, and payment requirements
    clearly.
-   Show the amount of Coins available for payment.
-   Let players choose their payment amount.
-   Clearly explain the 20% debt increase.
-   Display the current debt day and final repayment deadline.
-   Display remaining extension opportunities and the cost of the next
    extension.
-   Warn players that active Boosts are lost when a Run ends.
-   Display Factory storage capacity and estimated time until full.
-   Make Factory-to-Restaurant inventory transfer a single action.

## 13. Open Questions

1.  Exact daily Quota progression formula.
2.  Daily operating duration.
3.  Exact raw material consumption rate.
4.  External supplier pricing.
5.  Starting Coins and Factory inventory.
6.  Factory upgrade costs and effects.
7.  Research Point reward formula.
8.  Research Tree costs and unlock requirements.
9.  Boost durations, prices, and exact effects.
10. Puzzle rules and reward balancing.
11. Handling of excess Coins when a Run ends.
12. Detailed payment interaction and debt calculation timing.

## 14. Summary

The game combines active Restaurant management with persistent Factory
production and roguelite-style Runs.

The Restaurant generates Coins and consumes raw materials. The Factory
supplies those materials and continues operating offline, limited by
storage capacity.

Daily Quotas create financial pressure by requiring players to reserve
and manually pay Coins at the end of each operating day. Debt provides a
limited recovery opportunity, while Gems allow players to extend
deadlines.

Research Points provide permanent progression across Runs, creating a
long-term incentive to improve both Restaurant and Factory systems.
