# Preliminary Design of a Compact 7P Lens for a 1/3.6-inch Smartphone Sensor

Technical optical design report - July 2026

## Abstract

This report presents the preliminary design and validation of a compact smartphone-type lens developed in Zemax for a 1/3.6-inch class image sensor. The final configuration is a 7P aspheric architecture working at F/# 1.8 over a maximum half-field of 38 degrees. The design was optimized and assessed at the d-line wavelength of 0.5876 um. The result is a physically plausible preliminary lens with a total axial length below 7 mm and positive edge thickness values. It should not be interpreted as a final smartphone camera objective: the residual MTF loss, distortion, field curvature, and lack of polychromatic optimization remain the main limits.

## 1. Introduction

The objective of this project was to design a compact camera lens representative of a smartphone optical module. The work focused on a credible preliminary optical configuration rather than a production-ready objective. The design was developed and evaluated in Zemax using sequential optical design tools, with attention paid to compactness, field coverage, ray trace feasibility, spot size, residual aberrations, and basic mechanical plausibility.

The initial target used a larger sensor format. Early first-order and layout studies showed that this target imposed a high image height and made it difficult to keep both a compact total track and acceptable off-axis image quality. The specification was therefore revised toward a 1/3.6-inch class sensor. This revision is an engineering trade-off: it reduces image height while preserving a wide field and a compact axial envelope.

## 2. Final Specification

| Parameter | Value |
|---|---|
| Lens type | Compact smartphone-type imaging lens |
| Final architecture | 7P aspheric lens |
| Target sensor | 1/3.6-inch class |
| Maximum half-field | 38 degrees |
| Aperture | Image-space F/# 1.8 |
| Total axial length | 6.55390 mm |
| Image height at 38 degrees | 2.408 mm |
| Primary wavelength | d-line, 0.5876 um |
| Analyzed fields | 0, 12, 20, 28, 34, and 38 degrees |
| Materials used | E48R, OKP4HT, and N-BK7 for the IR-filter or cover-glass group |

![Aperture setting](figures/fig09_aperture_setting.png)

Figure 1. Aperture setting used for the final Zemax model. The system is defined with an image-space F/# of 1.8.

## 3. Optical Design Strategy

The design followed a conventional optical engineering workflow. A first compact multi-lens layout was established, then several architecture families were explored. A 6P solution was considered first, but it left significant residual off-axis aberrations at the larger fields. The final design therefore moved to a 7P architecture, giving more degrees of freedom for the distribution of power and for the correction of field-dependent aberrations.

Aspheric surfaces were used throughout the powered lens group. This is consistent with compact camera lenses, where the element count and total track length are tightly constrained. The final design keeps the total axial length below 7 mm while covering a 38-degree half-field.

## 4. Final Architecture

The final lens uses seven powered elements followed by a plane-parallel filter or cover-glass section and the image plane. The stop is located inside the lens group. The prescription uses aspheric surfaces on the powered elements, with E48R and OKP4HT used in the lens stack and N-BK7 used for the flat glass elements near the image plane.

![Final optical layout](figures/fig01_layout.png)

Figure 2. Final 7P aspheric optical layout. The maximum field is 38 degrees and the reported total axial length is 6.55390 mm.

![Final Zemax prescription](figures/fig02_prescription.png)

Figure 3. Final Zemax prescription view showing radii, thicknesses, materials, clear semi-diameters, and aspheric coefficients.

| Group | Surfaces | Type | Comment |
|---|---:|---|---|
| L1 | 1-2 | Even asphere | E48R front element |
| L2 | 3-4 | Even asphere | OKP4HT element, stop at rear surface |
| L3 | 5-6 | Even asphere | E48R element |
| L4 | 7-8 | Even asphere | OKP4HT element |
| L5 | 9-10 | Even asphere | E48R element |
| L6 | 11-12 | Even asphere | E48R element |
| L7 | 13-14 | Even asphere | OKP4HT element |
| Filter / cover glass | 15-18 | Standard planes | N-BK7 flat glass and air gaps before the image plane |

## 5. Geometric Validation

The final layout satisfies the main geometric constraints of the revised specification. The reported total axial length is 6.55390 mm, and the 38-degree field reaches an image height of 2.408 mm. The clear semi-diameters increase toward the rear group, reaching 2.7 mm near the filter and image plane.

The edge-thickness check is positive on all listed surfaces. The minimum edge thickness is approximately 0.0647 mm. The limiting surfaces are surface 12 at about 0.0647 mm and surface 2 at about 0.0670 mm. This confirms that the layout is geometrically plausible, but the mechanical margin remains small on those surfaces.

![Edge-thickness verification](figures/fig04_edge_thickness.png)

Figure 4. Edge-thickness verification. All listed edge-thickness values are positive; the smallest value is approximately 0.0647 mm.

## 6. Spot Diagram Analysis

The spot diagram was evaluated at the d-line wavelength for six field positions. The center and mid-field performance are reasonably controlled for a preliminary compact design. The degradation becomes clear at 28 degrees and increases strongly toward the 38-degree edge field.

![Spot diagram](figures/fig03_spot_diagram.png)

Figure 5. D-line spot diagram for fields of 0, 12, 20, 28, 34, and 38 degrees. The spot size increases at the largest fields.

