---
title: "Introduction to Quarto Dashboards"
teaching: 20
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

[Quarto](https://quarto.org/) is an open-source publishing system. A Quarto document is a plain-text file with the extension `.qmd`. We can write text and code together in one Quarto document. When we turn the source file into the output document (rendering the file), Quarto runs the code and combines its results with the text into a finished document. Which kind of document we get depends on the output format we choose in the file, for example an HTML page, a PDF or a Word document. In this lesson we use Quarto with R in RStudio, but Quarto also works with other languages such as Python or Julia and with other editors such as [JupyterLab](https://jupyter.org/#jupyterlab-a-next-generation-notebook-interface) or [Visual Studio Code](https://code.visualstudio.com/).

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

When the file is rendered, the `format` setting in the YAML header decides which output file we get: `format: html` gives an HTML page, and by changing this one setting the same source can be rendered into a PDF, a Word document, a presentation or a dashboard. If the data or the code changes, rendering again produces an updated document.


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

In a standard Quarto document, for example with `format: html`, the content flows from top to bottom and we scroll to read it. The predefined dashboard layout replaces this with a grid of rows and columns that we fill with components. Several elements are visible on the screen at once.

## Components of a Quarto dashboard

<div class="figure" style="text-align: center">
<img src="fig/quarto_dashboard_components.svg" alt="Schematic of a dashboard. A navigation bar with a title and two page tabs is on top. A sidebar is on the left. The main area has three rows: a row of three value boxes, a row with two cards side by side in two columns, and a row with one card that has two tabs."  />
<p class="caption">The main components of a Quarto dashboard: <br/> navigation bar, pages, sidebar, rows, columns, cards, value boxes and tabsets</p>
</div>

A Quarto dashboard is built from these components:

**Navigation bar**: the bar at the top of every dashboard. It shows the title
(and, optionally, a logo) and a tab for each page.

**Pages**: each page is shown as its own tab in the navigation bar.

**Rows and columns**: the content of a page is arranged in rows (the default). 
Rows can be split further into columns, and columns into rows.

**Cards**: the bordered panels that hold the content. The output of every code
chunk becomes a card automatically. Text and images can be put into cards too.

**Value boxes**: a special kind of card that prominently displays a single
number.

**Sidebars**: a panel at the side, often used for input controls like
dropdown menus or sliders.

**Tabsets**: tabs that stack two or more cards together.

When rendered, a dashboard becomes a static HTML page. Think of it as a snapshot 
created at the moment of rendering, not a live view of a database.
 
In this lesson we focus on creating a navigation bar, pages, rows, columns, cards and value boxes.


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
