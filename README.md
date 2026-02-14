# Force Kin — Tier-2 Specification

## Overview

**Force Kin** is a social/game platform built around on-chain kinship bonds with competitive and cooperative "force" mechanics. Users form family-like groups called "kinships" (3-12 members), pool resources, and leverage collective staking power for enhanced rewards, governance weight, and territorial competitions.

## Token

- **Name:** Force Kin
- **Symbol:** $KIN
- **Supply:** 1,000,000,000 (1 billion)
- **Chain:** Base (EVM)

### Token Utility

| Use Case | Description |
|----------|-------------|
| Bonding Rituals | Stake $KIN together to form/strengthen kinship bonds |
| Group Staking | Pool tokens for force multiplier bonuses |
| Governance | Weighted voting based on kinship size + loyalty |
| Quest Entry | Collective entry fees for kinship challenges |
| Inheritance Claims | Claim shares from inactive kin members |
| Territory Control | Stake to control/defend territories |

## Core Mechanics

### 1. Kinship Formation

Users form "kinships" — on-chain family units with shared resources and reputation.

**Formation Rules:**
- Minimum 3 members, maximum 12
- Founder stakes 10,000 $KIN as kinship bond
- Each new member must be vouched by 2+ existing members
- 24-hour bonding period before membership finalizes
- Kinship names are unique, on-chain registered

**Kinship Types:**
- **Bloodline:** Strict hierarchy, founder controls treasury
- **Council:** Democratic, majority vote on decisions
- **Commune:** Equal shares, no leader, consensus required

### 2. Bonding Mechanics

**Bonding Rituals:**
- Members stake $KIN into the kinship treasury
- Longer lock periods = higher loyalty multiplier (1x → 3x over 1 year)
- Combined stakes create "Force Level" — the kinship's power score

**Force Calculation:**
```
Force = Σ(member_stake × loyalty_multiplier × activity_score)
```

**Loyalty Rewards:**
- 7-day lock: 1.0x multiplier
- 30-day lock: 1.25x multiplier
- 90-day lock: 1.5x multiplier
- 180-day lock: 2.0x multiplier
- 365-day lock: 3.0x multiplier

### 3. Betrayal Mechanics

Leaving a kinship has consequences:

**Exit Penalties:**
- Within first 30 days: 25% of staked tokens burned
- 30-90 days: 15% burned
- 90-180 days: 10% burned
- 180+ days: 5% burned (minimum)

**Betrayal Events:**
- Leaving during an active quest: 50% penalty
- Joining rival kinship within 7 days: branded "Traitor" (visible on-chain)
- Traitor status: -50% rewards for 30 days

**Exile Mechanics:**
- Kinship can vote to exile a member (majority or consensus based on type)
- Exiled members lose 10% stake (distributed to remaining kin)
- Cannot rejoin same kinship for 90 days

### 4. Inheritance System

When members go inactive, their stake can be claimed:

**Inactivity Thresholds:**
- 30 days inactive: Warning status (visible to kinship)
- 60 days inactive: "Dormant" — no voting rights
- 90 days inactive: Inheritance eligible

**Claiming Process:**
- Any kinship member can initiate inheritance claim
- 7-day waiting period for dormant member to contest
- If uncontested: stake distributed proportionally to active members
- If contested: member returns to active, 10% penalty for false alarm

### 5. Competitive Modes

**Territory Wars:**
- Global map with claimable territories
- Kinships stake $KIN to claim/defend territories
- Territory holders earn passive yield (0.5% daily from territory pool)
- Attacks require staking 1.5x defender's stake
- 48-hour battle period, winner determined by total stake + force multiplier

**Kinship Tournaments:**
- Weekly/monthly bracket competitions
- Entry fee: 1,000 $KIN per kinship member
- Tasks: collective quests, PvP challenges, resource races
- Prize pool: 70% to winner, 20% to runner-up, 10% protocol

**Leaderboards:**
- Top Force kinships
- Highest loyalty (average member tenure)
- Most territories held
- Tournament wins

