# Open Access Monitoring Dashboards with Quarto

This lesson is in the alpha phase, which means that it has been taught by its authors.
 
## Lesson Description
 
This lesson shows how to build a dashboard for open access (OA) monitoring with Quarto and the R programming language in RStudio. Learners build a two-page dashboard step by step, from an empty document to a single HTML file that they can share and update with new data.
 
The lesson takes about four hours.
 
## Target Audience
 
- Library and information professionals in the open access field, such as OA monitoring, scholarly communication and publication services.
- Learners who want to build an OA dashboard that they can update themselves.
- First experience with R and RStudio is expected. No prior knowledge of Quarto is needed.
 
## Prerequisites
 
- Basic use of R and RStudio, for example from the Library Carpentry lesson [Introduction to R](https://librarycarpentry.github.io/lc-r/)
- Working with files and folders on a computer
- Installing the software described on the [Setup page](https://doerners.github.io/oa_dashboards_quarto/#software-setup): R, RStudio, Quarto 1.4 or newer, and the R packages `tidyverse` and `DT`
- Familiarity with basic Markdown syntax (headings, bold text, lists and links), for example from Episodes 3 to 5 of the Carpentries Incubator lesson [Introduction to Markdown](https://carpentries-incubator.github.io/markdown-intro/) or from the Quarto page [Markdown Basics](https://quarto.org/docs/authoring/markdown-basics.html)
 
## Learning Objectives
 
After completing this lesson, learners should be able to:
 
- Explain how dashboards can be used for OA monitoring and name the main components of a Quarto dashboard
- Create a Quarto dashboard layout with pages, rows, columns, cards and value boxes
- Load OA data into R and get a first overview of the dataset size, columns and values
- Calculate OA indicators and show them in value boxes, a bar chart and an interactive table
- Render the dashboard to a single HTML file and update it with new data
 
## Maintainer(s)
 
Current maintainer of this lesson is:
 
- Sophia Dörner ([@doerners](https://github.com/doerners))

## Contributors
 
Thank you to everyone who has contributed to this lesson, especially:
 
- Barbara Löhde
- Dorothea Strecker
- Catharina Ochsner
 
Contributions of any kind are welcome, including feedback, bug reports and new ideas. See [Contributing](#contributing) for how to get involved.

 
## Dataset
 
The lesson uses two CSV files, one for the University of Göttingen (`oa_data_ugoe.csv`) and one for Humboldt-Universität zu Berlin (`oa_data_hu.csv`). They are based on a subset of the Journal Checker Tool articles file from the *OPENBIB: Selected curated open metadata based on OpenAlex* data set: <https://doi.org/10.5281/zenodo.15308680>.
 
- **Size:** one row per article, 3,047 rows for Göttingen and 4,125 rows for Humboldt-Universität zu Berlin
- **Columns:** `doi`, `issn_l`, `ror`, `institution`, `esac_id`, `publication_year`, `publisher`, `oa_status`, `field`, `domain`
- **Content:** articles published under transformative agreements, with their open access status
- **Location in this repository:** `episodes/data/`
 
The learners first build the dashboard with the Göttingen data and then render it again with the Humboldt data.
 
## Episodes
 
1. **Introduction to Quarto Dashboards**
    - Explain how dashboards can be used for OA monitoring
    - Describe what Quarto is and name the main components of a Quarto document
    - Describe what a Quarto dashboard is and how it relates to other Quarto output formats
    - Describe the main building blocks of a Quarto dashboard
2. **Building the Dashboard Skeleton**
    - Create a Quarto document and turn it into a dashboard
    - Use Markdown headings to define pages, rows and columns
    - Create value boxes with placeholder values
    - Distinguish code chunks from fenced divs
    - Add a card with an image and text using Markdown
    - Render the dashboard and confirm its structure before adding actual content
3. **Starting with OA Data**
    - Organize data files within a project folder
    - Load packages and data in setup chunks that do not appear on the dashboard
    - Get a first overview of a dataset's size, columns and values
4. **Adding OA Content**
    - Create a column that records whether an article is open access
    - Calculate summary statistics and use them in value boxes
    - Create a bar chart of the OA share per publication year and add it to a card
    - Summarize publications per publisher and display them as an interactive table
5. **Rendering, Updating and Sharing**
    - Render the dashboard to a single, shareable HTML file
    - Update the dashboard with new data
    - Name next steps for extending the OA dashboard
 
## Contributing
 
Please see [CONTRIBUTING.md](CONTRIBUTING.md) for contributing guidelines and details on how to get involved with this project. If you find an error or have an idea, open an issue in this repository.
 
To learn more about how this lesson site is built and how you can edit the pages, see the [Introduction to The Carpentries Workbench](https://carpentries.github.io/sandpaper-docs/). To preview the lesson on your computer, install the Workbench packages and run `sandpaper::serve()` in R.
 
Episodes 1, 3 and 4 are R Markdown files (`.Rmd`) that run their code when the site is built. The other episodes are plain Markdown files (`.md`).
 
## Citation
 
See [CITATION.cff](CITATION.cff) for citation information, including a list of authors.
 
## License
 
Lesson content is published under a [CC-BY 4.0](LICENSE.md) license.
 
## Contact
 
Please get in touch with the maintainer(s) above with any questions about this lesson.
 
This repository was generated from [carpentries/workbench-template-rmd](https://github.com/carpentries/workbench-template-rmd).
