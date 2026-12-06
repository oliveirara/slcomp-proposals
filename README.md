# slcomp-proposals

Colour images of strong lensing candidates selected for observing proposals from [LaStBeRu](https://github.com/CosmoObs/slcomp), the compilation of strong lensing systems.

## Contents

`mosaics/` has one PNG per system, named by its `JNAME`. Each mosaic puts side by side every 20″ colour image of the system in the catalogue, North up and East left, one panel per survey:

* panels named after a survey (CFHTLenS, DES, DESI Legacy, HSC, KiDS, RCSLenS) are made from the survey's FITS cutouts with [Trilogy](https://github.com/oliveirara/trilogy);
* panels marked **(LSB)** are colour JPEGs from the [DESI Legacy Sky Browser](https://www.legacysurvey.org/viewer) (DESI Legacy, DES, HSC and SDSS).

The mosaics are shown next to the catalogue data in the [proposals spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vQhpKpIYm_-k7zxWJM1OPAGslm4GMr2O1Hogqz3qyCV6_heqtXTOmScxlcuuWRSqxgTa0doIXCQZvtQ/pubhtml?gid=0&single=true), which loads each image with `=IMAGE("https://raw.githubusercontent.com/oliveirara/slcomp-proposals/main/mosaics/<JNAME>.png")`.

## Selection

The 366 systems come from the [proposals notebook](https://github.com/CosmoObs/slcomp/blob/main/notebooks/proposals/proposals.ipynb) of LaStBeRu v1.1, a target list for the SOAR telescope:

* lens candidates observable from Cerro Pachón: 6 h ≤ RA ≤ 20 h and −75° ≤ Dec ≤ +15°;
* known lens and source redshifts;
* i-band magnitude ≤ 19, or no i magnitude;
* galaxy-scale lenses, or lens type not reported;
* at least one 20″ colour image.

The notebook writes the table (`proposals.csv`) and the mosaics; the catalogue data and the original images are in the LaStBeRu S3 bucket (see the [LaStBeRu README](https://github.com/CosmoObs/slcomp#download-data)).
