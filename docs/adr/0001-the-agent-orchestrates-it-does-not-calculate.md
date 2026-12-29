# 0001. The agent orchestrates; it does not calculate

Date: 2026-12-28
Status: Accepted

## Context

This tool produces fueling and hydration plans from a GPX route. The
output includes grams of carbohydrate per hour, millilitres of fluid per
hour, and milligrams of sodium per hour. A runner acts on these numbers
during a race, in the mountains, hours from help.

A language model is part of the system. It has to be decided what the
model is allowed to do.

A model is non-deterministic: the same question can produce different
wording, a different order of steps, and occasionally a confident number
that is simply invented. That property is acceptable for some work and
dangerous for other work.

## Decision

**All arithmetic is Python. The model never computes a number.**

The system exposes a set of deterministic tools:

- `analyze_gpx(file)` — distance, positive and negative elevation,
  altitude profile
- `estimate_effort(route, athlete)` — estimated duration and intensity
- `calculate_fueling(duration, athlete, conditions)` — carbohydrates,
  fluid and sodium per hour

Each is a pure function with unit tests. The same inputs always produce
the same output.

**The model's job is orchestration and interpretation:**

- deciding which tools to call and in what order
- noticing that a required input is missing, and asking for it
- turning an altitude series into a readable description of the course
- raising warnings the runner did not ask for

**The tools defend themselves.** Because the caller is non-deterministic,
every tool validates its inputs and rejects what it cannot trust:

```python
def calculate_fueling(duration_h, weight_kg, ...):
    if weight_kg is None:
        raise ValueError("weight_kg is required")
    if not 30 <= weight_kg <= 150:
        raise ValueError(f"weight_kg out of range: {weight_kg}")
```

The model asks wrongly, the code refuses and explains, the model
corrects and asks again.

## Consequences

**What this gives:**

- Every number in a plan can be traced to a formula and a test.
- The plan is reproducible: the same route and the same runner give the
  same numbers today and in six months.
- The model can be swapped without touching the calculations.
- The risky part of the system is small and explicit: it is the list of
  tools the model is allowed to call.

**What it costs:**

- Every capability has to be written as a tool first. The model cannot
  improvise a calculation that nobody implemented.
- More code than passing everything to the model in one prompt.
- Tool descriptions become part of the interface and have to be written
  carefully: a badly described tool is called at the wrong moment.

**Why not let the model calculate:** it would be faster to build and
impossible to trust. A hallucinated sodium figure does not look wrong —
it looks like the right kind of number, and someone puts it in their
body during a hundred-kilometre race.