# 14 — Gameplay: PvE Trials & PvP Logic Duel

## 1. Principle

Gameplay must reward understanding and effective construction, not glyph count, visual beauty, reflexes, or grind level. All spell effects must be resolved by the same Magic Runtime used in Research mode.

## 2. PvE: Trials

Trials are structured problem-solving scenarios. Each trial defines:
- learning objective;
- initial world state;
- target goal;
- constraints;
- available ontology/ruleset subset;
- resource budget;
- optional hints;
- accepted outcome conditions;
- evaluation rubric.

Suggested progression:
1. First Principles — glyph recognition and input/output.
2. Material Studies — types, properties, and observation.
3. Force Studies — operations and parameters.
4. Composition — sequential and parallel graph composition.
5. Conditional Arts — conditions/branching.
6. Repetition — bounded loops and termination.
7. Spatial Research — coordinate mappings and constraints.
8. Complex Constructs — subgraphs and modularity.
9. Mastery Trials — optimization, debugging, and multi-constraint problems.

Boss encounter is a complex system/puzzle with phases and changing conditions, not just a high-HP enemy.

## 3. PvP: Logic Duel

Recommended first competitive format: **turn-based symmetric duel**. Both players receive the same initial state, resources, ruleset version, and objective context. They construct a spell within a turn budget. A later mode may introduce counterspell or asymmetric roles.

Modes:
- Direct Duel: solve opposing objectives against the same arena rules.
- Counterspell: analyze a committed public construction and build a legal counter.
- Resource Challenge: optimize outcome under equal budgets.
- Collaborative Research: players co-author a composite construction.

## 4. Damage model

Use stylized **Ward Integrity / Construct Integrity** rather than realistic bodily injury. A spell may weaken a barrier, disable an arena mechanism, or alter a fictional construct. No gore or real-world attack mechanics.

Damage is derived from state changes produced by runtime and duel scenario rules. Do not calculate damage from glyph count.

Conceptual flow:

```text
Spell IR
 -> Magic Runtime outcome
 -> Arena interaction rules
 -> Ward/Construct state delta
 -> Round result
```

Duel layer may score goal achievement, stability, efficiency, and adaptation, but it cannot invent a magic effect absent from runtime.

## 5. Fairness

- deterministic ruleset and simulation version;
- mirrored starting conditions;
- turn-based timing in initial competitive mode;
- equal resource budgets;
- drawing assistance cannot create gameplay advantage beyond precision parity;
- replayable match logs;
- no pay-to-win glyph/operator access in ranked mode;
- no match ranking until outcome reproducibility and exploit tests pass.

## 6. Scoring

Do not finalize numeric weights before playtesting. Separate:
- objective completion (hard gate);
- runtime effect (actual world-state delta);
- resource efficiency;
- stability/duration;
- constraint compliance.

A solution that fails the objective cannot win solely because it is visually complex. Simple, efficient solutions must remain competitive.

## 7. PvP release gate

- ruleset snapshots immutable per match;
- deterministic replay tests;
- exploit/fuzz tests;
- balance fixtures for common strategy families;
- disconnect/reconnect behavior;
- spectator/replay view;
- fairness review of recognition and drawing input.

## 8. Avoid scope inflation

PvP is not part of the first vertical slice. First prove the engine in solo research and PvE. Competitive play is an engine consumer, not a reason to compromise ontology design.
