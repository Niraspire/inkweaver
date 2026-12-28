# ADR-0002: Deterministic Runtime First

- Status: Accepted (initial)
- Date: 2026-12-28

## Context

Research, PvE evaluation, replay, and PvP fairness memerlukan hasil yang dapat direproduksi.

## Decision

Simulation/runtime pertama harus deterministik untuk input state, IR, seed, dan version tuple yang sama. Randomness hanya boleh melalui seeded RNG yang dicatat.

## Consequences

Positive: debugging, replay, tests, dan duel fairness lebih mudah.  
Negative: simulasi bebas/chaotic dibatasi pada tahap awal; real-time emergent physics dapat datang kemudian sebagai mode non-ranked.
