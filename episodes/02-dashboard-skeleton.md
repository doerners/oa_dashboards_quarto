---
title: "Building the Dashboard Skeleton"
teaching: 55
exercises: 17
---

:::::::::::::::::::::::::::::::::::::: questions
- How do you turn a Quarto document into a dashboard?
- How do you combine pages, rows and columns to lay out a dashboard?
- How do you create value boxes and a card with an image?
- How do you check that the structure works before adding content?
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives
- Create a Quarto document and turn it into a dashboard
- Use Markdown headings to define pages, rows and columns
- Create value boxes with placeholder values
- Distinguish code chunks from fenced divs
- Add a card with an image and text using Markdown
- Render the dashboard and confirm its structure before adding actual content
::::::::::::::::::::::::::::::::::::::::::::::::

## Why build a skeleton first?

Before we add real data, we build a dashboard **skeleton**: a dashboard that
already has its complete structure (two pages, rows, columns, value boxes and
cards) but only placeholder content. This lets us focus on getting the *layout*
right, without debugging data or code at the same time. Once the skeleton
renders correctly, later episodes can focus on creating the content.

The finished skeleton will have the following elements:

| Page         | Row   | Content                                                                            |
| ------------ | ----- | ---------------------------------------------------------------------------------- |
| Overview     | Row 1 | three value boxes: Total Publications, Open Access Publications, Open Access Share |
| Overview     | Row 2 | left column: a chart card; right column: a card with an image                      |
| Publications | Row 1 | a card for a table                                                                 |

## Creating the dashboard document

We start by creating an RStudio project. Inside it, we create a Quarto document
and turn it into a dashboard.
 
1. Click **File** > **New Project...** > **New Directory** > **New Project**.
2. Enter `oa-dashboard` as the directory name, choose a location you can find
   again (for example the Documents folder) and click **Create Project**.
   RStudio now shows the project name in the top right corner.
3. Click **File** > **New File** > **Quarto Document...**
4. Enter the title "Open Access Monitoring Dashboard". Make sure that **Use visual markdown editor** is not checked, leave the other fields as they are
   and click **Create**.
5. Save the file with **File** > **Save** as `oa_dashboard.qmd`. It now appears
   in the **Files** pane, in the project folder.
6. Click the **Render** button in the toolbar above the editor. Quarto now turns the `.qmd` file into an HTML file and shows the result. This is an ordinary HTML
   document.
7. In the YAML header, change `format: html` to `format: dashboard` and click
   **Render** again.

   
The rendered result opens in the **Viewer** pane or in a separate window (in the browser), depending on
the settings. We use a separate window, because the
dashboard has more space in a browser window than in the Viewer pane.
Click the small gear icon next to the **Render** button and choose **Preview in Window**.

The example text and the output of the code chunks now appear as cards in a
dashboard layout. A dashboard is built from **cards**, and each piece of content
ends up in one of them.

To build our OA monitoring dashboard, we start with an empty document. Delete
all content below the YAML header. The file should now look like this:

```yaml
---
title: "Open Access Monitoring Dashboard"
format: dashboard
---
```

:::::::::::::::::::::::::::::::::::::: callout
 
## Indentation in the YAML header

Most settings in the YAML header fit on one line: a key, a colon and a value, for
example `title: "..."` or `format: dashboard`.

Some settings are nested relative to other settings, like a folder inside another folder.
The `embed-resources` setting is a "sub-setting" of `dashboard`, like a folder inside 
the `dashboard` folder, which in turn is inside the `format` folder. 
In the YAML header, we write each "sub-setting" on a new line and indented 
by two spaces to the right:

```yaml
format:
  dashboard:
    embed-resources: true
```

If the indentation is wrong, rendering stops with an error message like `bad indentation`.
In this case, check that each level is exactly two spaces further to the right than the
line above it, and that no line is missing, for example the `dashboard:` line.

::::::::::::::::::::::::::::::::::::::::::::::


## Pages

A level 1 Markdown heading creates a page, shown as a tab in the navigation bar. We
create our first page, called "Overview", below the YAML header:

````markdown
# Overview
````

## Rows

Within a page, level 2 Markdown headings create rows. Add one, and control how much vertical space it
takes with the `height` attribute in curly brackets:

```markdown
# Overview

## Row {height="20%"}
```

The word "Row" is a label for humans reading the source; Quarto does not print it. What
creates a row is the heading *level* (`##`) together with the dashboard's orientation. 
By default, level 2 headings create rows. You could write `## Anything` and get the 
same result, but writing "Row" or "Column" shows people who read the file what the heading is for. 

The `height` attribute only matters relative to the *other* rows on the same
page, so it shows its effect once we add a second row.

:::::::::::::::::::::::::::::::::::::: callout

## An empty row shows nothing

A row without content is not displayed. Click **Render** to try it: you will
not see any change yet. Rows only appear once something is inside them.

::::::::::::::::::::::::::::::::::::::::::::::


## Value boxes

We want to fill our first row with three value boxes. A value box is a special
card that displays a single number. In a Quarto dashboard, it is created by a
code chunk (insert one with `Ctrl+Alt+I` / `Cmd+Option+I`) with the chunk 
option `#| content: valuebox`. Chunk options are special comment lines starting
with `#|` at the very top of a chunk. Each sets one `key: value` pair.

For our value boxes we use these chunk options:
 
- `content: valuebox` turns the output of the chunk into a value box
- `title` sets the title of the box
- `icon` sets the icon of the box
- `color` sets the background color of the box

We start with one value box below the row heading:

````markdown
# Overview

## Row {height="20%"}

```{r}
#| content: valuebox
#| title: "Total Publications"
#| icon: book
#| color: primary

"1,234"
```
````

