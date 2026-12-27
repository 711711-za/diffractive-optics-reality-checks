# Four Reality Checks for Diffractive Optics

[中文说明](README_zh.md)

Diffractive networks look very good in simulation: a few phase layers, light passes through, the answer comes out. This repository collects four small numerical studies. Each started from a promising idea and asked one question:

> **Is the improvement still there once the comparison is fair?**

Much of the underlying physics is already known. What these studies add is numbers for concrete designs. Everything here is computer simulation; no device was built.

| Idea | Fair comparison | What was left |
|---|---|---|
| A curved-mirror cavity beats a flat phase device for undoing scattering | Let the flat device write the mirror's lens phase on its own pixels | A pixel-size rule: the loss builds up with every bounce |
| Entangled light helps sensing through scattering | Count the background photons first | A gain only where thermal background is strong, not at 810 nm |
| A diffractive layer sorts thermal radiation better than filters | Four broad, overlapping filters on the same aperture | The filters win; more light reaches the detectors |
| Only on-device training survives misalignment | Measure the errors from 32 images, then retrain in software | True for large errors only; software can repair moderate ones |

## 1. When does a flat phase device need a curved mirror?

**Idea.** Light bounces 12 times between two surfaces and is reshaped at each bounce, so that scattered light is sorted back into clean modes. Curved mirrors refocus the beam at every bounce. A flat phase device (such as a spatial light modulator) can write the same lens phase on its pixels, *if the pixels are small enough*.

**The usual limit.** At the edge of an aperture of width $D$, the lens phase for focal length $f$ changes by $\pi D p/(\lambda f)$ from one pixel of size $p$ to the next. Keeping this below π requires

$$p < \frac{\lambda f}{D},$$

which is 6.1 µm for the geometry here (λ = 0.81 µm, f = 1.8 mm, D = 240 µm).

**Why that is not enough.** Inside one pixel the phase is constant while the ideal lens keeps changing, so every bounce loses a little light. Averaging that error over a beam of root-mean-square radius $r$ (that is, $r^2 = \langle x^2 + y^2\rangle$) gives an estimate for $N$ bounces:

$$\eta \approx \exp\left(-\frac{N\theta^2}{12}\right), \qquad \theta = \frac{2\pi p\,r}{\lambda f}.$$

The pixel size needed for a given efficiency therefore shrinks as $1/\sqrt{N}$. The estimate assumes pixels without gaps, small phase steps, and lost light that never returns to the beam. It covers refocusing only, not the correction of scattering.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/pixel_size.png">
  <img src="figures/light/pixel_size.png" alt="Efficiency against pixel size">
</picture>

*(a) No scatterer: 16 modes refocused 12 times. (b) Undoing two scattering layers for the same 16 modes. Lines are means over three random scatterers, shading is the full range, and every design had the same number of optimization steps. The dotted line marks λf/D.*

- **The estimate works.** For refocusing alone it stays close to the full simulation and slightly below it (at 5 µm: 42 % estimated, 46 % simulated).
- **The usual limit is far too generous.** At 6 µm, just inside λf/D, only a third of the light survives 12 bounces. Keeping 80 % takes pixels of about 2.5 µm.
- **With scattering, the mirror still leads.** At 2.5 µm the flat device reaches 60 % and the curved mirror 77 %. At 5 µm it is 41 % against 75 %.
- **A good starting point helps only when the pixels are small.** At 2.5 µm, starting from the lens phase gives 60 % and starting from zero gives 41 %. At 5 µm both end at 41 %, and with larger pixels the lens start is the worse of the two.

So the mirror earns its place when there are many bounces and the pixels are not small. With few bounces or fine pixels, a flat device can come close. Reflection losses of the device itself are not included.

## 2. When does an entangled probe help?

Entangled light is often proposed for sensing through scattering. In theory its advantage over an ordinary laser comes from *background noise*, so the first thing to check is how much background there is.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/background_photons.png">
  <img src="figures/light/background_photons.png" alt="Entanglement advantage against background photons per mode">
</picture>

*Calculated advantage of an entangled probe with an optical-parametric-amplifier receiver over an ordinary laser with a lossless homodyne receiver. Probe brightness 5 × 10⁻⁴ photons per mode, target return 1 %. Dotted lines mark thermal background at 300 K, and the surface of the Sun as an upper limit for 810 nm.*

- With the receiver losses assumed here, the advantage appears only above about 0.3 background photons per mode. A loss-free receiver gains below that too, but little: 0.16 dB at 0.05.
- At room temperature that means roughly 9 THz and below. In visible and near-infrared light the thermal background is far lower. Even looking straight at the Sun gives only about 0.05 at 810 nm, and sunlit surfaces give much less.
- So a laboratory demonstration at 810 nm has to *add* noise to show a gain. Such an experiment tests the principle; it does not show that entanglement helps in an ordinary near-infrared scene.

## 3. Can a diffractive layer replace filters for thermal sensing?

**Idea.** Etched silicon layers send different infrared wavelengths (8–14 µm) to four detectors, so that a warm object's own radiation reveals its material. Four materials are tested, 1–5 K above a 300 K background.

