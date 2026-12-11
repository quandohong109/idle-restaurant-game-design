# Design Rationale

**Project:** Idle Restaurant Management\
**Document version:** 1.0 -- Concept Design

This document explains the reasoning behind the major gameplay systems
and the trade-offs considered during their design.

## 1. Run-Based Progression

### Design decision

The game uses Runs consisting of multiple operating days. Each day
introduces a Quota that the player must pay. At the end of a Run,
players receive Research Points that can be used for permanent
progression.

### Rationale

A Run-based structure creates a clear short-term objective while
maintaining long-term progression.

Without Runs, Restaurant upgrades could accumulate indefinitely, making
early-game challenges irrelevant. Runs allow the game to introduce
increasing difficulty while preserving a sense of permanent improvement
through Research.

### Trade-offs

-   Players lose Run-level Coins and active Boosts when a Run ends.
-   Players retain permanent Research progression.
-   Factory inventory remains persistent, creating continuity between
    Runs.

This separation gives each Run meaningful stakes without making every
failure feel like a complete reset.

## 2. Quota as a Financial Obligation

### Design decision

Quota is a required payment at the end of each day, rather than a
cumulative revenue target. Players manually select how many Coins to
pay.

### Rationale

A revenue target only measures how much money the player has generated.
A payment requirement also considers how the player manages available
resources.

Players must decide how much money to reserve for Quota and how much to
invest in Restaurant upgrades, Factory improvements, and Boosts.

This creates an economic trade-off between short-term growth and meeting
mandatory payments.

### Trade-offs

-   Spending Coins on upgrades can delay Quota completion.
-   Players may need to postpone upgrades to preserve liquidity.
-   The player must understand the difference between generated revenue,
    current Coins, and required payment.

The payment system therefore needs clear UI feedback.

## 3. Online-Only Daily Timer

### Design decision

Daily operating time advances only while the player is online. Factory
production continues independently, including while the player is
offline.

### Rationale

This design separates active gameplay from idle production.

Players are not punished for leaving the game. They can return later to
find additional Factory resources, while the Restaurant's daily deadline
remains unchanged during offline periods.

The player controls when to spend active time operating the Restaurant.

### Trade-offs

-   The game does not progress through daily deadlines while offline.
-   Players can pause their Run by leaving the game.
-   Factory production is limited by storage capacity, preventing
    unlimited offline accumulation.

This approach supports flexible play sessions and reduces pressure to
keep the game open.

## 4. Separate Factory and Restaurant Systems

### Design decision

The Factory and Restaurant are independent systems. The Factory produces
one common raw material. The Restaurant consumes that material to
generate Coins.

Factory inventory persists between Runs, while Restaurant inventory
resets.

### Rationale

The Factory provides a persistent idle progression layer, while the
Restaurant provides active Run-based gameplay.

This separation creates two different progression rhythms:

-   **Factory:** long-term production and offline accumulation.
-   **Restaurant:** short-term operations, spending decisions, and Quota
    management.

The player can invest in Factory upgrades to improve future Runs without
removing the challenge of managing the Restaurant.

### Trade-offs

-   Factory storage must be balanced against Restaurant consumption.
-   A full Factory warehouse stops production.
-   The player must transfer inventory to the Restaurant.
-   External suppliers provide an alternative when Factory resources are
    insufficient.

The Factory should remain useful without making external purchases or
Restaurant resource management irrelevant.

## 5. One Common Raw Material

### Design decision

The game uses only one type of raw material, with no individual recipes
or ingredient requirements for different products.

### Rationale

A single resource reduces management complexity and keeps the main focus
on Restaurant progression, financial decisions, and Quota pressure.

It also makes Factory production and Restaurant consumption easier to
understand and balance.

### Trade-offs

-   The game has fewer resource-management dimensions.
-   Different Restaurant products cannot require different ingredients.
-   Variety must come from other systems, such as prices, customer
    behavior, service speed, and upgrades.

This is an intentional simplification rather than an incomplete crafting
system.

## 6. Factory Storage as an Offline Limit

### Design decision

Factory production stops when storage is full. Storage capacity
determines the maximum amount of offline production that can be
accumulated.

### Rationale

Unlimited offline production would allow players to accumulate excessive
resources without interacting with the game.

A storage limit creates a natural return incentive: players benefit from
collecting resources before the warehouse fills up.

### Trade-offs

-   Larger storage provides greater offline convenience.
-   Production upgrades may cause storage to fill more quickly.
-   Players must balance Production Speed, Production Value, and Storage
    Capacity.

The three attributes provide distinct upgrade paths.

## 7. Production Speed and Production Value

### Design decision

Factory production is divided into two independent attributes:

-   **Production Speed:** how frequently the Factory produces.
-   **Production Value:** how much it produces per cycle.

### Rationale

These attributes allow players to improve production in different ways.

A Speed-focused Factory produces more frequently, while a Value-focused
Factory produces larger quantities per cycle. This provides more variety
in permanent and temporary upgrades.

### Trade-offs

Both attributes can increase total production significantly when
combined. Their costs and effects must be balanced together with storage
capacity.

## 8. Debt as a Recovery Mechanism

### Design decision

Players can make partial Quota payments. Unpaid amounts become debt.

`Next Debt = Previous Debt × 1.2 + Current Quota − Payment`

Existing debt increases by 20% each debt day, and the next day's normal
Quota is added.

Players can remain in debt for up to three consecutive debt days. The
third debt day requires full repayment.

### Rationale

A strict all-or-nothing Quota system could cause a Run to end because of
a temporary cash shortage.

Debt provides a limited recovery opportunity. Players can sacrifice some
future financial flexibility to continue operating.

