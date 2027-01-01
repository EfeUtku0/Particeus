# Particeus

Particeus is a desktop application that finds, measures and classifies the
particles in scanning electron microscopy (SEM) images. It gives the size and
shape of every measured particle, the size distribution of the whole image, and
the data behind it. No coding is needed. It runs on macOS and Windows.

Particeus is not public yet. It will be released together with the paper. To try
it earlier on your own images, [get in touch](#contact).

[Features](#features) · [Availability](#availability) · [Contact](#contact) · [How to cite](#how-to-cite)

![The Particeus window: particles coloured by morphology, with the size distribution of each class](docs/window.webp)

## Why Particeus

Particle sizes in SEM images are often measured by hand, one line at a time, on
a few dozen particles. This is slow, and the result depends on which particles
were picked. Particeus applies the same rules to every particle it finds, so the
distribution rests on the whole image and someone else can reproduce it.

## From image to result

![The same particles three times: the original image, with sizes, and coloured by morphology](docs/readings.webp)

The same particles three times: as they came from the microscope, with their
sizes, and coloured by morphology. The dimmed particles are too covered by others
or too cut by the frame to be measured, so they are left out of the statistics.

## Size values

![An image with the diameters of some particles, and its size distribution with the mean, standard deviation, D10, D50 and D90](docs/size-values.webp)

The diameters of a few particles, and the values of the whole image beside them.
D50 is the median: half of the particles are smaller. In the same way, 10 % are
smaller than D10 and 90 % are smaller than D90, counted by number of particles.
Sizes need no classes. Morphology is an extra you can turn off.

## Scale from the image file

<img src="docs/scale.webp" alt="The Scale tool on an image of silica spheres: the scale from the Zeiss file, with two marks on the scale bar" width="75%">

Many microscopes write the pixel size into the image file. Particeus reads it, so
you do not have to draw over the scale bar first. The two marks let you check the
result against the bar: here the file gives 1.953 nm per pixel, and the 200 nm
bar measures 199 nm.

## Morphology charts (optional)

![Three charts of the same particles: count, share and volume by class](docs/charts.webp)

- **Count.** How many particles there are of each size, split by class.
- **Share.** Which class dominates at which size.
- **Volume.** How much of the material each class makes up.

Several images can be selected and charted together. These charts are from five
images and 1650 measured particles. Every chart can be enlarged, with a table of
the mean, standard deviation, D10, D50 and D90 of each class.

## Tools

<table>
<tr>
<td width="33%"><img src="docs/tool-diam.webp" alt="Diameters in nanometres" width="100%"></td>
<td width="33%"><img src="docs/tool-circ.webp" alt="Circularity values" width="100%"></td>
<td width="33%"><img src="docs/tool-aspect.webp" alt="Aspect ratio values" width="100%"></td>
</tr>
<tr>
<td><b>Diameter</b> of any particle you click</td>
<td><b>Circularity</b>, 1 for a perfect circle</td>
<td><b>Aspect ratio</b>, width over length</td>
</tr>
<tr>
<td width="33%"><img src="docs/tool-cert.webp" alt="Certainty percentages" width="100%"></td>
<td width="33%"><img src="docs/tool-ruler.webp" alt="A ruler across the image" width="100%"></td>
<td width="33%"><img src="docs/tool-text.webp" alt="A figure label on the image" width="100%"></td>
</tr>
<tr>
<td><b>Certainty</b> of the morphology class</td>
<td><b>Ruler</b> between any two points</td>
<td><b>Text</b> for figure labels</td>
</tr>
</table>

## Features

- **Particle detection.** Finds separate, touching and partly hidden particles.
- **Size.** Equivalent circle diameter, length and width, with mean, standard
  deviation, D10, D50 and D90.
- **Shape.** Circularity (4πA/P²) and aspect ratio.
- **Scale.** Read from the image files of Thermo Fisher (FEI), Zeiss, JEOL,
  Hitachi and Tescan microscopes, or from the info bar on the image. When
  neither can be read, you set it on the scale bar with two marks.
- **Morphology.** Sorts particles by their internal structure. You can rename
  and recolour the classes, add your own, and train the classifier on your own
  labels.
- **Rules.** Particles that are too cut by the frame or too covered by others are
  counted but left out of the size statistics. You can change these rules and
  save them.
- **Corrections.** Add, erase, split or merge particles by hand, with undo.
- **Export.** Images and charts as PNG, TIFF or PDF, and an Excel workbook with
  every particle.

<img src="docs/export-window.webp" alt="The export window: photos, charts and an Excel workbook" width="65%">

Everything runs on your own computer. Images are never uploaded, moved or
changed.

## Availability

Particeus is under active development, and a paper describing the method is in
preparation. The application, for macOS and Windows, and its source code will be
released together with the paper. This page shows what it does until then.

## Contact

Questions and feedback are welcome at
[eu.ozdd@gmail.com](mailto:eu.ozdd@gmail.com), or as an
[issue](https://github.com/EfeUtku0/Particeus/issues) on this page.

## Good to know

- The result depends on the scale and on the outlines, so check both before you
  use the numbers.
- Very small particles, a few pixels wide, are measured less precisely. Use a
  higher magnification for them.
- The morphology classes that come with the app were trained on one type of
  particle. For other particles, train it on your own labels first. Size and
  shape do not depend on these classes.

## How to cite

Until the paper is out, please cite this page:

```bibtex
@misc{ozdem_particeus,
  author = {{\"O}zdem, Efe Utku},
  title  = {Particeus: particle analysis for {SEM} images},
  year   = {2026},
  url    = {https://github.com/EfeUtku0/Particeus}
}
```

## Acknowledgements

Particles are segmented with [Cellpose](https://github.com/MouseLand/cellpose)
and the text on the info bar is read with
[EasyOCR](https://github.com/JaidedAI/EasyOCR). Particeus also builds on
PyTorch, OpenCV, scikit-image, PySide6 and matplotlib.

The silica spheres on this page are from Wu et al.,
[Zenodo, 2024](https://doi.org/10.5281/zenodo.13319739),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Some were cropped, and
the labels and marks were added in Particeus. The other photographs are our own.

## Rights

© 2026 Efe Utku Özdem. The text and images on this page may not be reused
without permission, except for the silica spheres, which keep their own license.
