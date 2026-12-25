---
title: "How to take a Strava KOM: the engineer’s guide"
image: /images/og/how-to-take-a-strava-kom.png
description: "How to take a Strava KOM, backed by physics: aerodynamics, wind, rain, run-up, pacing and corners, with the seconds each one saves on a segment."
date: 2026-12-25T10:00:00+01:00
excerpt: "Two riders with identical legs can finish a two-kilometre Strava segment 23 seconds apart. A small physical model shows where those seconds come from: aerodynamics, wind, the run-up, pacing and corners."
tags:
  - cycling
  - strava
  - math
math: true
published: true
---

[Strava](https://www.strava.com/) splits roads into *segments* and keeps a leaderboard for each one. The fastest rider holds the KOM (King of the Mountain) or QOM, even when there is no mountain in sight. Most advice on how to take a Strava KOM comes down to "ride harder", but legs are only one term in the equation.

![Animated race on a 2 km segment with a flat start, a 6 % climb and a gentle descent. Two identical riders start together. The one who takes a run-up, rides low and saves power for the climb finishes in 3:17.7, the one who rides at constant power finishes in 3:40.5.](/images/how-to-take-a-strava-kom/race.svg){: width="900" height="508"}

Both riders here have the same body, the same bike and the same fitness. One rolls in and holds a steady effort. The other plans the ride, and finishes 23 seconds earlier. In this post we build the model behind that animation and use it to put a price, in seconds, on each decision.

## The model

### Where the watts go

A rider's power is spent on four things: lifting weight uphill, squeezing the tyres against the road, pushing air aside and speeding up. In one line:

$$
\eta P = v \left( mg\sin\alpha + C_{rr}\, mg\cos\alpha + \tfrac{1}{2}\rho\, C_dA\, v_a^2 + m\dot v \right)
$$

Here $$P$$ is the power at the pedals, $$\eta$$ the share that survives the chain, $$v$$ the speed, $$m$$ the mass of rider and bike, $$\alpha$$ the slope, $$C_{rr}$$ the rolling resistance of the tyres, $$\rho$$ the density of air and $$v_a$$ the speed of the air the rider meets. $$C_dA$$ is the interesting one, and it gets its own section below.

This is a well-tested equation. When [Martin and colleagues](https://scilit.com/publications/4d91ee7a424ea6330a325a7e9e4ff0f5) compared it with power measured on the road, it explained 97% of the variation, with a standard error of 2.7 W.

### The battery

The equation says what speed costs. It does not say how much a rider can pay. For that we need a model of fatigue, and the simplest useful one has two numbers:

- **Critical power (CP)** is the highest power a rider can hold for a long time.
- **W′** (read "W prime") is a fixed amount of extra work available above CP. It behaves like a battery.

Every second spent above CP drains the battery:

$$
W'_{bal}(t) = W' - \int_0^t \left( P(\tau) - CP \right) d\tau, \qquad P > CP
$$

Both numbers can be estimated from two all-out efforts of different length, because total work grows linearly with time: $$P t = W' + CP \cdot t$$. A rider who holds 411 W for 3 minutes and 328 W for 12 minutes has a CP of about 300 W and a W′ of about 20 kJ.

The model needs one more limit, because nobody can sprint on the last drops of the battery. The [highest power still available](https://pmc.ncbi.nlm.nih.gov/articles/PMC7552657/) falls as the battery drains: we set it to 900 W when full and let it slide down to CP when empty. This is also why a steady effort ends with a little of W′ unused.

That is our example rider for the rest of the post: CP 300 W, W′ 20 kJ, a 900 W sprint, 83 kg together with the bike. The rider is made up, but the numbers are ordinary for a trained amateur.

## Air, the main opponent

### The cube law

Every second, a rider pushes aside a column of air. At twice the speed the column is twice as long, and every piece of it is hit twice as hard. So the force grows with the square of speed, and the power, which is force times speed, grows with the cube:

$$
F_{air} = \tfrac{1}{2}\rho\, C_dA\, v^2, \qquad P_{air} = \tfrac{1}{2}\rho\, C_dA\, v^3
$$

![Left: power needed on a flat road rises steeply with speed, 200 W gives 33.5 km/h and 400 W gives 43.1 km/h. Right: air takes 89 % of the resistance on the flat, 33 % at a 3 % gradient and 12 % at 6 %.](/images/how-to-take-a-strava-kom/air.svg){: width="900" height="474" loading="lazy"}
{: .wide-chart tabindex="0"}

On the flat, going from 200 W to 400 W raises the speed from 33.5 to 43.1 km/h. That is twice the power for 29% more speed, and almost all of the difference goes into the air.

Hills change the balance. The steeper the road, the slower the rider and the larger the share of gravity. At a 6% gradient air takes only 12% of the effort.

### One number for a body

$$C_dA$$ is the *drag area*. It multiplies two things: $$A$$, the area the rider shows to the wind, and $$C_d$$, how badly the air flows around that shape. A hand out of a car window demonstrates both. Palm forward, the wind pushes hard. Edge forward, the same hand cuts through.

A road cyclist sits somewhere between 0.3 and 0.4 m², and most of that is the body, not the bike. We can also ask what a small improvement is worth:

$$
\frac{dv}{v} = -\frac{F_{air}}{F + v\,F'(v)} \cdot \frac{d(C_dA)}{C_dA}
$$

where $$F$$ is the total resistance. On the flat at 40 km/h this gives a handy rule: **1% less drag area is about 0.3% more speed.**

### What to change first

BikeRadar [measured common upgrades in a wind tunnel](https://www.bikeradar.com/features/tech/best-value-aero-upgrades). Converted from watts into drag area and put through our model, they look like this:

![Seconds saved on 2 km at 350 W, flat road and 6 % climb. Riding 1 m behind another rider: 13.4 and 7.9. Forearms level on the hoods: 6.2 and 3.8. Aero wheels: 2.8 and 1.7. Aero helmet: 2.1 and 1.3. Skinsuit: 1.0 and 0.6. Narrow bars: 0.7 and 0.4. Aero socks: 0.1 and 0.1.](/images/how-to-take-a-strava-kom/aero-gains.svg){: width="900" height="516" loading="lazy"}
{: .wide-chart tabindex="0"}

The best upgrade is free. Bending the elbows until the forearms are level saves more than aero wheels, an aero helmet and narrow bars combined. Only following another rider beats it: [simulations by Blocken and colleagues](https://wi-fi.cs.pub.ro/~dniculescu/altele/bicla/2013_CAF_BB_TD_EK_JC_PH_Preprint.pdf) put the drag 21% lower at a gap of one metre.

The climb holds a small surprise. Air is a minor cost there, yet the low position still saves 3.8 seconds. The share is small, but the climb takes much longer, so there is more time to save.

A low position moves the hands away from the brakes, so it belongs on straight roads with a clear view.

## Before the start line

### Wait for the right wind

Drag depends on the speed of the *air*, not of the road. With wind speed $$w$$ arriving at angle $$\theta$$ (0° is a headwind), the force that slows the rider becomes:

$$
F = \tfrac{1}{2}\rho\, C_dA \sqrt{(v + w\cos\theta)^2 + (w\sin\theta)^2}\;(v + w\cos\theta)
$$

![Polar chart of speed at 350 W by wind direction. No wind: 41.1 km/h. A 4 m/s wind gives 32.5 km/h as a headwind, 40.3 as a crosswind and 50.8 as a tailwind.](/images/how-to-take-a-strava-kom/wind.svg){: width="900" height="600" loading="lazy"}
{: .wide-chart tabindex="0"}

A 4 m/s tailwind, a gentle breeze, lifts the speed at 350 W from 41.1 to 50.8 km/h. No equipment comes close, which makes the weather forecast the best tool for a KOM.

The square root hides a less obvious result. A pure crosswind adds nothing along the road, but it makes the air hit faster, so the drag still grows: 40.3 km/h instead of 41.1. In this model a 4 m/s wind starts to help only when it comes from about 95° or further back. Deep wheels can act a little like a sail and move that angle, but [the effect shrinks once a rider is on the bike](https://www.cyclingnews.com/bikes/road/how-can-a-bike-be-faster-in-a-crosswind-explaining-the-sail-effect-in-aerodynamics).

One practical detail: forecasts give the wind at 10 metres above the ground. Closer to the road it is weaker, by a factor of about 1.4 at rider height over open land, and more between trees and houses.

### Rain and humid air

Ride long enough and a pattern shows up: a wet road often feels faster. The first suspect is the air, because its density depends on the weather:

$$
\rho = \frac{p - e}{R_d T} + \frac{e}{R_v T}
$$

Here $$p$$ is the pressure, $$T$$ the temperature, $$e$$ the pressure of water vapour, and $$R_d$$ and $$R_v$$ the gas constants of dry air and vapour. Humid air feels heavy, but it is lighter than dry air, because a water molecule weighs less than the nitrogen or oxygen it replaces.

![Left: seconds on a flat 2 km. Air 20 °C warmer saves 4.2, pressure 40 hPa lower saves 2.2, humidity from 0 to 100 % saves 0.5, a damp road saves 1.2 and a film of water costs 2.8. Right: rain without wind loses about 2 seconds more with every corner, rain with a 2 m/s tailwind stays ahead of a dry calm day until about nine corners.](/images/how-to-take-a-strava-kom/rain.svg){: width="900" height="476" loading="lazy"}
{: .wide-chart tabindex="0"}

The effect of humidity is real but tiny: half a second over 2 km between completely dry and fully saturated air. Pressure does more, but it takes a big swing. A drop of 10 hPa saves about 0.6 seconds. It also has the wrong timing: pressure is [lowest while the front passes and rises afterwards](https://en.wikipedia.org/wiki/Cold_front), and the air behind the front is cooler and denser. A ride *after* the rain gets little help from the air.

The second suspect is the road itself, and here the feeling has some support. Norwegian researchers [rode an instrumented bicycle over wet and dry asphalt](https://www.readkong.com/page/cold-regions-science-and-technology-ntnu-open-3214972) and measured *less* rolling resistance on the wet surface: a median coefficient of 0.010 against 0.012 on the dry one, or about a sixth less. Their explanation is that water acts as a lubricant and reduces the tiny slips under the tyre. In our model that is worth 1.2 seconds over 2 km.

Two cautions apply. The test used studded winter tyres near 0 °C, so the number may not carry over to a slick road tyre in summer. And it holds for a damp road, not a flooded one: with car tyres, a film of water [raised rolling resistance by up to 40%](http://www.hpwizard.com/rolling-resistance-vs-road-wetness.pdf), because the tyre has to push the water aside.

The third suspect is the rider. Rain cools, and a cooler body can hold more power: in 30-minute time trials, elite cyclists produced [6.5% less at 32 °C than at 23 °C](https://pubmed.ncbi.nlm.nih.gov/11104310/). On a hot day a shower may give some of that back, although a KOM of a few minutes leaves less time to overheat.

Added up, at the same temperature and pressure, rain without wind lands between 1.4 seconds faster and 2.6 seconds slower than a dry day. A tailwind of just 2 m/s, which often arrives with the same front, is worth about 18 seconds. A power meter can separate the suspects: the same watts on the same road, dry and wet, on two calm days.

The bill comes in the corners, and we get to them below.

### Take a run-up

The clock starts at the line, not before it. Any speed carried across the line is energy that the segment gets for free:

$$
E = \tfrac{1}{2} m \left( v_{in}^2 - v_0^2 \right)
$$

It is not free for the legs, though. Sprinting up to speed drains the same battery that the segment needs.

![Seconds saved against entry speed. On a flat 500 m the best entry is 46 km/h, on 2 km it is 42 km/h, and beyond that the gain falls. Speed gained on a descent keeps helping.](/images/how-to-take-a-strava-kom/run-up.svg){: width="900" height="492" loading="lazy"}
{: .wide-chart tabindex="0"}

Both curves have a peak. On a flat 500 m segment the best entry speed for our rider is about 46 km/h, worth 2.3 seconds over rolling in at 28 km/h. On 2 km it is about 42 km/h, worth 1.6 seconds. Past the peak every extra km/h costs more than it returns.

The dashed line is the exception. When a descent before the line provides the speed, there is nothing to pay back, and faster is simply better.

## On the segment

### Spend watts where the road is slow

This is the decision with the largest price tag. The question is where an extra watt buys the most speed:

$$
\frac{dv}{v} = \frac{F}{F + v\,F'(v)} \cdot \frac{dP}{P}
$$

On the flat, resistance climbs steeply with speed, so the fraction is small: 10% more power gives about 3.5% more speed. On a 6% climb resistance is mostly gravity, which does not care about speed, and the same 10% gives almost 8%.

So a joule is worth about twice as much uphill. Letting an optimiser loose on the example segment turns that into a plan:

![Power, speed and remaining reserve over the segment. The optimised plan holds 300 W on the flat, peaks near 730 W at the foot of the climb and fades to 317 W at the line. It finishes in 3:20.4 against 3:32.0 at constant power.](/images/how-to-take-a-strava-kom/pacing.svg){: width="900" height="608" loading="lazy"}
{: .wide-chart tabindex="0"}

The plan has three parts:

1. **Hold CP on the flat.** It feels too easy, and it keeps the battery full.
2. **Empty the battery on the climb,** hardest at the bottom.
3. **Hang on over the top** and arrive with nothing left. Speed left over at the finish line is energy that was spent too late.

Pacing alone is worth about 11.5 seconds. The peak above 700 W is the mathematical optimum, not a recommendation: the model knows nothing about burning legs. With power capped at a calmer 450 W the plan still saves 8.4 seconds, so the shape matters more than the peak.

Experiments point the same way, with smaller numbers. In [a simulated 16 km time trial](https://research.tees.ac.uk/en/publications/pacing-strategies-during-a-cycling-time-trial-with-simulated-head/) with a headwind out and a tailwind back, seven cyclists left to pace themselves started too fast. Holding constant power made them about 10 seconds quicker, and pushing slightly harder into the wind about 12.

### Buy radius, not courage

In a corner, grip has to supply the sideways acceleration. That sets the speed limit:

$$
v = \sqrt{a_{lat} R}, \qquad R = r_{in} + \frac{r_{out} - r_{in}}{1 - \cos(\varphi/2)}
$$

Grip $$a_{lat}$$ is given by the tyres and the road. The radius $$R$$ is a choice. Starting wide, touching the inside at the middle of the turn (the *apex*) and drifting wide again draws the largest circle that fits a turn of angle $$\varphi$$ between the radii $$r_{in}$$ and $$r_{out}$$.

![Scale drawing of a 90 degree corner in one 3.5 m lane. Following the middle of the lane gives a radius of 7.8 m and 22 km/h. The outside, apex, outside line gives 15.0 m and 31 km/h, and saves 1.8 seconds.](/images/how-to-take-a-strava-kom/corner.svg){: width="900" height="580" loading="lazy"}
{: .wide-chart tabindex="0"}

Inside a single lane the radius almost doubles, and the corner speed goes from 22 to 31 km/h at the same lean. That saves 1.8 seconds per corner. The gain appears *after* the corner, because there is less speed to rebuild. Before the exit the two lines are even: the wide one needs less braking, but its arc is longer.

Rain takes much of this back. If a wet road lowers the usable grip from 0.5 g to 0.3 g, the same line allows only 24 km/h, and each corner costs another 2.1 seconds. **A single wet corner wipes out everything that windless rain can give.** Paint, manhole covers and wet leaves have far less grip than that. A rainy tailwind day suits a straight segment, and a twisty one is better left for a dry day.

The grip values here are cautious assumptions, not measurements. The racing line also only makes sense within our own lane, on a road where the exit is visible.

## Does it work on real roads?

Published KOMs show the same decisions at work:

| Segment | The ride | What made the difference |
|---|---|---|
| [Inn Lane](https://www.cyclingweekly.com/fitness/strava-koms-just-keep-getting-harder-to-claim-heres-everything-i-did-to-take-two-local-crowns) | about 0.6 km in 0:55 at 707 W | A fast first corner, then all of W′ |
| [Box Hill, 2024](https://www.cyclingweekly.com/news/shaved-arms-special-tyres-and-an-11-page-plan-how-one-rider-masterminded-his-way-to-stravas-most-popular-kom) | 2.2 km in 4:05 at 518 W | Three lead-out riders, entry at about 40 km/h, very low pressure |
| [Box Hill, 2025](https://www.bikeradar.com/news/dylan-hicks-box-hill-strava-kom) | 2.29 km in 4:02 at 469 W | Six riders taking turns in the wind |
| [Afterimage](https://www.cyclingweekly.com/fitness/strava-koms-just-keep-getting-harder-to-claim-heres-everything-i-did-to-take-two-local-crowns) | about 7.7 km in 12:30 at 301 W | A low position |

Box Hill, a 5% climb south of London, makes a good test. In 2025 Dylan Hicks rode it in 4:02 at 469 W, or about 7.5 W per kilogram. With an assumed 7.5 kg of bike and kit and a drag area of 0.30 m², our model gives a solo rider 4:21 at that power. Matching the real time alone would take about 529 W.

The missing 60 W have a plausible owner: the teammates in front. The wind on the day and the exact weight are not published, so this is an estimate and not a proof.

## But wait, why not just get stronger?

Fitness helps everywhere, and nothing in this post replaces it. But we can compare prices. For our example rider to gain the same 23 seconds with a steady effort, CP would have to rise from 300 to 386 W. That is years of training, if it is possible at all. The run-up, the position and the pacing plan can be practised this week.

## A small aside: the clock is a GPS

Strava does not have a timing gate. It [picks the recorded GPS points closest to the start and the end](https://support.strava.com/en-us/articles/15401957-segment-matching-issues) of the segment, so the time carries an error. An [old test with two bike computers on one handlebar](https://djconnel.blogspot.com/2011/06/testing-strava-segment-timing.html) found most segments within about 2 seconds of each other, and a few much further apart.

Two habits follow. Record a point every second, and aim to win by several seconds rather than one.

## The checklist

1. **Pick a segment** that suits the rider: short for a big W′, long for a high CP.
2. **Ride it once slowly.** Note the corners, the surface and where the climb begins.
3. **Wait for the wind:** a tailwind on the slowest exposed part, on a dry road if there are corners.
4. **Warm up,** then start the run-up early enough to cross the line at speed.
5. **Get low** wherever the road is fast and straight.
6. **Hold back on the flat, spend on the climb,** finish empty.
7. **Start wide in the corners,** and stay in the lane.

No leaderboard is worth a crash. These are open roads, so traffic rules come first, and an attempt that meets a car or a pedestrian is simply over.

## Wrap-up

A KOM attempt is a small optimisation problem. The energy is limited, the road charges a different price for speed at every metre, and most of the winning happens in decisions made before the legs start to hurt: which day to ride, how low to sit, how fast to enter and where to spend.

The model is simple and the exact seconds will differ on every road. The order of things should not: wind first, then pacing and position, then the details.

## Resources

- [Validation of a mathematical model for road cycling power](https://scilit.com/publications/4d91ee7a424ea6330a325a7e9e4ff0f5), Martin et al., 1998
- [Variable versus constant power strategies during cycling time-trials](https://pubmed.ncbi.nlm.nih.gov/17497402/), Atkinson et al., 2007
- [On minimizing cyclists' ascent times](https://arxiv.org/html/2503.03235v2), on why constant speed beats constant power uphill
- [Cycling speeds in crosswinds](https://researchportal.ip-paris.fr/en/publications/cycling-speeds-in-crosswinds/), Physical Review Fluids, 2021
- [A review of the W′ balance model](https://pmc.ncbi.nlm.nih.gov/articles/PMC7552657/)
