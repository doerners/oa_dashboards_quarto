---
site: sandpaper::sandpaper_site
---

How open is our institution's research output? Which publishers and transformative agreements
account for most of our articles? Is our Open Access (OA) share growing? Library and scholarly
communication teams answer questions like these for diverse audiences: for management, for funders and
in negotiations with publishers. A spreadsheet or a one-off report answers them once. A
**dashboard that is generated from code** answers them every time the data is updated.

This lesson explores how to build such a dashboard for OA monitoring with
[Quarto](https://quarto.org/) and the [R programming language](https://www.r-project.org/) in
[RStudio](https://posit.co/download/rstudio-desktop/). Quarto is an open-source scientific and
technical publishing system: you write text, layout instructions and code in one plain-text
file, and Quarto turns it into a finished document.

This lesson is a domain-specific use case for people who have already taken
their first steps with R and RStudio, for example in [Library Carpentry: Introduction to R](https://librarycarpentry.github.io/lc-r/index.html),
which ends with a short Quarto episode. It also works as an add-on to
[Reproducible Publications with Quarto](https://carpentries-incubator.github.io/reproducible-publications-quarto/),
with a focus on dashboards as output. It is designed for library and information
professionals in the open access field, such as OA monitoring, scholarly
communication and publication services, who want to build a dashboard they can
update themselves.

## Learning Objectives

After completing this lesson, learners will be able to:

- Explain why and when an OA monitoring dashboard is useful, and name the building blocks of a Quarto dashboard
- Build a dashboard skeleton with pages, rows, columns and cards, using headings and fenced divs
- Load OA data in R and calculate indicators
- Create value boxes, a bar chart and a searchable table
- Style the dashboard with a theme, a logo, consistent colors and number formats
- Render a self-contained HTML file, exchange the underlying data and choose a way to share the result

:::::: prereq
Before the workshop, work through these lessons or check that you can already do what they teach:

- [Introduction to Markdown](https://carpentries-incubator.github.io/markdown-intro/)
- [Introduction to R (Library Carpentry)](https://librarycarpentry.github.io/lc-r/index.html)
- Optional, if you want more on Quarto: [Reproducible Publications with Quarto](https://carpentries-incubator.github.io/reproducible-publications-quarto/)

Not sure? Tick what you can do. If you tick fewer than six, we recommend
working through the lessons above first.

- [ ] I can open an RStudio project and create directories.
- [ ] I can install and load R packages.
- [ ] I can read a CSV file into R and look at its columns.
- [ ] I can use the pipe (`|>`) with the dplyr functions `filter()`, `select()`, `mutate()`, `group_by()` and `summarize()`.
- [ ] I can create a bar chart with ggplot2.
- [ ] I can write Markdown: headings, lists, images and links.
- [ ] I can create a Quarto document in RStudio, add an R code chunk and render it to HTML.
- [ ] I can say what the YAML block at the top of a Quarto document does.
:::::::::