The last line of the chunk is the value that the box displays. 
For now, this is a placeholder text in quotation marks; 
in a later episode we replace it with a calculated value.

Click **Render**. You should see one value box on the "Overview" page.

Now we add the other two value boxes below:

````markdown
```{r}
#| content: valuebox
#| title: "Open Access Publications"
#| icon: unlock
#| color: success

"765"
```

```{r}
#| content: valuebox
#| title: "Open Access Share"
#| icon: percent
#| color: warning

"62"
```
````

Render again. You should see three value boxes next to each other.

:::::::::::::::::::::::::::::::::::::: callout

## Icons and colors

The `icon` option accepts any name from the
[Bootstrap Icons](https://icons.getbootstrap.com/) library. Browse it, find an
icon that fits and use its name, for example `icon: unlock`. The `color`
option accepts a set of color names such as `primary`, `success`, `warning` or `info`.
Each name stands for a color role. The theme decides what the role looks like: in
the default theme, `primary` is blue and `success` is green. For all value box options, see
[Dashboard Data Display](https://quarto.org/docs/dashboards/data-display.html#value-boxes)
in the Quarto documentation.

::::::::::::::::::::::::::::::::::::::::::::::

## Columns and cards

A level 3 Markdown heading (`###`) nested below a level 2 heading splits that
row into **columns**. We add a second row with two columns. The row takes the
remaining 80% of the vertical space. Like `height` for rows, the `width`
attribute controls how much horizontal space a column takes, relative to the
other columns in the same row. The left column takes 65% of the width and gets a
placeholder for our chart. Remember: the output of every code chunk becomes its
own card, and the chunk option `title` gives the card a title:

````markdown
## Row {height="80%"}

### Column {width="65%"}

```{r}
#| title: "Open Access Share by Publication Year"

"The chart will go here."
```
````

Click **Render**. You should see a wide card with the placeholder text below the
value boxes.

## Fenced divs for text and images

So far, every card in our dashboard came from a code chunk. But some content
does not need to be produced by code, such as explanatory text, images or links.
We write that content in Markdown and wrap it in a so-called **fenced div**.

A fenced div is a region of content wrapped by lines of **at least three
colons**. After the opening colons, we can attach a class or other attributes in
curly brackets. The div ends with another line of at least three colons.

In a Quarto dashboard, the class `.card` turns the wrapped content into a card,
and the attribute `title` gives it a title.

We add a fenced div to the right column, which takes the remaining 35% of the
width. Inside the div we add an image with the Markdown syntax
`![alt text](address)`. The alt text describes the image for people who cannot
see it, and the address can be a web address:

````markdown
### Column {width="35%"}

::: {.card title="Creative Commons Logo"}

![Creative Commons heart logo](https://mirrors.creativecommons.org/presskit/icons/heart.black.png)

:::
````

Render again. The page now has two rows, and the second row has two columns side
by side. The image is loaded from the web, so the computer needs to have an internet 
connection while rendering.

## A second page

Now we add our second page, "Publications", with one placeholder card for the
table we build later:

````markdown
# Publications

```{r}
#| title: "Publications by Publisher"

"The table will go here."
```
````

After rendering, check that the navigation bar shows two page tabs, "Overview"
and "Publications". The skeleton now contains every component we want in our
dashboard.

:::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1: A text card about OA routes

Add a card below the image card in the right column of the Overview page. It has:

- the title "OA publishing routes"
- a list of three routes, each with its name in **bold**:
  - Gold: published open access in an OA journal
  - Green: a copy is deposited in a repository
  - Hybrid: open access article in a subscription journal
- a link to the [Directory of Open Access Journals](https://doaj.org) with a
  short sentence such as "Find open access journals and articles"

Render the dashboard and check that all three elements appear.

::::::::::::::: hint

A text card is a fenced div with the class `.card`. The title is set in curly
braces: `::: {.card title="..."}`. Inside the card, write plain Markdown text. A list
needs an empty line before it and a space after each `-`.

:::::::::::::::::::::::::

::::::::::::::: solution

## Solution

````markdown
::: {.card title="OA publishing routes"}

- **Gold**: published open access in an OA journal
- **Green**: a copy is deposited in a repository
- **Hybrid**: open access article in a subscription journal

Find open access journals and articles in the [Directory of Open Access Journals](https://doaj.org)

:::
````

:::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2: Orientation experiment

The university manager would prefer the layout rotated: the three OA indicators stacked in
a column on the left. Without touching any headings, change the YAML header so
that level 2 headings create **columns** instead of rows. Render and describe
what changed. Then change it back.

::::::::::::::: hint

The `orientation` setting in the YAML header controls whether level 2 headings create rows
or columns. Its default value is `rows`. `orientation` is a "sub-setting" of `dashboard`. 
To use it, `format: dashboard` becomes `format:` on its own line, with `dashboard:` indented below
it. The `orientation` setting is indented one level further below `dashboard:`.

:::::::::::::::::::::::::

::::::::::::::: solution

## Solution

````yaml
---
title: "Open Access Monitoring Dashboard"
format:
  dashboard:
    orientation: columns
---
````

Level 2 headings now create columns instead of rows, and the `height`
attribute of the "rows" no longer makes sense. You would need to change it to `width`. 
Level 3 headings inside a column now create rows. Revert the change to continue with
the lesson.

:::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- A Quarto document becomes a dashboard when `format: dashboard` is set in the YAML header
- `#` creates a page, `##` a row, `###` a column; `height` and `width` set their relative size
- Value boxes are code chunks with `#| content: valuebox`
- The output of every code chunk becomes a card
- Markdown text and images go into fenced divs with the class `.card`

::::::::::::::::::::::::::::::::::::::::::::::::