The 20% increase creates pressure to resolve debt instead of allowing it
to remain indefinitely.

### Trade-offs

-   Debt can grow rapidly if the player makes insufficient payments.
-   New Quotas continue accumulating while in debt.
-   Players must balance repayment against operational spending.
-   The three-day limit prevents indefinite debt accumulation.

The system creates a meaningful risk-reward decision without immediately
ending a Run after one missed payment.

## 9. Premium Quota Extensions

### Design decision

Players can spend Gems to extend the current day by half a day. The
extension cost increases with each use, and each Run allows a maximum of
five extensions.

  Extension         Cost
  ----------- ----------
  1              10 Gems
  2              25 Gems
  3              50 Gems
  4              75 Gems
  5             100 Gems

### Rationale

Extensions provide a premium recovery option for players who want more
time to earn enough Coins.

The increasing cost discourages repeated use while keeping the first
extension relatively accessible. A limited number of extensions per Run
prevents unlimited deadline extension.

### Trade-offs

-   Players can spend Gems to avoid immediate failure.
-   Repeated extensions become increasingly expensive.
-   Premium spending can provide a substantial advantage.

The game should remain completable without purchasing Gems.

## 10. Boost Payment Options

### Design decision

The same Boost can be purchased with either Coins or Gems, with
identical effects and duration.

### Rationale

Coins and Gems represent different opportunity costs.

Using Coins means sacrificing resources that could otherwise fund
upgrades or supplier purchases. Using Gems allows players to activate
the same Boost without reducing their Run-level Coins.

This creates a premium acceleration option without requiring a separate,
stronger paid version of each Boost.

### Trade-offs

-   Players who spend Gems can preserve more Coins for upgrades.
-   Players who do not spend Gems can still obtain the same Boost
    effects.
-   Boost pricing must preserve meaningful choices between Coins and
    Gems.

Gems are not directly convertible into Coins.

## 11. Boost Stacking Rules

### Design decision

Different Boost categories can operate simultaneously, but the same
Boost type cannot be activated more than once at the same time.

### Rationale

This allows players to accumulate different temporary advantages and
activate them together for a strong period of progression.

At the same time, preventing duplicate activation of the same type
avoids unlimited stacking of a single effect.

### Trade-offs

-   Players can create powerful combinations.
-   Boost timing becomes strategically important.
-   Different Boost effects may interact in unexpected ways.

The combined effect of different Boost categories should be tested for
balance.

## 12. Different Offline Rules for Factory and Restaurant Boosts

### Design decision

Factory Boost timers continue while offline. Restaurant Boost timers
pause while offline.

### Rationale

Factory production is designed as an idle system. Its Boosts should
remain active even when the player is not present.

Restaurant Boosts are designed to improve active operations. Pausing
them offline prevents their duration from being consumed when the player
cannot benefit from them.

### Trade-offs

The two systems have different timer behavior, so the UI must
communicate this distinction clearly.

Factory Boosts may also continue expiring when the warehouse is full.
This is consistent with the decision that Factory Boost duration always
advances.

## 13. Boost Reset Between Runs

### Design decision

All active Boosts are removed when a Run ends.

### Rationale

Boosts are intended to be temporary advantages within a Run, not
permanent progression.

Removing active Boosts prevents players from carrying temporary effects
into a new Run and preserves the distinction between temporary and
permanent upgrades.

### Trade-offs

Players may lose remaining Boost duration when a Run ends. This must be
communicated clearly before players activate Boosts, especially when a
Run is close to ending.

## 14. Research Tree

### Design decision

Research Points provide permanent upgrades across Runs. Research
includes early-game improvements, late-game unlocks, global bonuses, and
Factory improvements.

### Rationale

Research gives players a reason to continue playing after a Run ends. It
also allows long-term progression to compensate for increasing
difficulty.

Factory Research is particularly important because it improves the
persistent production system and can provide a stronger starting
inventory in future Runs.

### Trade-offs

Permanent upgrades can reduce difficulty over time. Research costs and
unlock requirements must be designed so that progression remains
meaningful without making later Runs trivial.

## 15. Design Risks and Validation

  -----------------------------------------------------------------------
  Risk                    Why it matters          Validation
  ----------------------- ----------------------- -----------------------
  Quota grows too quickly Runs may become         Simulate daily income
                          frustrating or too      and payment
                          short                   requirements

  Debt grows too          One missed payment may  Simulate partial
  aggressively            cause unavoidable       payment strategies
                          failure                 

  Factory becomes too     Persistent inventory    Test Factory output
  powerful                may trivialize early    against Restaurant
                          Runs                    consumption

  Factory storage fills   Offline progression may Test different storage
  too quickly             feel ineffective        and production
                                                  combinations

  Supplier purchases are  Factory becomes         Compare supplier cost
  too cheap               unnecessary             with Factory production

  Supplier purchases are  Players may feel forced Test resource shortages
  too expensive           to wait or pay Gems     

  Boost combinations are  Players may skip        Test combined effects
  too powerful            meaningful progression  

  Gems become mandatory   Free progression may    Test Runs without
                          feel artificially       premium purchases
                          restricted              

  Research becomes too    Late-game challenges    Test progression over
  strong                  may disappear           multiple Runs
  -----------------------------------------------------------------------

## 16. Summary

The design prioritizes three interconnected experiences:

1.  **Active financial management:** Players operate the Restaurant and
    decide how to allocate Coins.
2.  **Persistent idle production:** The Factory supplies raw materials
    and continues progressing offline.
3.  **Long-term roguelite progression:** Daily Quotas create pressure,
    while Research provides permanent improvements across Runs.

The main design challenge is balancing these systems so that players
have meaningful choices without feeling forced to spend premium currency
or wait unnecessarily.
