# 0004. Flag drives whose energy is unknown or impossible instead of guessing

**Status:** Accepted, November 2026

## Context

On 7 November 2026 the collector (then on a PC) was off overnight while the car charged to 100 %. The next
morning's 358 km round trip appeared as one "drive" from the last reading the evening before (59.5 %) to the
first reading after the trip (19.5 %): the energy looked like 40 % of the battery for 358 km, an impossible
9 kWh/100 km. Unseen charging between two readings makes the energy of anything in between unknowable.

## Decision

Every drive gets a `quality`:

- `gap`: the first reading of the drive is parked and more than an hour (`UNSEEN_AFTER`) after the previous
  one, so a charge may have happened unseen.
- `implausible`: energy is negative (charge rose during the drive) or consumption is outside 6–45 kWh/100 km.
- `ok`: otherwise.

For `gap` and `implausible` drives, distance is kept (the odometer is reliable) but energy and consumption
are set to null. They are excluded from the model and shown with their flag in the dashboard.

## Consequences

- One bad drive can no longer pull the model or the weekly averages.
- Real but unusual drives outside 6–45 kWh/100 km would be lost; the bounds are wide enough that none have
  been seen.
- The fix for gaps is operational: an always-on collector ([0011](0011-raspberry-pi-docker-tailscale.md)).

## Alternatives considered

- **Infer the unseen charge** (assume a full charge to 100 % before the drive): plausible for this case, but
  silently wrong whenever the guess is wrong. Recorded data should not be invented.
- **Outlier removal by residual:** would remove drives because the model dislikes them, which hides model
  error; quality rules are about the measurement, not the model.

## Addendum, December 2026: data freezes and stretch speeds

The model's backtest error jumped from 2.99 to 5.35 kWh/100 km. It was worse than predicting the average,
and five coefficients collapsed to zero. There were two measurement problems, both now guarded against:

- **Data freezes.** Twice the car kept driving but stopped reporting for 34–52 minutes. Then one reading
  arrived with the whole jump in distance and charge. The car's trip list split each freeze into two trips.
  The later trip started from the stale reading, so it got all the distance in a few minutes (452 and
  185 km/h); the earlier one was cut short. A drive whose trip boundary lies more than 15 minutes from the
  nearest reading is now `gap`. A freeze *inside* one drive stays `ok`, because both ends are fresh readings.
- **Stretch speeds.** The model's air drag uses the speed on each GPS stretch, scaled up to the odometer
  distance. If the stretches cover too little of the road (odometer ÷ straight-line distance above 2, where
  1.0–1.3 is normal), the drive falls back to whole-drive features. Each stretch is capped at 140 km/h,
  because faster is two GPS fixes logged too close together.

One impossible drive, with an air-drag term about 20 times normal, outweighed dozens of good ones in the
least-squares fit. With the guards in place, 8 more drives are excluded (171 of 3 951 km). The backtest error
fell to 2.41, against 2.81 for the specifications and 3.34 for the mean.

## Addendum, end of December 2026: charge at departure and impossible speeds

A health check of the model's largest misses found two more measurement problems:

- **Stale charge after charging.** A drive that starts right after unplugging took its starting charge from the
  last parked reading, up to a few minutes old and still charging (96.5 % when the car left with 100 %), so its
  consumption came out too low. If that reading was charging, the first unplugged reading is used instead.
  This corrected 10 drives; no drive is lost.
- **Freezes just under the limit.** A freeze of 14.5 minutes passed the 15-minute rule and produced a drive at
  178 km/h. A drive of 5 km or more averaging over 140 km/h is now `implausible`, whatever caused it.

On the same 276 drives, the backtest error fell from 2.14 to 1.99 kWh/100 km (specifications 2.43, mean 3.08).
