Raw frames kept for developing and validating the [astro render mode](Astro-render-mode-design-notes). Measurements below come from the sensor data itself, not from a rendered preview.

Both current frames are a7R IIIa, 6024×4024, white level 16383, stated black level 512 per channel, RGGB with the pattern given as [[R,G],[G,B]].

## _DSC2589.ARW — wide field, vignetting

[Download](https://raw.githubusercontent.com/wiki/GPD-Research/hyper-browser/samples/astro/_DSC2589.ARW) (24 MB)

The primary vignetting test frame. What the sensor data shows:

- Falloff of 0.68 centre to corner, about 0.55 stops. Smooth, monotonic and concentric, with the brightest cell landing within one cell of the geometric centre, so a radial fit centred on the sensor is a good starting model and the centre-offset parameters will have little to do.
- Nearly achromatic: corner/centre ratios are R 0.739, G 0.726 and 0.712, B 0.735. The colour cast of the vignette on this lens is only around 3%, so per-plane fitting will mostly confirm rather than correct. A faster or adapted lens should show far more.
- A planar sky gradient rides on top of the radial falloff: left 240 DN against right 215, and a 34 DN spread between the four corners, against a sky background of roughly 290 DN above black. This single frame therefore exercises both terms at once, and is good evidence that the radial and planar fits must be solved together rather than one after the other.
- Star cores clip on about 0.001% of photosites, which is enough to exercise per-channel highlight reconstruction.
- Green split gives a clean Poisson slope: variance rises from about 1010 at 125 DN to about 1320 at 500 DN, with a read floor near 30 DN. The G1 − G2 noise model works on real files.

Outstanding caveat: without a matching flat there is no way to separate how much of the 0.55 stops is lens falloff and how much is sky. That is what makes a genuine flat the most valuable frame still to come.

## _DSC2596.ARW — lunar, the case the fit must refuse

[Download](https://raw.githubusercontent.com/wiki/GPD-Research/hyper-browser/samples/astro/_DSC2596.ARW) (24 MB)

- Moon centred in an empty sky. Peak 2680 DN against a white level of 16383, so about 2.6 stops of headroom and nothing clipped anywhere in the frame. Being underexposed is the right error for a test frame: no data is lost, and exposure lift is exercised.
- Far-corner sky sits at a median of 512.0 DN raw against a stated black level of 512, mean 511.19. The camera's declared black level is accurate to within a DN, so black level subtraction needs no correction term for this body.
- An annulus-median fit reads this frame as roughly 29 stops of falloff, because beyond half radius the sky *is* black. This is the clean argument for an automatic guard rather than relying on the toggle: real lens vignetting is smooth, monotonic and essentially never exceeds two and a half to three stops, so a measured profile steeper than that, or one shaped as a plateau followed by a cliff, is a subject rather than optics. The correction should decline to apply itself and say why.

## Shot-list frames, 2026-09-14 (a7R IIIa and a6000)

Archives (`.tar.xz`, one ARW each) were removed from the repo; the frames are being reshot for SimpleStax. All ISO 100, manual lenses (no lens EXIF, so no in-camera shading correction). Both bodies: black 512, white 16383, RGGB. Measured on the black-subtracted CFA planes in 32×32-photosite cells; "fit" is the joint model the design notes propose (even polynomial in r², 3 terms, plus a planar gradient, centre searched ±8%), on G1.

| # | Frame | Centre (DN) | Corner/centre | Fit falloff | Fit residual (rms) | Notes |
|---|-------|------------:|--------------:|------------:|-------------------:|-------|
| 1 | A7R 55mm f/1.8 wide field | 59 | 0.367 | 1.44 st | 0.011 | Clean, concentric. R corner 0.325, B 0.368: corners go slightly cyan. |
| 9 | A7R 55mm f/5.6 wide field | 18 | 0.861 | 0.19 st | 0.019 | Same lens two stops down: falloff drops from 1.44 to 0.19 st, so the fit tracks the optics. |
| 5 | a6000 55mm f/1.8 wide field | 48 | 0.625 | 0.71 st | 0.026 | |
| 5b | a6000 55mm f/1.8 wide field (13 s) | 92 | 0.652 | 0.68 st | 0.014 | Agrees with #5 to 0.03 st. |
| 3 | a6000 23mm f/1.2 wide field | 68 | 0.191 | 2.15 st | 0.108 | Has a treeline bottom right and a post on the left edge, so it is a foreground frame as well. |
| 7 | A7R 55mm f/1.8 landscape | 57 | 0.096 | 5.26 st | 0.191 | Treeline along the bottom. Fit is nonsense, as expected. |
| 7b | a6000 55mm f/1.8 landscape | 56 | 0.518 | 0.76 st | 0.133 | Trees in one corner only. Falloff looks plausible, residual does not. |
| 4 | a6000 23mm f/1.2 flat | clipped | — | — | — | See below. |
| 6 | a6000 55mm f/1.8 flat | clipped | — | — | — | See below. |

### What these show

- **Cross-sensor check passes without a flat.** The a6000 sees the centre 65% of the 35 mm image circle (diagonal 28.2 / 43.3 mm). Evaluating frame 1's full-frame fit at r = 0.651 predicts an a6000 corner of **0.620**; frames 5 and 5b measure **0.625** and **0.652** (fit 0.611 / 0.623). Two bodies, two sensors, one lens, and the fit agrees with itself to about 0.05 stops.
- **Aperture tracking passes.** Frame 9 against frame 1: 0.19 st at f/5.6 against 1.44 st at f/1.8.
- **Two guards, not one.** The steepness guard (>3 st) catches frame 7 (5.3 st) but not frame 7b (0.76 st), where trees fill one corner. Fit residual separates them cleanly: clean sky frames sit at 0.011–0.026, every frame with foreground at 0.108 or more. A residual threshold around 0.05 declines 3, 7 and 7b and accepts 1, 5, 5b and 9.
- **The flats are not usable as ground truth.** In both, the green planes are clipped over the whole centre (26% and 34% of all photosites at white level, out to about 60% radius), so green falloff cannot be read. Red and blue are not clipped, but the illumination is not even: both frames show a bright disc with near-black corners, and the 55mm flat reads about 2 stops in red where the sky frames from the same lens and body read 0.7. The two flats are also 10 seconds apart with almost identical profiles, which suggests the light source, not the lens, set their shape.

### #2 — a7R flat, 55mm f/1.8 (delivered by chat attachment, not in the repo)

- Good flat. 1/40 s, ISO 100, nothing clipped (green centre 1413 DN, peak 2014). Smooth, concentric (centre within 2% of the sensor centre), achromatic. The radial model fits it to 0.6% rms.
- True falloff: corner/centre **0.311, 1.69 stops** (R 0.300, B 0.315).
- Frame 1's self-fit read 0.367, 1.45 stops. So the self-fit **under-reads falloff by about 0.24 stops**.
- The cause is additive, not shape. Regressing frame 1 cell by cell on the flat gives `sky = 55.2 × flat + 4.8 DN + vertical gradient (15 DN top to bottom)` in green, and the residual is 1.2 DN, i.e. noise. Blue gives the same result (4.6 DN), red 1.0 DN. The radial shape of the sky frame matches the flat exactly. What differs is a ~5 DN pedestal on a ~55 DN sky, which does not vignette.
- From one frame, a constant pedestal and radial falloff cannot be told apart (`A·V(r) + c` is just another `V(r)`). So the fit needs the black level to be right to within a DN or two at long exposure. The stated 512 was exact on the short lunar frame, but a 6 s frame may carry dark current or veiling flare on top. A matching **dark frame** (cap on, same exposure and ISO) will show which. If it reads ~517, it is dark signal, and the app should take black from the frame (masked pixels) instead of the header. If it reads 512, it is flare, and the correction needs a small pedestal allowance.

### Still wanted

- **A7R dark frame**: lens cap on, 6 s, ISO 100, same as #1.
- **Redo #4 and #6**: expose so the histogram peak sits mid-scale with nothing touching the right edge (the 1/40 s used here needs roughly 2–3 stops less), lit by a truly even source (twilight sky straight up, or a white T-shirt over the hood pointed at it), not a lamp or screen.
- Optional: #8 (a6000 lunar) and the f/5.6 flat for #9.
- A clean, foreground-free 23mm f/1.2 sky frame, since #3 has trees in it.

## Still wanted (from the first two frames)

- A genuine flat, or an evenly lit wall or blue sky at the same lens and aperture, to separate lens falloff from sky gradient.
- A landscape astro frame with a treeline or horizon, the known failure case for annulus statistics.
- The same four cases from the a6000, for an APS-C body with larger, older photosites and different black level and green split behaviour.
- Ideally a frame from a fast or adapted lens with falloff worse than the 0.55 stops above.

These are written out as specific body and lens combinations, in priority order, on the
[Astro test frame shot list](Astro-test-frame-shot-list).
