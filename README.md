# Age of a Tree from a Cut Trunk Image

How old is this tree? This project answers that from a single photo of its cut trunk, by counting the tree rings
with classical image processing.

*A midterm project for EE 475 Introduction to Image Processing, Boğaziçi University, 2026-2027 Fall.*

<p align="center"><img src="data/tree_trunk.jpg" width="420" alt="Photo of the cut trunk"></p>

## Idea

Every year a tree adds one light ring and one dark ring. So the age of a tree is the number of dark rings from
the center of the rings (the **pith**) to the bark.

Counting them on this photo is not easy: it is dark, the light is uneven, the wood grain and cracks are strong,
and the pith is not in the middle of the trunk.

## How it works

**1. Gray level image.** The rings are changes in brightness, so the color photo is turned into one gray level
image.

**2. Find the trunk.** The wood is orange and the background is gray, so the difference between the red and blue
channels separates them. Its border is the bark, where the counting stops.

<p align="center"><img src="figures/step2_trunk.png" width="80%" alt="Trunk region"></p>

**3. Make the rings clear.** A band-pass filter in the frequency domain removes the slow changes of light and the
fine wood grain, and keeps the rings. Histogram equalization (left) is not enough: the shaded side stays dark.

![Band-pass filter](figures/step3_bandpass.png)

**4. Find the pith.** The rings are roughly circles around the pith, so at every ring the gradient points toward
it. Each strong edge pixel draws a line along its gradient, and the point where most lines meet is the pith.
This radial voting idea comes from Dendro-AutoCount [2]. The pith is close to the left side, so the rings are
widest on the right side, and we count there along 9 lines.

![Pith and the 9 lines](figures/step4_pith.png)

**5. Count the rings.** Along each line the brightness drops at every dark ring (top: a strip along one line,
middle: its brightness). Each dip is counted as one ring. The age is the median of the 9 counts, so one bad line
(for example along a crack) does not change it much.

![Counting](figures/step5_result.png)

## Results

The 9 lines give between 27 and 35 rings. The median is **32**, so the tree is about **32 years old**.

Why only the right (east) side? On the left side the rings are pressed together near the pith and many of them
merge, so counting there gives far fewer rings (a median of 18).

![Counts in all directions](figures/check_directions.png)

## Repository structure

```
.
├── notebooks/
│   └── tree_age.ipynb          # the full method, steps 1 to 5
├── data/
│   └── tree_trunk.jpg          # input photo
├── figures/                    # figures made by the notebook
├── report/
│   └── EE475_report.pdf
├── presentation/
│   └── EE475_presentation.pptx
├── requirements.txt
├── LICENSE
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook tree_age.ipynb
```

Run the notebook from top to bottom. It runs on a CPU in under a minute and saves the figures to `figures/`.

## References

1. R. C. Gonzalez and R. E. Woods, *Digital Image Processing*, 4th ed., Pearson, 2018.
2. S. Nuanmeesri and L. Poomhiran, "Dendro-AutoCount Enhanced Using Pith Localization and Peak Analysis Method
   for Anomalous Images," *Mathematics*, vol. 14, no. 1, art. 94, 2026. doi: 10.3390/math14010094
3. K. Norell, "An Automatic Method for Counting Annual Rings in Noisy Sawmill Images," *ICIAP 2009*, LNCS 5716,
   Springer, 2009.
4. R. Schraml and A. Uhl, "Pith Estimation on Rough Log End Images Using Local Fourier Spectrum Analysis,"
   *CGIM 2013*, Innsbruck, 2013.

## Author

Ömer Yasin Çur, Boğaziçi University, Electrical and Electronics Engineering.

Released under the MIT License (see LICENSE).
