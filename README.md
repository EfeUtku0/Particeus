# Particeus

Particeus is a desktop application that finds, measures and classifies the
particles in scanning electron microscopy (SEM) images. It gives the size and
shape of every measured particle, the size distribution of the whole image, and
the data behind it. No coding is needed.

[Features](#features) · [Availability](#availability) · [Contact](#contact) · [How to cite](#how-to-cite)

![The Particeus window: particles coloured by morphology, with the size distribution of each class](docs/app.webp)

## Why Particeus

Particle sizes in SEM images are often measured by hand, one line at a time, on
a few dozen particles. This is slow, and the result depends on which particles
were picked. Particeus measures all the particles it finds with the same rules,
so the distribution rests on the whole image and someone else can reproduce it.

## From image to result

![The same particles three times: the original image, with sizes, and coloured by morphology](docs/readings.webp)

The same particles three times: as they came from the microscope, with their
sizes, and coloured by morphology. The dimmed particles are mostly hidden or cut
by the frame, so they are left out of the statistics.

## Size values

![An image with the diameters of some particles, and its size distribution with the mean, standard deviation, D10, D50 and D90](docs/size-values.webp)

The diameters of a few particles, and the values of the whole image beside them.
D10, D50 and D90 are the sizes that 10, 50 and 90 % of the particles are smaller
than. Sizes need no classes. Morphology is an extra you can turn off.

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
- **Rules.** Particles cut by the frame or mostly hidden are counted but left
  out of the size statistics. You can change these rules and save them.
- **Corrections.** Add, erase, split or merge particles by hand, with undo.
- **Export.** Images and charts as PNG, TIFF or PDF, and an Excel workbook with
  every particle.

![The class settings and the export window](docs/dialogs.webp)

Everything runs on your own computer. Images are never uploaded, moved or
changed.

## Availability

Particeus is under active development, and a paper describing the method is in
preparation. The application and its source code will be released together with
the paper. This page shows what it does until then.

If you would like to try it on your own images before that, please get in touch.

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
[Zenodo, 2024](https://doi.org/10.5281/zenodo.13319739), CC BY 4.0. The other
photographs are our own.

## Rights

© 2026 Efe Utku Özdem. The text and images on this page may not be reused
without permission, except for the silica spheres, which keep their own license.