**Fair comparison.** Four broad, overlapping filters with the same 3.2 mm aperture, the same detectors and the same classifier.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/thermal_routing.png">
  <img src="figures/light/thermal_routing.png" alt="Accuracy against detector noise">
</picture>

*Test accuracy against detector noise. Guessing gives 25 %. One training run per point, so differences of a few points are not meaningful.*

| Collected signal | Power on the four detectors |
|---|---|
| Four broad filters | 21.8 nW |
| Two diffractive layers | 15.2 nW |

- With quiet detectors the broad filters are clearly ahead (71.8 % against 58.5 %).
- At the noise level assumed for a real thermopile, every option is poor (40–45 %).
- The filters also delivered more light. In principle a layer that sends every wavelength to its own detector could collect more than filters, which discard part of the spectrum. The two-layer design here did not reach that.

Some simplifications in the model favoured the diffractive layers (a narrower range of incidence angles), so the comparison is, if anything, generous to them.

## 4. Does surviving misalignment require training on the device?

**Idea.** A four-layer network designed on a computer fails when its layers are shifted or slightly bent. Training directly on the built device repairs it.

**Fair comparison.** Software-only routes. One trains with random errors from the start. The other *measures* first: record the output for 32 known inputs, fit the errors that explain them, and retrain on a computer. The fit is done in two ways, with smooth errors only or with a free phase error for every pixel.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/misalignment.png">
  <img src="figures/light/misalignment.png" alt="Accuracy after five ways of handling misalignment">
</picture>

*Four-class pattern recognition; the dotted line is guessing. Bars are means over eight simulated devices (circles), and all five methods face the same devices. (a) Layer shift and smooth bending grow together. (b) The smallest case of (a), with an extra random phase error on every pixel.*

| Largest shift, largest bending | As designed | Random-error training | Fit every pixel, then retrain | Train on the device |
|---|---|---|---|---|
| ±1 pixel, 1 rad | 72.7 % | 96.9 % | 99.8 % | 99.8 % |
| ±2 pixels, 2 rad | 37.8 % | 85.1 % | 99.6 % | 99.8 % |
| ±3 pixels, 3 rad | 31.7 % | 69.6 % | 66.2 % | 99.8 % |

- **Moderate errors can be repaired in software.** Up to ±2 pixels and 2 rad, 32 calibration images are enough to match on-device training.
- **Large errors cannot, at least not this way.** At ±3 pixels and 3 rad, or with 1 rad of random error per pixel, the fit often settles on a wrong set of errors. Only on-device training still works.
- **The fit has to allow the right kind of error.** With 0.5 rad of random error per pixel, fitting smooth errors alone gives 54 %, and fitting every pixel gives 94 %.
- **Changing the masks during calibration helps in one case.** Spreading the same 32 images over four mask settings raises the hardest case in (a) from 66 % to 80 %, but one of the eight devices is still not repaired. It does not help against random pixel errors.

Two conditions apply. Retraining after a measurement needs a programmable device, such as a spatial light modulator; printed layers would have to be made again. On-device training is idealized here: it uses exact gradients and 640 training images, which a real device would have to measure.

## What the four have in common

1. **Ask what accumulates.** One bounce off a pixelated lens looks almost perfect. Twelve do not.
2. **Count photons before counting layers.** A better spectral or spatial pattern does not help if less light reaches the detector.
3. **Compare with the cheapest fix.** The question is not "does it beat doing nothing?" but "does it beat a calibration or four filters?"

## Related work

- X. Lin et al., [All-optical machine learning using diffractive deep neural networks](https://doi.org/10.1126/science.aat8084) (2018): the origin of this type of network.
- J.-F. Morizur et al., [Programmable unitary spatial mode manipulation](https://doi.org/10.1364/JOSAA.27.002524) (2010), and N. K. Fontaine et al., [Laguerre-Gaussian mode sorter](https://doi.org/10.1038/s41467-019-09840-4) (2019): reshaping light over many bounces, as in section 1.
- S.-H. Tan et al., [Quantum illumination with Gaussian states](https://doi.org/10.1103/PhysRevLett.101.253601) (2008): the theory behind section 2.
- S. Guha and B. I. Erkmen, [Gaussian-state quantum-illumination receivers for target detection](https://arxiv.org/abs/0911.0950) (2009): the receiver used in section 2.
- Z. Zhang et al., [Entanglement-enhanced sensing in a lossy and noisy environment](https://arxiv.org/abs/1411.5969) (2015): an experiment with added noise.
- N. H. Valencia et al., [Unscrambling entanglement through a complex medium](https://arxiv.org/abs/1910.04490) (2020): correcting scattering for entangled light.
- D. Mengu et al., [Misalignment resilient diffractive optical networks](https://doi.org/10.1515/nanoph-2020-0291) (2020): training with random errors.
- T. Zhou et al., [In situ optical backpropagation training of diffractive optical neural networks](https://doi.org/10.1364/PRJ.389553) (2020), and L. G. Wright et al., [Deep physical neural networks trained with backpropagation](https://doi.org/10.1038/s41586-021-04223-6) (2022): training on the device.

## Code and data

The simulation code and data are available on request.

## Acknowledgements

The ideas, simulations, figures and text were produced with substantial help from AI coding assistants, and the numbers have not been independently reproduced.
