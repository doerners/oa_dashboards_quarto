---
title: 'Instructor Notes'
---

These notes are based on the first teaching of this lesson -- an alpha pilot 
with a small group, taught online via Zoom with live coding. Times in the 
episodes are the times measured in the alpha pilot.

## Workshop Timing

The lesson is designed as a half-day workshop. It has five episodes.

These are the times measured in the alpha pilot:

- Episode 1, Introduction to Quarto Dashboards: 25 minutes
- Episode 2, Building the Dashboard Skeleton: 72 minutes
- Episode 3, Starting with OA Data: 23 minutes without the challenge, about 28 minutes with it
- Episode 4, Adding OA Content: 77 minutes
- Episode 5, Rendering, Updating and Sharing: 30 minutes

Together, the episodes took 227 minutes (about 3 hours and 45 minutes) in the alpha pilot, 
without the challenge in Episode 3.

Breaks and the feedback form are not included in these times. Plan several short 
breaks and one longer break, for example before the section "A bar chart with ggplot2" in Episode 4.

## Dataset

The lesson uses two CSV files: `oa_data_ugoe.csv` (University of Göttingen) and 
`oa_data_hu.csv` (Humboldt-Universität zu Berlin). 
They are based on the Journal Checker Tool articles file from the OPENBIB data set 
(<https://doi.org/10.5281/zenodo.15308680>). 
Each row is one article published under a transformative agreement. 
Learners build the dashboard with the Göttingen data and render it again with the Humboldt data in Episode 5.

The files are pre-processed so that there are no `NA` values and each article is distinct.
The files only contain articles published under transformative agreements of the specific institution. 
They are not a complete picture of the publication output by that institution. 

You can compare the numbers on the dashboard with these expected values:
 
| | Göttingen | Humboldt |
|---|---|---|
| Articles (rows) | 3,047 | 4,125 |
| Open access articles | 2,659 | 3,594 |
| OA share | 87.3 % | 87.1 % |
| Transformative agreements (`esac_id`) | 25 | 29 |
 
The value boxes show the numbers without a thousands separator (3047). 
With the Göttingen data, 12 publishers have at least 20 articles. 
Wiley has the most articles in both data sets.


## Software and Setup
 
- Dashboards need Quarto 1.4 or newer. Ask learners to check their installation before the workshop. The [Setup page](../index.html#software-setup) describes how.
- Learners need the R packages `tidyverse` and `DT`. If `tidyverse` cannot be installed, they can install the packages that the lesson uses: `install.packages(c("readr", "dplyr", "ggplot2", "DT"))`.
- Rendering the skeleton in Episode 2 loads an image from the internet. Learners need an internet connection while rendering.
- Ask learners before the workshop to check that they are familiar with basic Markdown syntax (headings, bold text, lists and links). From Episode 2 on, Markdown headings define the pages, rows and columns of the dashboard, and Challenge 1 in Episode 2 uses bold text, lists and links. In the pilot, one participant asked how to set text in bold.


## During the session

- Use a light RStudio theme and a large font size, especially when teaching online.
- Ask the learners which font size works best for them.
- In the pilot we took a long break after episode 3, afterwards a participant suggested to have a short break earlier and a longer break later.

## If time is short
 
Leave out the following, in this order:
 
1. Episode 2: Challenge 2 (orientation experiment). The change is reverted afterwards.
2. Episode 4: Challenge 2 (publishers with at least 20 articles). You can show the solution as a demonstration.
3. Episode 4: the arguments of `datatable()`, such as `rownames = FALSE`.
4. Episode 1: shorten the motivation for dashboards and only discuss the components that are used in the lesson.
5. Episode 3: the challenge. You can show it as a demonstration.
 
Do not leave out Episode 5. Learners need the single HTML file to take something home.

## Narrative
 
### Episode 1: Introduction to Quarto Dashboards

**Main goal:** Learners know what a Quarto document and a Quarto dashboard are, and which components a dashboard has, before they write code.
 
- Explain the difference between a standard document and a dashboard in two sentences: a standard document flows from top to bottom, a dashboard is arranged as a grid of rows and columns.
- The motivation section is the place to shorten if time is short.
- Talk through the figure of the dashboard components from top to bottom. Sidebar and tabsets only need a mention, because they are not built in the lesson.
- Question that came up: can dashboard components be arranged freely? Components are arranged in rows and columns with Markdown headings. Their relative size is set with `height` and `width`. They cannot be placed freely at any position. A dashboard, however, does not need to have every component, for example it can have no sidebar.
 
### Episode 2: Building the Dashboard Skeleton

**Main goal:** Learners build the structure of the dashboard (pages, rows, columns, value boxes and cards) with placeholder content, before they work on the real content.
 
- Render often and show the output, so that learners see the effect of each line they write.
- Create the second and third value box by copying the first chunk and changing title, icon, color and value. Typing all three takes time and introduces nothing new.
- The YAML indentation can cause errors. Use the callout on indentation and point to it whenever `bad indentation` appears.
- Questions that came up:
  - Why is the first value box blue? The option `color: primary` names a color role. The theme decides what the role looks like. In the default theme, `primary` is blue.
  - Why does the URL look different after clicking a page tab? The browser adds the name of the page to the end of the address, for example `#Overview`. The address without it points to the home page, which is the same as the first tab.
  - How can the height of a fenced div be defined? The question came up when a second fenced div was added and the image in the first was not fully visible. The size of the image can be set on the image itself, for example `![](https://mirrors.creativecommons.org/presskit/icons/heart.black.png){width="30%"}`. The height of a row is set with the `height` attribute, and it only matters relative to the other rows on the page.


### Episode 3: Starting with OA Data

**Main goal:** Every learner has the data loaded as `oa_df`, shown in the Environment pane, and has looked at its columns.
 
- Learners create the folder `data` in their project. If `read_csv()` cannot find the file, the project is usually not open or the folder is in the wrong place. Check that the `data` folder is next to `oa_dashboard.qmd`.
- Run the first look at the data in the **Console**. These lines should not appear on the dashboard.
- Questions that came up:
  - Does rendering run all the code? Yes. Every time a document is rendered, Quarto runs all code chunks from top to bottom. The chunk option `include: false` only hides the output of a chunk, the code still runs.
  - What is a pipe? The pipe `|>` takes the result on its left and passes it as the first argument to the function on its right. It can be read as "and then".
- The challenge was skipped in the pilot. You can show it as a demonstration.
 
### Episode 4: Adding OA Content

**Main goal:** Learners replace the placeholder content with real content: value boxes with calculated numbers, a bar chart and a table.

- Work directly in the chunk where the code will end up. Deriving values in the Console works less well, because long lines wrap and are hard to follow on a shared screen.
- The OA share is calculated with `sum()` and `nrow()`, building on the numbers from the steps before. Participants found `mean()` of a logical column hard to follow. The `mean()` shortcut is mentioned in a callout.
- From the bar chart on, the episode is dense. Slow down, render after every layer and ask for questions after each new function. 
- Typical errors are typos or a missing closing bracket. In RStudio, place the cursor next to a bracket to see the matching one.
- Questions that came up:
  - Are 25 transformative agreements many or few for Göttingen? There is no clear answer. The agreements run over several years, and some of them have already expired, so it is also a historical count.
  - What does `A tibble: 43 × 4` mean? It describes the result: a table with 43 rows and 4 columns. A tibble is the tidyverse version of a data frame.
  - Is there a rule where the filter goes in Challenge 2? Yes, in this case after `summarise()`, because the number of articles per publisher is calculated there. A filter before the summary would remove articles instead of publishers.

 
### Episode 5: Rendering, Updating and Sharing

**Main goal:** Learners know where the rendered dashboard is saved, how to update it with the data of another institution, and how to share it as a single HTML file.
 
- Let learners locate the HTML file and the folder `oa_dashboard_files` in the **Files** pane and open the HTML file in a web browser, so that learners see what can be sent to colleagues.
- When `embed-resources: true` is added, refer to the callout on indentation in Episode 2.
- When the dashboard is rendered again with `embed-resources: true`, the folder `oa_dashboard_files` disappears from the **Files** pane. Point to this: everything is now inside the HTML file. If the folder is still shown, refresh the pane.
- To show that the single file works, you might copy the HTML file to another folder, for example the desktop, and open it there. This takes about 2 minutes and is optional.
- The challenge can be done as a discussion.
- No technical problems occurred and no questions came up in the pilot.
 
## Potential issues and solutions
 
Error messages that occurred in the first session:
 
- `bad indentation` (Episode 2): the line `dashboard:` was missing, or a line in the YAML header was indented wrongly. Compare the YAML header with the one on the lesson page and check that each level is indented by two spaces.
- Typos and a missing closing bracket (Episode 4): see the notes on Episode 4.
