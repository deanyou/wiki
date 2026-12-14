---
layout: default
title: Poteto Vocabulary
parent: Agent Tooling
nav_order: 2
---

# Poteto Vocabulary: What You Can Say Is What You Can Ask For

> 中文版：[poteto 词汇：你能说出的，才是能要到的](../../agents/poteto-vocabulary.md)

One rule: **words set the ceiling of your imagination**. The more words, concepts, and mental models you hold, the more clearly you can describe your vision — and the more you can ask an agent to build. A precise word removes guessing. A vague description gets a generic default.

> know more words/concepts/mental models = you can describe your vision more clearly — @poteto, 2026-12-14

## How to learn them

Three words a day, 39 words in 13 days. Then start again from the top. Each word has three parts: the English term, one plain-language line, and one line you can paste into a prompt.

## List 1: 12 precise engineering words

Source: @poteto's post of 2026-12-12, captioned "You can only ask for what you can imagine." Plain-language notes follow Mingjian Shao's write-up.

### Game feel

| Word | Plain meaning | How to use it |
|---|---|---|
| **coyote time** | A jump pressed a moment after you leave the ledge still counts. | `Add 100ms of coyote time to the jump` |
| **hitstop** | The action freezes for a few frames when a hit lands, so it feels heavy. | `Add 3 frames of hitstop on hit` |
| **impact frame** | One or two frames at impact, drawn in an exaggerated way: white flash, silhouette, heavy outlines. | `Add an impact frame on critical hits` |

### Interaction

| Word | Plain meaning | How to use it |
|---|---|---|
| **perceived latency** | How long the user feels they waited. A skeleton screen or a clear progress bar makes the same wait feel shorter. | `Lower perceived latency on this page with a skeleton screen` |
| **optimistic UI** | The heart turns red the moment you tap like, without waiting for the server. If the server fails, it rolls back and tells the user. | `Make likes optimistic UI, rolling back and notifying on failure` |
| **graceful degradation** | When one part breaks, the whole still works, just a bit worse. A failed image falls back to text. | `Degrade gracefully when the image host is down` |
| **progressive disclosure** | Show the common controls first. Tuck "Advanced" away until someone asks for it. | `Use progressive disclosure on the settings page` |
| **information scent** | Like a dog follows a smell, a user should guess from a button or link label what is behind it. | `Check the information scent of the navigation` |

### System guarantees and logic traps

| Word | Plain meaning | How to use it |
|---|---|---|
| **liveness** | Whatever should happen eventually does. The system never gets stuck for good. Every queued job gets its turn. | `Prove this scheduler satisfies liveness: every queued job eventually runs` |
| **deadlock freedom** | Two people each hold one chopstick and wait for the other. Neither eats. Deadlock freedom means that standoff never happens. | `Prove this lock ordering is deadlock-free` |
| **linearizability** | When many people read and write the same data at once, each operation looks as if it happened in a single instant between its start and finish, in real-time order. A read that starts after a write finishes sees that value or a newer one, never an older one. | `This key-value store must be linearizable` |
| **vacuously true** | "All my unicorns are pink" is logically true, because I have no unicorns. In tests, it is an assertion that passes over an empty list and checks nothing. The most useful of the twelve: use it today. | `Look for vacuously true tests` |

## List 2: 29 words to yell at the swarm

Source: @poteto's rageprompt of 2026-12-13 ("some words to yell at the swarm"). Coyote time already appears in list 1, so this list adds 28 new words.

### Shooter feel

| Word | Plain meaning | How to use it |
|---|---|---|
| **favor the shooter** | When a hit is a close call, count it as a hit. The shooter should feel "that should have hit." | `Favor the shooter on edge hits` |
| **bullet magnetism** | Bullets bend slightly toward the target. Near-enough aim still hits. | `Add slight bullet magnetism` |
| **hit confirmation** | The moment a hit lands, say so clearly: sound, damage number, flash. A hit with no feedback feels like a miss. | `Give clear hit confirmation right away` |

### Movement feel

