# CPs - Carnivorous Plant Record

This repository is a living record of my carnivorous plant collection, growing
conditions, experiments, observations, and long-term cultivation data.

The goal is more than an inventory. This is meant to become a practical
knowledge base for what works, what fails, what changes over time, and what the
plants themselves seem to be saying through growth, stress, pitchers, dew,
color, dormancy, propagation, flowering, pests, and recoveries.

## What Belongs Here

- A current inventory of carnivorous plants.
- Plant-specific notes and care observations.
- A diary of what changed, when it changed, and what happened afterward.
- Environmental readings for temperature, humidity, light, and other sensor
  data as the setup evolves.
- Notes on media mixes, watering, lighting, airflow, feeding, dormancy,
  propagation, seed work, pests, and stress events.
- Species and genus profiles that combine research, measured conditions, and
  personal results.
- Experiments, hypotheses, outcomes, and lessons learned.

## Long-Term Vision

Over time, this repository may support an agent-assisted plant care system:

- reminders for watering, feeding, repotting, stratification, propagation,
  dormancy checks, and seed sowing
- recurring environmental summaries
- sensor-based alerts for temperature, humidity, and light
- species-specific care recommendations
- history-aware troubleshooting
- comparisons between successful and unsuccessful growing conditions
- structured plant records that can be queried later

The aim is to build a durable memory of the collection: what each plant needs,
what was tried, what happened, and what should be tried next.

## Initial Focus

The first phase is deliberately simple:

1. Record the plants in the collection.
2. Record where they are growing.
3. Record the environmental numbers that can be measured.
4. Record changes as diary entries.
5. Add structure only when it clearly helps.

Useful records come before perfect schemas.

## Starting Measurements And Notes

These notes come from the first planning conversation for this repository.

- `Nepenthes ampullaria`: currently being diagnosed for reluctance to pitcher.
  Important numbers to collect are humidity, temperature, PPFD at leaf height,
  and photoperiod. A practical starting light range for diagnosis is roughly
  `75-150 PPFD`, with warm lowland temperatures and high humidity.
- Forest-floor Drosera such as `Drosera schizandra` and `Drosera 'Andromeda'`
  are currently around `66 PPFD` and `80% RH`. At a 12-hour photoperiod, that
  is about `2.9 mol/m^2/day` DLI, which is a good low-light baseline.
- `Drosera 'Andromeda'` should be treated more like a shaded Queensland
  rainforest sundew than a high-light sundew. A reasonable working range is
  `50-100 PPFD`, with humidity high and temperatures kept moderate.
- Woolly sundews are thriving around `524 PPFD`, which is useful as a high-light
  calibration point but should not be generalized to shaded Drosera.
- The forked sundew is growing vigorously and should get its own measured light
  reading recorded as the data set matures.

## Possible Future Structure

```text
plants/
  drosera/
  nepenthes/
  heliamphora/
  sarracenia/
  darlingtonia/
  cephalotus/

diary/
  2026/

setups/
  tanks/
  shelves/
  outdoor-bog/
  lighting/
  water/

data/
  temperature/
  humidity/
  ppfd/
  sensors/

experiments/
  media-mixes/
  propagation/
  lighting-tests/
  dormancy/
```

## Guiding Principle

This is a working grower's notebook, not a polished encyclopedia.

The important thing is to capture observations while they are fresh: what
changed, when it changed, what the plant looked like before and after, what the
measured environment was, what seemed to happen, and what should be done
differently next time.
