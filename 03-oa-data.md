---
title: "Starting with OA Data"
teaching: 23
exercises: 5
---

:::::::::::::::::::::::::::::::::::::: questions
- How do you organize data files within a project?
- How do you load packages and data in a dashboard document?
- How do you get a first overview of a dataset?
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives
- Organize data files within a project folder
- Load packages and data in setup chunks that do not appear on the dashboard
- Get a first overview of a dataset's size, columns and values
::::::::::::::::::::::::::::::::::::::::::::::::

## The dataset

In this episode we load the data for our dashboard. We start with
`oa_data_ugoe.csv`, the data for the University of Göttingen. Each row is one
article that was published under a transformative agreement, and the file has
ten columns. They are described on the Setup page. At the end of the lesson, we
use the second file, `oa_data_hu.csv`, to render the same dashboard with data from another
institution.

## Organizing the data

Before we can load the data into our dashboard, it needs a place in our
project. Both CSV files go into a folder called `data`.

1. In the **Files** pane (bottom right in RStudio), click **New Folder** and
   name the folder `data`.
2. Move `oa_data_ugoe.csv` and `oa_data_hu.csv` from the folder you downloaded
   into the new `data` folder, for example by dragging them with your file
   manager.
3. Open the `data` folder in the **Files** pane and check that both files are
   there.

Instead of clicking, you can also create the folder by running this line once
in the **Console**:

```r
dir.create("data")
```

## Loading packages and data

Now we go back to our dashboard document `oa_dashboard.qmd`. We add two setup
chunks at the very top, **above the first heading** but below the YAML header.
In a dashboard, the output of a code chunk becomes a card. Chunks that produce
no output do not become cards, but our setup chunks print messages when
packages and data are loaded. The chunk option `#| include: false` keeps all of
this off the dashboard. The code in the chunks still runs: every time we render
the dashboard, Quarto runs all chunks from top to bottom, including the setup
chunks.

Insert a new chunk (`Ctrl+Alt+I` / `Cmd+Option+I`). The first chunk loads
the packages:

````markdown
```r
#| include: false
library(tidyverse)
library(DT)
```
````



`tidyverse` gives us `read_csv()` to read CSV files and the dplyr functions
that we use to summarize the data. `DT` is needed later for an interactive
table. Run the chunk with the green play arrow.

Insert a second chunk below it that reads the data:

`````markdown
```r
#| include: false
oa_df <- read_csv("data/oa_data_ugoe.csv")
```
`````



The function `read_csv()` reads the file into a data frame, which we store in
the object `oa_df`. The path `"data/oa_data_ugoe.csv"` is *relative*: R looks
for the `data` folder next to our `.qmd` file. Run this chunk with the green
play arrow as well. The object `oa_df` should now appear in the **Environment**
pane.

Keeping packages and data in separate chunks keeps the document organized.
It also means that to build the dashboard for another institution, we only
have to change the file name in this one line.

The top of our document now looks like this:

````markdown
---
title: "Open Access Monitoring Dashboard"
format: dashboard
---

```r
#| include: false
library(tidyverse)
library(DT)
```

```r
#| include: false
oa_df <- read_csv("data/oa_data_ugoe.csv")
```

# Overview
````

## A first look at the data

Now we take a first look at the data. The objects from our setup chunks exist
in the R session, so we can use them in the **Console**. We run the following
lines in the Console and not in a chunk of our dashboard, because we do not
want their output to appear there.

The function `dim()` tells us the dimensions of the data frame: the first
number is the number of rows (articles), the second the number of columns.


``` r
dim(oa_df)
```

``` output
[1] 3047   10
```

The function `glimpse()` shows every column name, the data type of each column
and a preview of its first values in one compact view. 


``` r
glimpse(oa_df)
```

``` output
Rows: 3,047
Columns: 10
$ doi              <chr> "10.3758/s13428-024-02539-5", "10.3758/s13428-024-025…
$ issn_l           <chr> "1554-351X", "1554-351X", "0022-0388", "0261-4189", "…
$ ror              <chr> "https://ror.org/01y9bpm73", "https://ror.org/01y9bpm…
$ institution      <chr> "University of Göttingen", "University of Göttingen",…
$ esac_id          <chr> "sn2024deal", "sn2024deal", "tf2024zbw", "wiley2019de…
$ publication_year <dbl> 2024, 2024, 2024, 2019, 2019, 2020, 2024, 2022, 2023,…
$ publisher        <chr> "Springer Science+Business Media", "Springer Science+…
$ oa_status        <chr> "closed", "hybrid", "green", "hybrid", "closed", "hyb…
$ field            <chr> "Psychology", "Physics and Astronomy", "Nursing", "Bi…
$ domain           <chr> "Social Sciences", "Physical Sciences", "Health Scien…
```

The function `count()` counts how often each value appears in a column. With
`sort = TRUE`, the most common values come first. We use it to see how the
articles are distributed over the open access statuses. The symbol `|>` is called
the *pipe*. It takes the result on its left, here `oa_df`, and passes it to the
function on its right. We can read it as "and then": take `oa_df`, and then count
the values of `oa_status`:


``` r
oa_df |>
  count(oa_status, sort = TRUE)
```

``` output
# A tibble: 6 × 2
  oa_status     n
  <chr>     <int>
1 hybrid     1777
2 gold        557
3 closed      388
4 green       199
5 bronze      107
6 diamond      19
```

The column `oa_status` names the open access route (for example gold, hybrid or
green) or says that an article is `closed`. In the next episodes we use it to
calculate numbers for our dashboard.

:::::::::::::::::::::::::::::::::::::: instructor
 
The challenge can be shown as a demonstration if time is short.
 
::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: Explore two more columns

Use `count()` in the Console to find out

1. how many articles were published in each year, and
2. which `domain` has the most articles.

:::::::::::::::::::::::: hint

Pass the column name to `count()`. For the second question, add `sort = TRUE`.

:::::::::::::::::::::::::::::

:::::::::::::::::::::::: solution

## Solution


``` r
oa_df |>
  count(publication_year)
```

``` output
# A tibble: 6 × 2
  publication_year     n
             <dbl> <int>
1             2019   241
2             2020   487
3             2021   536
4             2022   517
5             2023   555
6             2024   711
```

``` r
oa_df |>
  count(domain, sort = TRUE)
```

``` output
# A tibble: 4 × 2
  domain                n
  <chr>             <int>
1 Physical Sciences  1321
2 Life Sciences       808
3 Health Sciences     474
4 Social Sciences     444
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Setup chunks with `#| include: false` load packages and data without showing anything on the dashboard
- `read_csv()` reads a CSV file into a data frame
- `dim()`, `glimpse()` and `count()` give a first overview of a dataset

::::::::::::::::::::::::::::::::::::::::::::::::