| Word | Plain meaning | How to use it |
|---|---|---|
| **air strafing** | You can change direction in the air. A jump is not a fixed parabola. | `Make air strafing responsive` |
| **momentum preservation** | Jumps, landings, and turns do not throw speed away for no reason. Speed is earned; do not reset it on landing. | `Keep momentum on landing, do not zero the speed` |
| **input buffering** | A key pressed early is stored and runs when the current action ends. A jump pressed half a beat early should not be swallowed. | `Buffer inputs pressed 100ms early` |

### World readability

| Word | Plain meaning | How to use it |
|---|---|---|
| **silhouette readability** | You can tell friend from foe, and tell what a thing is, from its outline alone — even far away. | `Enemies must read clearly by silhouette at distance` |
| **sightlines** | The sight lines on key paths stay open. Cover should not block what the player most needs to see. | `Check sightlines on the main path` |
| **visual weenies** | Small eye-catching things in the distance that pull the player in a direction. Without them, the player does not know where to go. | `Place visual weenies along the route to guide direction` |
| **the 40 second rule** | In an open world, show something new every 40 seconds. Otherwise the player gets bored and drifts off. | `Check the 40 second rule: something new every 40 seconds` |

### System depth

| Word | Plain meaning | How to use it |
|---|---|---|
| **systemic interactions** | Fire, oil, electricity, and water act on each other and create play the designers never wrote down. Depth lives where systems bite each other. | `Let fire, oil, and electricity interact systemically` |
| **AI director** | It reads the player's state and tunes pace and difficulty: press harder when the player is doing well, ease off when the player suffers. | `Add an AI director that tunes difficulty to player state` |
| **loot gradient** | Loot runs from poor to great in steps. Hand out the best first and nothing is left to hope for. | `Layer loot by gradient, do not give the best first` |
| **variable ratio rewards** | A reward comes after a random number of tries, like a slot machine. Not knowing which pull pays keeps people pulling. | `Use variable ratio rewards for rare drops, not a fixed count` |
| **pity timer** | After a long dry spell, raise the odds. Even the unluckiest player has a floor and never walks away empty-handed forever. | `Add a pity timer that raises the drop rate after dry spells` |
| **economy sink** | It drains extra currency out of the game to stop inflation. An economy that only takes in will break. | `Add an economy sink to drain excess currency` |
| **encumbrance** | Carry more and you move slower and do less. Weight must cost something real, or everyone is a walking warehouse. | `Make encumbrance cost something real` |
| **rubber banding** | The player behind gets help and the player ahead gets held back, like a rubber band. A match that never goes one-sided stays worth watching. | `Add rubber banding for the losing side` |
| **oneshot protection** | At full health, one hit cannot kill you. A death with no chance to react only makes people quit. | `Add oneshot protection: full health cannot die in one hit` |

### Immersion

| Word | Plain meaning | How to use it |
|---|---|---|
| **sound occlusion** | Sound behind a wall is muffled and quieter. A gunshot should not sound like it is next to your ear. | `Occlude gunshots behind walls` |
| **audio prioritization** | Important sounds cover less important ones. Explosions outrank footsteps. Ears need a pecking order too. | `Prioritize explosions over footsteps` |
| **audio ducking** | At a key moment, push the background sound down. When a voice line or a story beat plays, the music steps aside. | `Duck the music while voice lines play` |
| **diegetic UI** | The interface lives inside the world, not on top of the screen. Health shown on the character feels more real than a bar in the corner. | `Make health a diegetic UI on the character` |
| **active ragdolls** | Bodies that fall react with real physics. Do not let them drop like stiff boards. | `Use active ragdolls for falls, not stiff boards` |
| **weight transfer** | The weight of a move follows the body. Turns and braking need a sense of weight shifting, or the motion feels like floating. | `Make weight transfer follow the turn, do not float` |
| **drift forgiveness** | Give drifting a wider margin for error. Half a second of forgiveness turns "hard to use" into "fun." | `Widen drift forgiveness by half a second` |
| **invisible tutorial** | The tutorial hides inside the play. The player learns and never notices someone taught them. | `Teach with an invisible tutorial, not a manual` |

## Sources

- @poteto, 2026-12-12, "12 precise engineering words" post (plain-language notes follow Mingjian Shao's write-up, mjshao.fun)
- @poteto, 2026-12-13, rageprompt (29 words)
- @poteto, 2026-12-14, "i was being genuine btw" post
- Coyote time appears in both lists. After dedup, the two lists hold 39 words.
