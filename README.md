# GPX Fueling Agent

Takes a GPX route and an athlete's data, and returns a fueling and
hydration plan: how many carbohydrates, how much fluid and how much
sodium per hour, and when to take them.

> **Status:** in development. The design decisions are documented in
> [`docs/adr/`](docs/adr/).

## Why this exists

I run trail in Cusco, at 3,400 metres above sea level.

In my first 100 km race I carried brownies. No rehydration salts, no
electrolyte drink, no idea how many carbohydrates I actually needed per
hour. I ran out of energy, and by the end my hands were swollen. I
finished it on altitude adaptation and stubbornness, not on a plan.

I didn't know tools for this existed. When I looked later, I found that
most of them — pace predictors, VO2 max estimates, hydration
calculators — assume sea level. They ask how far you are running, but
not how high.

So I built the tool I needed that day: it reads the route's real
altitude profile from the GPX, and plans fluid, sodium and carbohydrates
for that route, at that height, for that runner.

## How it works

```
GPX file ──► analyze_gpx()        distance, D+, D-, altitude profile
                  │
athlete data ─────┤
                  ▼
            estimate_effort()     estimated duration and intensity
                  │
                  ▼
          calculate_fueling()     carbs/hour, fluid/hour, sodium/hour
                  │
                  ▼
               the agent          decides what to call, asks for what
                                  is missing, explains, warns
```

## What the agent decides — and what it does not

Every number in the plan is computed by tested Python code. The language
model performs no arithmetic.

What the model does:

- **Chooses which tools to call, and in what order.** Asked "what if it
  is hot?", it recalculates sweat rate without re-parsing the route.
- **Notices missing input and asks for it.** Without the athlete's
  weight it will not guess a sweat rate — it asks.
- **Interprets the profile.** Turning an altitude series into "three
  major climbs, the hardest at km 28" is reading, not arithmetic.
- **Warns.** Eight hours above 3,500 m is a high-risk fueling scenario,
  and it says so whether or not you asked.

The tools validate their own inputs, because the caller is not
deterministic. A model that asks for a plan without a body weight gets
an error it has to fix, not a guess.

## Design notes

- **Descents are load, not rest.** Negative elevation is counted in the
  effort estimate: eccentric quadriceps work has a real energy cost, and
  it is what destroys legs late in a long mountain race.
- **Altitude is a factor.** Most fueling calculators assume sea level.
  This one reads the altitude profile from the GPX and accounts for it.
- **Fitness is measured by a 5K with elevation**, not VO2 max. A lab
  test is not something most runners have; a 5K time is.
- **Sodium is treated as a safety output, not a performance one.**
  Swollen hands after hours of drinking water without salt is the
  classic sign of exercise-associated hyponatremia, and it is dangerous.

## Running it

_Coming once the tools are implemented._

## Sources

_The formulas and their sources will be listed here. Every number in
this tool comes from published sports-science literature, not from the
model._

## License

MIT
