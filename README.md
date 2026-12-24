# A City of Galaxies: Abell 3128 Through the Eyes of Roman

![False-colour Roman mosaic of the galaxy cluster Abell 3128](Abell3128_Roman_final_Mosaic.jpg)

A colour mosaic of the galaxy cluster Abell 3128, made from public Level 3 images taken by the Wide Field Instrument on NASA's Nancy Grace Roman Space Telescope in October 2026.

## At a glance

| | |
|---|---|
| Input | 354 Roman WFI Level 3 images (118 sky cells in each of 3 filters) |
| Colours | R = F158, G = F106, B = F062 (false colour) |
| Mosaic scale | 0.55 arcsec per pixel (the image above is reduced) |
| Orientation | North is 75.5° left of vertical; east is 90° counter-clockwise from north |

## Quality check

All three mosaics were tested on unsaturated stars from the Gaia DR3 catalogue:

| Test | F062 | F106 | F158 |
|---|---|---|---|
| Stars used | 788 | 760 | 761 |
| Brightness, mosaic / original images (median) | 1.0004 | 0.9992 | 0.9991 |
| Brightness, robust scatter | 0.0014 | 0.0010 | 0.0010 |
| Median position offset from Gaia (RA, Dec) | 4.9, 1.3 mas | 7.1, 2.5 mas | 10.3, 2.9 mas |
| Median shift relative to F062 (RA, Dec) | reference | 2.3, 0.8 mas | 4.7, 1.1 mas |

Positions were measured on the original images. One mosaic pixel is 550 mas.

The picture is for display. The large-scale sky gradient was removed and the cores of saturated stars were filled with white, so it should not be used for measurements.

## Tools

Python, Astropy, Photutils, roman_datamodels, Google Colab. Code was written with AI assistance.

## Code

Available on request.

## Credits

Data: NASA, STScI. Star catalogue: ESA/Gaia/DPAC. 

Mosaic and image processing: Mohammed Alhusseini. 

This is an independent student project and is not affiliated with or endorsed by NASA.
