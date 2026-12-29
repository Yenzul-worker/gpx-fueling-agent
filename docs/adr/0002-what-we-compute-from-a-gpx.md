# 0002. What we compute from a GPX, and how much we trust it

Date: 2026-12-29
Status: Accepted

## Context

Everything downstream — effort, duration, fueling — starts from a GPX
file. Before writing the formulas, I calibrated the parser against four
of my own activities, using the figures Garmin Connect reports for the
same files as a reference.

| Activity | Distance | Gain (Garmin) | Mean altitude |
|---|---|---|---|
| Miraflores, flat road | 20.98 km | 134 m | 101 m |
| Cusco Running | 5.63 km | 272 m | 3,594 m |
| Urquillos, mountain race | 29.69 km | 1,887 m | 3,391 m |
| Lares | — | — | 3,134 m |

Three findings came out of it.

**1. Distance needs a minimum-step filter.** Summing the distance
between every consecutive point inflates the total by 0.5–2.8%, because
GPS position jitters. Discarding steps shorter than 8 m brings every
activity to within 1% of Garmin.

**2. Moving time should come from cadence, not GPS speed.** Deriving it
from speed was 9 to 15 minutes off. Using cadence — the foot is moving,
therefore the runner is moving — it was within 2 minutes on every file,
and exact on one. GPS speed fails in exactly the place this tool is for:
a slow climb at altitude reads as a stop.

**3. Elevation gain cannot be reconciled with Garmin's figure, by
design.** The watch I record with (Forerunner 235) has no barometric
altimeter. Garmin Connect replaces the GPS elevation with values from a
digital elevation model before showing a total. The GPX export contains
the raw GPS elevation. No threshold on raw data can reproduce a DEM
lookup: a hysteresis threshold tuned to 1% error on two mountain
activities was 123% off on a flat one.

What varies is not the noise but how much real relief sits underneath
it. The excess gain was ~19 m per kilometre on both the flat road and
the mountain race — the same watch, the same error. On a mountain route
with 60 m of real gain per kilometre that is a small fraction. On a flat
road with 6 m per kilometre, the noise is three times the signal.

## Decision

**Distance:** sum of great-circle distances between points, ignoring
steps below `MIN_STEP_M = 8.0`.

**Moving time:** cadence above zero where the file provides cadence;
otherwise GPS speed with a low threshold. The result records which
source was used, because the second is far less reliable.

**Elevation:** reported from the raw GPX values, with a hysteresis
threshold of `ELEVATION_THRESHOLD_M = 3.0`, together with a noise
measure — the percentage of consecutive elevation changes that reverse
direction. Clean mountain files sit near 7–9%; the flat road file is at
26%. The analysis carries that number so the agent can say how much to
trust the figure.

**Minimum and maximum altitude are reported unfiltered.** They matched
Garmin exactly on every file, and they are what the altitude adjustment
depends on.

**Gaps are detected and reported.** One activity had 17 breaks totalling
76 minutes, because the watch was paused and not restarted. Six of them
covered more than 60 m of ground, so the runner was moving while the
device was not recording. Distance and gain for that file are
underestimates, and the tool says so rather than planning from it
silently.

## Consequences

**What this gives:** distance and moving time are trustworthy to within
1% and 2 minutes across road and mountain, on the same code path.
Altitude, which the whole premise of this tool rests on, is exact.
Elevation gain is honest about its own uncertainty instead of pretending
to a precision it does not have.

**What it costs:** elevation gain from a recorded activity will not
match what the runner sees in Garmin Connect, and the README has to
explain why. Until DEM correction is implemented, gain on flat routes is
not usable — though on flat routes it barely changes a fueling plan,
which is why this is tolerable.

**Roadmap:** DEM lookup, which is what Garmin itself does, would remove
the whole problem and make recorded and planned routes directly
comparable.

## Note on planned routes

A GPX published by a race organiser is drawn on a map, not recorded by a
watch. Its elevation comes from map data and is already clean, and it
carries no cadence or heart rate. These are two different inputs with
two different confidence profiles, and the analysis reports which one it
received.