| Field angle | Image height | RMS spot radius |
|---:|---:|---:|
| 0 degrees | 0.000 mm | 16.13 um |
| 12 degrees | 0.781 mm | 11.49 um |
| 20 degrees | 1.297 mm | 18.41 um |
| 28 degrees | 1.801 mm | 36.12 um |
| 34 degrees | 2.167 mm | 52.05 um |
| 38 degrees | 2.408 mm | 83.98 um |

The result is credible as a d-line preliminary design, but it is not close to a final high-performance smartphone objective.

## 7. Residual Aberrations

The transverse ray fan shows the remaining aberration content after optimization. The low and mid fields remain relatively compact, while the largest fields show stronger residual curves. This behavior is consistent with the spot diagram trend and indicates that the main remaining errors are field-dependent.

![Transverse ray fan](figures/fig05_ray_fan.png)

Figure 6. Transverse ray fan at the image surface. Residual aberrations are mainly visible at the larger field angles.

The field curvature and distortion plot gives a second view of the off-axis limitations. The reported sagittal field curvature is 0.4220 mm, and the tangential field curvature is 0.2463 mm. The maximum F-tan(theta) distortion is 17.54 percent. The field curvature and astigmatism are reduced enough to support a plausible preliminary image, but the distortion remains high.

![Field curvature and distortion](figures/fig06_field_curvature_distortion.png)

Figure 7. Field curvature and F-tan(theta) distortion. The residual distortion reaches 17.54 percent at the largest field.

## 8. MTF Analysis

The diffraction MTF plot was calculated at 0.5876 um. It provides a stricter image-quality assessment than RMS spot radius alone. The design keeps usable contrast at low spatial frequency, but the contrast falls quickly at medium and high spatial frequencies, especially away from the axis.

![MTF](figures/fig07_mtf.png)

Figure 8. D-line diffraction MTF at 0.5876 um. The contrast is limited at medium and high spatial frequencies.

This MTF result is the main caution on the current design. The spot diagram confirms that the layout can form an image in d-line, but the MTF shows that further work is required before the design could be considered suitable for a final imaging objective.

## 9. Qualitative Image Simulation

A geometric image simulation was generated as a qualitative check. It shows the expected image degradation from the current residual aberrations and distortion. This simulation is useful for interpreting the optical plots, but it is not a substitute for polychromatic MTF, tolerance analysis, or sensor-level evaluation.

![Image simulation](figures/fig08_image_simulation.png)

Figure 9. Qualitative geometric image simulation from the final preliminary design. Blur and residual off-axis errors remain visible.

## 10. Performance Summary

| Metric | Value | Status | Comment |
|---|---:|---|---|
| F/# | 1.8 | OK | Meets the target aperture. |
| Total axial length | 6.55390 mm | OK | Below the 7 mm compactness target. |
| Image height at 38 degrees | 2.408 mm | OK | Consistent with the 1/3.6-inch class target. |
| RMS spot, 0 degrees | 16.13 um | OK | Acceptable for the preliminary d-line model. |
| RMS spot, 12 degrees | 11.49 um | OK | Best field result in the current model. |
| RMS spot, 20 degrees | 18.41 um | OK | Still controlled. |
| RMS spot, 28 degrees | 36.12 um | Improve | Off-axis degradation begins. |
| RMS spot, 34 degrees | 52.05 um | Improve | Significant residual aberrations. |
| RMS spot, 38 degrees | 83.98 um | Improve | Edge-field quality is the main spot-size limit. |
| Minimum edge thickness | 0.0647 mm | Improve | Positive but mechanically tight. |
| Sagittal field curvature | 0.4220 mm | Improve | Residual field curvature remains. |
| Tangential field curvature | 0.2463 mm | Improve | Residual astigmatism remains. |
| Maximum distortion | 17.54% | Improve | Distortion is high for the current optical model. |
| MTF | Limited at medium/high frequency | Improve | Requires dedicated MTF optimization. |

## 11. Possible Improvements

The next optical steps should remain focused and measurable:

- Optimize the design over the F, d, and C spectral lines instead of d-line only.
- Optimize directly on MTF rather than relying mainly on RMS spot radius.
- Adjust the final focus position using an MTF-based criterion.
- Reduce F-tan(theta) distortion while monitoring edge thickness.
- Reduce residual field curvature and astigmatism at 34 and 38 degrees.
- Increase the minimum edge-thickness margin on the limiting surfaces.
- Evaluate chief ray angle and relative illumination.
- Replace simplified material assumptions with a tighter set of real optical materials if required.

## 12. Conclusion

The project produced a compact preliminary 7P aspheric design for a 1/3.6-inch class smartphone sensor. The final Zemax layout reports a 6.55390 mm total axial length, F/# 1.8 aperture, and a maximum half-field of 38 degrees. The design is geometrically plausible, with positive edge-thickness values and no obvious collision in the reported layout.

The d-line spot diagram shows a useful improvement over simpler preliminary architectures, especially near the center and mid-field. The main remaining limits are the edge-field spot size, the 17.54 percent distortion, residual field curvature, and the MTF drop at medium and high spatial frequencies. The design should therefore be viewed as a credible preliminary optical study, not as a diffraction-limited or production-ready smartphone camera lens.