### 6. Cooperative Modes

**Group Quests:**
- Daily/weekly challenges requiring collective action
- Example: "Kinship must stake 100,000 $KIN total within 24h"
- Rewards distributed based on individual contribution + kinship bonus

**Resource Pooling:**
- Kinship treasury earns yield on pooled $KIN
- Higher force level = better yield rates (base 5% APY → 15% at max force)
- Treasury can fund member activities, quest entries, territory attacks

**Alliance System:**
- Kinships can form alliances (max 3 kinships)
- Alliances share 10% of each kinship's territory yield
- Alliance force = sum of all kinship forces (for mega-territories)

### 7. Social Graph

**Visualization:**
- Interactive kinship network graph
- See connections, alliances, rivalries
- Historical data: past kinships, betrayals, alliances

**Reputation Metrics:**
- Loyalty score (based on tenure, no betrayals)
- Contribution score (quests completed, resources contributed)
- Leadership score (successful exile votes, quest completions as leader)

## Progression System

### Tiers

| Tier | Title | Requirements |
|------|-------|--------------|
| 1 | Orphan | No kinship membership |
| 2 | Kin | Active kinship member, 7+ days |
| 3 | Elder | 90+ days in kinship, 10+ quests completed |
| 4 | Patriarch/Matriarch | Kinship founder OR 180+ days with leadership role |
| 5 | Dynasty Founder | Founded kinship with 10+ members, 3+ tournament wins |

### Tier Benefits

| Tier | Benefit |
|------|---------|
| Orphan | Basic access, can join kinships |
| Kin | Quest participation, 5% fee discount |
| Elder | Can vouch for new members, 10% fee discount, governance voting |
| Patriarch | Can found new kinships, 15% fee discount, proposal creation |
| Dynasty Founder | 25% fee discount, exclusive tournaments, custom kinship badges |

## Anti-Gaming Measures

- **Sybil Resistance:** Minimum stake to join kinship (1,000 $KIN), vouching requirement
- **Collusion Prevention:** Random quest assignments, hidden territory attack timing
- **Betrayal Economics:** Penalties make coordinated manipulation expensive
- **Activity Requirements:** Dormant detection prevents stake parking

## Revenue Model

| Source | Fee |
|--------|-----|
| Kinship Formation | 10,000 $KIN (50% burned, 50% treasury) |
| Territory Claims | 5% of staked amount |
| Tournament Entry | 10% of total pool |
| Inheritance Claims | 5% of claimed amount |
| Betrayal Burns | 100% burned |

## Technical Architecture

### Smart Contracts

1. **KinshipRegistry.sol** — Kinship creation, membership, voting
2. **ForceBonding.sol** — Staking, loyalty multipliers, force calculation
3. **TerritoryControl.sol** — Territory map, claims, battles, yields
4. **InheritanceManager.sol** — Inactivity tracking, claim processing
5. **QuestEngine.sol** — Quest creation, validation, reward distribution
6. **KINToken.sol** — ERC-20 with burn mechanics

### Indexer Requirements

- Real-time kinship membership changes
- Force level calculations (updated hourly)
- Territory ownership and yield tracking
- Inactivity monitoring for all members
- Historical betrayal/loyalty data

### Frontend Features

- Kinship dashboard with member stats
- Interactive territory map
- Quest board with filtering
- Social graph visualization
- Real-time battle tracker

## Launch Strategy

### Phase 1: Foundation (Weeks 1-2)
- Token launch on Base
- Kinship formation enabled
- Basic bonding mechanics

### Phase 2: Competition (Weeks 3-4)
- Territory system launch
- First tournament announced
- Alliance formation enabled

### Phase 3: Expansion (Weeks 5-8)
- Advanced quest system
- Inheritance mechanics
- Full social graph

## Success Metrics

- Daily Active Kinships (DAK)
- Average kinship size
- Territory flip rate
- Token stake ratio (staked / circulating)
- Betrayal rate (target: <5% monthly)
- Tournament participation rate
