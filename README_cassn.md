<!--
DataLab Project Template

Replace allcaps text with your project details. PROJECT_NAME should be your
project's short name.

On GitHub, name the project repository according to the following format:

YEAR_COLLABORATOR_PROJECT_NAME

The project's Google Drive directory should also follow this format.

In the listing of directories, delete anything that isn't relevant to your
project.
-->

# California Sentinel Sites for Nature (CASSN) Startup Project

[top]: #california-sentinel-sites-for-nature-cassn-startup-project

_CASSN Team: Dr. Collin Bode, Dr. Gary Bucciarelli, John Imperato_

_UCD DataLab Consultants: Dr. Pamela Reynolds, Dr. Nick Ulle, Colton Baumler_

_UCSD SCIL Team: Melissa Floca, Katie O'Laughlin_

_Student Team: Aadil Farooqui, Ava Wren, Andrew Hui, Danielle Barlev, Nicolas Barbieri-Low_  

This repository contains documentation and code for the 2026 California Sentinel Sites for Nature (CASSN) project. The project is in collaboration with the UC Nature and the California Department of Fish and Wildlife (CDFW), along with other organizations. More general information about CASSN can be found [here](cassn.org).

The goal of our collaboration is to develop an automated system for unifying data/metadata from several wildlife databases/processing services ([Wildlife Insights](https://www.wildlifeinsights.org/), [Wildlife Sound Hub](https://wildlifesoundhub.org/), NABat/[SonoBat](https://sonobat.com/) and [Motus](https://motus.org/) to then provide as reference to endpoint data discovery platforms (National Data Platform ([NDP](https://nationaldataplatform.org/)), Global Biodiversity Information Facility ([GBIF](https://www.gbif.org/)).

Overarching objectives (as of 05/04/2026) include:

- Finalizing metadata mapping (which fields match among inputs/directly transpose to an output)

- Updating workflow diagram to reflect the latest changes from the CASSN team

- Writing functions in R to read and confirm the structure of various data
  
  - This, in turn, will lay the foundation to build an R package to bundle the various functions and output a novel, unified metadata schema for wildlife tracking

For more details and up-to-date information, check this repo's GitHub Issues.

Links:

* [Project Google Drive][google]

[google]: https://drive.google.com/drive/folders/1xf6XPLORpy78lkNNnX8OQYwKbQPqLY4v

## File and Directory Structure

> [!IMPORTANT]
> 
> Do not commit large files (> 1 MB) to the repository. Upload these to cloud
> storage (such as Google Drive or Box) instead.
> 
> When you clone this repository, Git will not necessarily create directories
> that only contain large, untracked files (typically `data/` and `outputs/`).
> Instead you must manually create these directories and download their files
> from cloud storage.

The directory structure for the project is:

```
data/           Data sets
docs/           Supporting documents
└── misc/       Miscellaneous items (meetings notes, agreements, etc.)
└── dict/       Data dictionaries
└── figures/    Workflow diagrams, graphics, etc.
models/         Trained and serialized models
notebooks/      Notebooks (`.ipynb`, `.Rmd`, ...)
outputs/        Outputs from the code, including intermediate data sets
reports/        HTML or PDF reports generated from notebooks
└── figures/    Graphics and figures to be used in reporting
src/            Python/Java/... (non-R) source code
R/              R source code
.gitattributes  Paths Git should give special treatment
.gitignore      Paths Git should ignore
LICENSE         License for the project
README.md       This file
```

<!--
The files in the `data/` directory are:

```

```
-->

([back to top][top])

## Installation

([back to top][top])

## Contributing

([back to top][top])
