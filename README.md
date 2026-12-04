# tonefix

Locate a narrowband sound source — an ultrasonic pest repeller, a failing power supply, an alarm
nobody can find — by walking around with a phone.

A browser app that locks onto a tone, measures its strength as signal-to-local-noise, and combines
GPS positions, compass bearings and a propagation model into a likelihood map of where the emitter is.

## Use

Served over HTTPS (GitHub Pages works), opened on a phone. `getUserMedia` and the orientation APIs
refuse to run on plain HTTP.

1. **Enable** — grants microphone, location and motion.
2. **Lock** — the spectrum view finds the strongest peak above the search floor. Tap `LOCK PEAK`.
   Read off the carrier frequency, pulse rate and duty cycle.
3. **Take fixes** — `MARK LEVEL FIX HERE` while standing still, from 4–8 positions spread as widely
   as you can. Optionally `START BEARING SWEEP` and turn slowly through a full circle.
4. **Solve** — the map tab draws a likelihood surface and the most probable source position.

Needs at least 2 bearing fixes, or 3 level fixes, before it will solve.

## Method

Direction finding borrowed from amateur radio transmitter hunts, adapted to acoustics.

- **Levels are SNR, not absolute.** In-band power is compared against the median of guard bands
  either side of the lock, so overall gain drift and broadband wind noise cancel out.
- **Burst level is the top decile** of SNR over a 6-second window. For a pulsed source with a low
  duty cycle, a mean would mostly measure the silence between bursts.
- **Sweeps peak-hold per 10° bin** for the same reason, then smooth circularly. The bearing is the
  maximum, because your torso casts a real acoustic shadow at short wavelengths.
- **Propagation model** is `L = L₁ − 20·log₁₀(d) − α·d`, with the reference level profiled out
  analytically at each candidate point, so only geometry is being fitted.
- **Output is a likelihood surface**, from a coarse grid search refined locally. A tight blob means
  the fixes constrain the source; a smear means they do not, and the app says so.

Quality gates: a sweep is rejected below 3 dB front-to-back depth or under 60% circle coverage.
A confidently wrong bearing is worse than no bearing.

The app requests AGC, noise suppression and echo cancellation OFF, then verifies via
`getSettings()` and warns if the browser refused. Without that, levels are meaningless.

## Limitations

- **Reflections dominate.** At 2–3 cm wavelength sound bounces nearly specularly. Take fixes in open
  positions; a strong bearing can point at a wall rather than the emitter.
- **Phone compasses are poor** — ±10–20° typically, worse near vehicles and metal siding.
- **GPS multipath near houses** is often worse than a map tap. Manual positioning mode exists for this.
- Pulse-rate detection is limited to about 24 Hz by the animation-frame sampling of the envelope.

## Tuning

Air absorption α defaults to 0.2 dB/m, roughly right near 14 kHz in mild conditions — higher in cold
dry air, lower at high humidity. Bearing and level uncertainties feed the likelihood weighting
directly; widen them if the solution looks overconfident.

No dependencies but Leaflet from CDN. Single file, no build step.
