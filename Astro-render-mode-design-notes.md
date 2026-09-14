Notes on a possible astrophotography render mode in the RAW inspector. Nothing here is implemented; this is a record of the options considered and which ones look worth building.

The constraint throughout is that the app has a good performance balance today and should not be inflated. Anything that cannot run inside the existing tiled renderer, at render scale for the fit view and full resolution only when zoomed or saving, is not a candidate.

## The two starting proposals

### A. Poisson–Gaussian variance-stabilised denoising

Operate on the Bayer grid before demosaicing: apply a generalised Anscombe transform so the mixed Poisson–Gaussian sensor noise becomes additive Gaussian, denoise in that space, then invert.

Verdict: the stabilisation itself is cheap — a per-pixel square root after black level subtraction, plus the *exact unbiased* inverse. The naive inverse biases the background, which in an astro frame appears as a false gradient, so the unbiased form is not optional. The generalised form needs sensor gain and read noise, but both can be estimated from the frame itself in a single pass (per-tile variance against per-tile mean), so no camera database is required.

The cost lies entirely in the denoiser placed between the transforms. Split the frame into its four Bayer sub-planes, filter each independently and recombine before demosaicing: each plane is spatially coherent on its own, so there is no colour crosstalk and no demosaic artefact baked in ahead of the filter. NLM or BM3D is out of reach in Kotlin at 17.8 MP; an edge-aware separable filter is not.

### B. Dual conversion gain and single-frame EDR

Verdict: dual conversion gain is a sensor readout feature. Unless the camera wrote both gain reads into the file — most stills ARWs do not — there is nothing to exploit after the fact.

The rest of the proposal does not need DCG at all. A piecewise response curve with highlight rolloff and a shadow lift is another LUT in a pipeline that already builds a gamma LUT. Paired with per-channel highlight reconstruction — when red clips but green and blue do not, infer the clipped channel from the unclipped ratio rather than letting the pixel go white — star cores keep their colour instead of blowing out into white discs. This is the largest visible improvement of anything considered here and also the cheapest.

## Vignetting correction from the frame itself

The original suggestion was to compare a rotated copy of the embedded JPEG against the unrotated one: stellar objects do not coincide after rotation, lens falloff is symmetric and does, so what survives is the vignetting.

The reasoning holds. Two practical refinements:

- Rotation is one instance of the general trick, and annulus statistics are the cheaper instance. Walking radially out from the optical centre and taking a median or low percentile of each thin annulus sees straight past the stars, since they are a tiny fraction of any annulus, and produces the falloff curve in one pass instead of one resample per rotation angle. Fit a low-order radial polynomial, or the classic cos⁴ model, to that curve to get the flat.
- The embedded JPEG is the wrong surface to measure. It is gamma encoded, while vignetting is multiplicative in linear light, so a fit made directly on it is wrong by the gamma exponent. Worse, most cameras apply their own lens shading profile when rendering that JPEG — Sony writes the parameters into the maker notes — so it can show far less falloff than the sensor data actually has, and a flat derived from it would under-correct. The green plane of the raw is the honest estimator and is already in hand at that point in the pipeline.

Related and worth separating: light pollution and airglow produce a broadly *linear* gradient across the frame, while vignetting is *radial*. Fitting both terms lets sky gradient be subtracted and falloff divided out independently. The sky gradient correction is wanted on nearly every wide-field frame; the flat is not, so they deserve separate toggles.

Both must be toggles regardless. A lunar frame, or any bright central subject, *is* a radial brightness excess, and the fit will happily identify the subject as vignetting and flatten it. A per-annulus median resists this better than a mean, but is not immune.

## Guided filtering, and why the camera's JPEG is the wrong guide

Using the embedded JPEG to shape a spatial filter is guided filtering, a real technique that runs at box-filter cost. It is the wrong guide for astro specifically: the camera has already crushed everything near the noise floor to black and sharpened what remains, so as a guide it asks for smoothing over exactly the faint nebulosity and dust that the mode exists to preserve, and asks for detail preservation only at star cores, which need no help. Self-guided filtering — a smoothed green plane guiding its own denoise — keeps the same O(n) structure with a guide that still contains the faint signal.

## Suggested order of work

1. An Astro toggle beside Tune doing black-level-accurate subtraction, per-channel highlight reconstruction and the piecewise shadow-lift/highlight-rolloff curve. No new pipeline, no performance risk, and the bulk of the visible gain.
2. Sky gradient and vignetting fits from the raw green plane, as two independent toggles, both off by default.
3. Anscombe VST with per-plane edge-aware denoise, at render scale for the fit view and full resolution only when zoomed or saving.

If step 1 already looks right on real frames, steps 2 and 3 become optional rather than load-bearing.
