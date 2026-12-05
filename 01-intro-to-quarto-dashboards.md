---
title: "Introduction to Quarto Dashboards"
teaching: 10
exercises: 5
---

:::::::::::::::::::::::::::::::::::::: questions
- Why are dashboards a useful way to present OA monitoring data?
- What is Quarto, and how is a Quarto document structured?
- What are the main components of a Quarto dashboard?
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives
- Explain why dashboards are useful for OA monitoring
- Describe what Quarto is and name the main components of a Quarto document
- Describe what a Quarto dashboard is and how it relates to other Quarto output formats
- Describe the main building blocks of a Quarto dashboard
::::::::::::::::::::::::::::::::::::::::::::::::

## Why dashboards for OA monitoring?

A dashboard presents key information about a topic on a single screen. You can
read it at a glance instead of working through a long report. For open access
(OA) this is useful for:

- **Monitoring**: keeping an eye on numbers that change over time. How many of
  an institution's articles are open access this year, compared to last year?
  How does the money spent on article processing charges (APCs) develop across
  publishers?
- **Communicating with non-technical audiences**: a library director,
  university management or a funder might want the headline numbers or one clear chart, 
  not the code or a long statistical report.
- **Supporting negotiations and decisions**: for a transformative agreement, a
  dashboard can show how much is paid and how many articles are published open
  access under it. That can help to decide whether to renew it.
- **Staying up to date automatically**: a Quarto dashboard is generated from
  code. When new data arrives, for example a fresh export from a repository,
  the code is run again and the dashboard is updated. Nothing has to be
  rebuilt by hand.
- **Adapting to local needs**: publishers offer dashboards too, but
  each one only shows that publisher's articles. A dashboard built from local 
  data shows all publishers and agreements in one place. Local needs can decide 
  which numbers it shows and what it looks like.


## What is Quarto?

[Quarto](https://quarto.org/) is an open-source publishing system. Text and
code are written in one plain-text file with the extension `.qmd`. When the
file is rendered, Quarto runs the code and combines its results with the text
into a finished document. Quarto is not tied to R or RStudio: it also works
with other languages such as Python and Julia, and with other editors such as
[JupyterLab](https://jupyter.org/#jupyterlab-a-next-generation-notebook-interface)
or [Visual Studio Code](https://code.visualstudio.com/).

The same Quarto source document can be rendered into many output formats: HTML pages, PDFs,
Word documents, presentations, websites, books or dashboards. Which one is
produced depends on the `format` chosen. Much of how the source document is written stays the same.

## Components of a Quarto document

A Quarto document has three main components:

````markdown
---
title: "My first document"
format: html
---

## A heading

Some text with **bold** words.

``` r
1 + 1
```
````

1. **A YAML header** at the very top, between two lines of three dashes
   (`---`). It holds settings for the whole document, such as the title and
   the output format. Settings in the YAML header are written as `key: value` pairs.
2. **Markdown text**, which gives the document its structure (headings,
   lists, links, images).
3. **Code chunks**, which run code and put the result (a number, a table, a
   chart) into the document.

When the file is *rendered*, Quarto runs the code, combines the results with
the text and writes the output file, for example an `.html` file. If the data
or the code changes, rendering again produces an updated document.


## What is a Quarto dashboard?

A Quarto **dashboard** is a Quarto document with a predefined layout. 
Setting the `format` option in the YAML header to `dashboard` applies this 
layout to the Quarto document:

````yaml
---
title: "Open Access Monitoring Dashboard"
format: dashboard
---
````

## Components of a Quarto dashboard

<div class="figure" style="text-align: center">
<img src="fig/quarto_dashboard_components.png" alt="The main components of a Quarto dashboard: navigation bar, sidebar, rows, columns, cards, pages and tabsets"  />
<p class="caption">The main components of a Quarto dashboard: <br/> navigation bar, sidebar, rows, columns, cards, pages and tabsets</p>
</div>

Instead of flowing from top to bottom like a report, the content of a
dashboard is arranged in a grid of rows, columns and cards. When rendered, the
dashboard becomes a static HTML page: a snapshot created at the moment of
rendering, not a live view of a database.

A Quarto dashboard is built from these components:

**Navigation bar**: the bar at the top of every dashboard. It shows the title
(and, optionally, a logo) and, if there is more than one page, a tab for each page.

**Pages**: each page is shown as its own tab in the navigation bar. A
single-page dashboard shows no page tabs.

**Rows and columns**: a page is divided into rows (the default) or columns.
Rows can be split further into columns, and columns into rows. In the figure,
the two teal cards sit side by side as *columns* within one *row*, and the grey
card below forms a second row on its own. The default can be switched with the
`orientation` setting in the YAML header:

````yaml
format:
  dashboard:
    orientation: columns
````

**Cards**: the bordered panels that hold the content. The output of every code
chunk becomes a card automatically. Text and images can be put into cards too.

**Value boxes**: a special kind of card that prominently displays a single
number.

**Sidebars**: a panel at the side, often used for input controls like
dropdown menus or sliders.

**Tabsets**: tabs that stack two or more cards together.

In this lesson we focus on creating a navigation bar, pages, rows, columns, cards and
value boxes.

:::::::::::::::::::::::::::::::::::::: challenge

## Which questions would you answer with a dashboard?

Think of the last OA report you read or wrote. Name one question it answered.
Would the answer be a single number, a trend or a list? Which dashboard
component would show it?

::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Dashboards present key information at a glance, which is useful for
  monitoring, communicating with non-technical audiences, supporting
  negotiations and staying up to date automatically
- A Quarto document has three main components: a YAML header, Markdown text
  and code chunks
- Setting `format: dashboard` in the YAML header renders the document as a
  dashboard
- A dashboard consists of a navigation bar, pages, rows, columns and cards;
  value boxes are special cards for a single number
- A dashboard built from local data can be adapted to local needs
::::::::::::::::::::::::::::::::::::::::::::::::
