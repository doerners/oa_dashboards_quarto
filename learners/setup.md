---
title: Setup
---

## Software Setup

You need a laptop on which you can install software. If you do not have
administrator rights, ask your IT department to install it for you.

### Installing R and RStudio

To follow this lesson, you need to install R and RStudio. The lesson depends on **R version 4.1** or newer. 
Please follow the Carpentries installation instructions for installing R and RStudio for your operating system:

- [R/RStudio installation on Windows](https://carpentries.github.io/workshop-template/install_instructions/#r)
- [R/RStudio installation on MacOS](https://carpentries.github.io/workshop-template/install_instructions/#r)
- [R/RStudio installation on Linux](https://carpentries.github.io/workshop-template/install_instructions/#r)

### Installing Quarto

> A stable release of Quarto is bundled with RStudio v2022.07.1, and later. Upgrading to new versions of RStudio in the future will also upgrade the bundled Quarto version ([Posit user guide](https://docs.posit.co/ide/user/ide/guide/documents/quarto-project.html)). 

**You will not need to install Quarto separately** unless you want to upgrade Quarto out of sync with the bundled version in RStudio. 
However, Quarto dashboards require **Quarto version 1.4** or newer. 

To check your Quarto version, open the Terminal tab in RStudio and type `quarto --version`. If your Quarto version is older than 1.4, update
RStudio or install Quarto from: <https://quarto.org/docs/get-started/>

### Updating R and RStudio

This lesson was developed and tested with R version 4.6.2 and RStudio version 2026.11.0+203. 

If you already have R and RStudio installed, please check if your R version is up to date:

- When you open RStudio your R version will be printed in the console on the bottom left. Alternatively, you can type `sessionInfo()` into the console. If your R version is 4.6.2 or later, you do not need to update R for this lesson. If your version of R is older than that, download and install the latest version of R from the R project website [for Windows](https://cran.r-project.org/bin/windows/base/), [for MacOS](https://cran.r-project.org/bin/macosx/), or [for Linux](https://cran.r-project.org/bin/linux/).
- It is not necessary to remove old versions of R from your system, but if you wish to do so you can check [How do I uninstall R?](https://cran.r-project.org/bin/windows/base/rw-FAQ.html#How-do-I-UNinstall-R_003f) 
- After installing a new version of R, you will have to reinstall all your packages with the new version.
- To update RStudio to the latest version, open RStudio and click on `Help > Check for Updates`. If a new version is available follow the instruction on screen. By default, RStudio will also automatically notify you of new versions every once in a while.


### Installing R Packages

**Please do this step even if you have used R and RStudio before, because packages may be missing or outdated.** 
For this lesson we will install the R packages `tidyverse`, `DT`, `rmarkdown` and `knitr`. To install, copy 
the following line into the Console pane in RStudio and wait until the process is complete:

```r
install.packages(c("tidyverse", "DT", "knitr", "rmarkdown"))
```

## Downloading the Data

Download the
[data ZIP file](https://github.com/doerners/oa_dashboards_quarto/raw/refs/heads/main/data/oa_data.zip)
and unzip it. Note the location (e.g., your desktop) where you saved the
files.

The unzipped `oa_data` folder contains two CSV files with open access data for
two institutions: the University of Göttingen (`oa_data_ugoe.csv`) and
Humboldt-Universität zu Berlin (`oa_data_hu.csv`). You will work with the first
file throughout the lesson and use the second one at the end.

The files are based on a subset of the Journal Checker Tool articles file from
the *OPENBIB: Selected curated open metadata based on OpenAlex* data set,
published on [Zenodo](https://doi.org/10.5281/zenodo.15308680) under a CC0
license. The data was enriched with open access information from
[OpenAlex](https://help.openalex.org/data/), which is also available under a
CC0 license. For this lesson, the data was cleaned so that each row is one
article. Every article is covered by a transformative agreement. The numbers
in this lesson are therefore examples and do not describe the
complete publication output of an institution.

Both files contain the following columns:


| Column             | Description                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| `doi`              | Digital Object Identifier (DOI) of the article                                                    |
| `issn_l`           | Linking ISSN of the journal in which the article was published                                    |
| `ror`              | Research Organization Registry (ROR) identifier of the corresponding author's institution         |
| `institution`      | Display name of the corresponding author's institution                                            |
| `esac_id`          | ESAC Registry identifier of the transformative agreement under which the article was published    |
| `publication_year` | Year in which the article was published                                                           |
| `publisher`        | Display name of the publisher                                                                     |
| `oa_status`        | Open access status of the article (gold, hybrid, green, bronze, diamond or closed)                |
| `field`            | Primary subject field assigned by OpenAlex                                                        |
| `domain`           | Primary subject domain assigned by OpenAlex  



