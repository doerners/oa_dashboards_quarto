---
title: "Adding OA Content"
teaching: 62
exercises: 15
---
 
:::::::::::::::::::::::::::::::::::::: questions
- How do you calculate OA indicators and show them in value boxes?
- How do you create a bar chart and add it to the dashboard?
- How do you add an interactive table?
::::::::::::::::::::::::::::::::::::::::::::::::
 
::::::::::::::::::::::::::::::::::::: objectives
- Create a column that records whether an article is open access
- Calculate summary statistics and use them in value boxes
- Create a bar chart of the OA share per publication year and add it to a card
- Summarize publications per publisher and display them as an interactive table
::::::::::::::::::::::::::::::::::::::::::::::::
 

 
## Where we are so far
 
In the skeleton episode, we built a dashboard with all its components but only
placeholder content. In the data episode, we loaded the data into `oa_df`. Now we
replace the placeholders with real content: calculated numbers in the value
boxes, a bar chart and an interactive table.
 
Make sure that the two setup chunks from the previous episode have been run, so
that `oa_df` exists in the R session.
 
## Is an article open access?
 
The column `oa_status` names the open access route of an article or says that
it is `closed`. But there is no column in our data frame that directly answers
the question: Is this article open access, yes or no? We create such a column now.
 
For this lesson, an article counts as open access if its status is anything
except `"closed"`. We record this in a new column `is_oa`. The function
`mutate()` adds a column to a data frame, and `!=` means "is not equal to", so
the new column is `TRUE` for OA articles and `FALSE` for closed ones.
 
We add the `mutate()` step to the second setup chunk at the top of our dashboard,
the one that reads the data:
 
```r
#| include: false
oa_df <- read_csv("data/oa_data_ugoe.csv") |>
  mutate(is_oa = oa_status != "closed")
```
 
Run the chunk again with the green play arrow. Then check the result in the
**Console**:
 

``` r
oa_df |>
  count(is_oa)
```

``` output
# A tibble: 2 × 2
  is_oa     n
  <lgl> <int>
1 FALSE   388
2 TRUE   2659
```
 
## Calculating values for the value boxes
 
Each value box in our skeleton ends with a placeholder. We work out the three
numbers one at a time, directly in the value box chunks. To run a line, highlight
it and press `Ctrl+Enter` / `Cmd+Enter`. RStudio runs the line and shows the
result in the **Console** and directly below the chunk. This way, we do not have to render the whole dashboard to see a result.
 
:::::::::::::::::::::::::::::::::::::: instructor
 
Work in the value box chunk, not in the Console. Render only when a value is ready.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
**Total publications:** our data frame has one row per article, so the total number of articles
is equal to the number of rows in `oa_df`. The function `nrow()` returns exactly that number.
Replace the placeholder `"1,234"` in the first value box chunk with the following line and run it:
 

``` r
nrow(oa_df)
```

``` output
[1] 3047
```
 
**Open access publications:** the values in our `is_oa` column are `TRUE` for
OA articles. R treats `TRUE` as `1` and `FALSE` as `0`, so the `sum()` function
applied to our `is_oa` column counts the number of OA articles. Replace the placeholder
`"765"` in the second value box chunk and run the line:
 

``` r
sum(oa_df$is_oa)
```

``` output
[1] 2659
```
 
**Open access share:** the share of OA publications is the number of OA publications
divided by the total number of publications. We reuse the two numbers from above and
multiply the result by 100 to get a percentage. Replace the placeholder `"62"` in
the third value box chunk and run the line:
 

``` r
sum(oa_df$is_oa) / nrow(oa_df) * 100
```

``` output
[1] 87.26616
```
 
The `round()` function rounds values to the specified number of decimal places.
Applied to our OA share value, we can control the number of decimal places to be
displayed in our value box:
 

``` r
round(sum(oa_df$is_oa) / nrow(oa_df) * 100, 1)
```

``` output
[1] 87.3
```
 
:::::::::::::::::::::::::::::::::::::: callout
 
## A shortcut: `mean()`
 
`mean(oa_df$is_oa)` returns the same proportion in one step, because the mean of a
`TRUE`/`FALSE` column is the proportion of `TRUE` values.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
The three value box chunks now look like this. Only the **last line** of each chunk
changed, the chunk options stay the same:
 
```r
#| content: valuebox
#| title: "Total Publications"
#| icon: book
#| color: primary
 
nrow(oa_df)
```
 
```r
#| content: valuebox
#| title: "Open Access Publications"
#| icon: unlock
#| color: success
 
sum(oa_df$is_oa)
```
 
```r
#| content: valuebox
#| title: "Open Access Share"
#| icon: percent
#| color: warning
 
round(sum(oa_df$is_oa) / nrow(oa_df) * 100, 1)
```
 
Click **Render**. The three boxes now show numbers calculated from our data.
 
::::::::::::::::::::::::::::::::::::: challenge
 
## Challenge 1: A fourth value box
 
The colleagues who negotiate the transformative agreements ask: *How many different transformative agreements (`esac_id`) appear in our data?* Add a
fourth value box titled "Transformative Agreements" to the first row. Set the
icon to `file-earmark-text` and the color to `info`.
 
:::::::::::::::::::::::: hint
 
## Hint
 
The `n_distinct()` function counts the distinct values of a column.
 
:::::::::::::::::::::::::::::::::
 
:::::::::::::::::::::::: solution
 
## Solution
 
```r
#| content: valuebox
#| title: "Transformative Agreements"
#| icon: file-earmark-text
#| color: info
 
n_distinct(oa_df$esac_id)
```
 
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::
 
## A bar chart with ggplot2
 
The `ggplot2` package is part of the `tidyverse`. It builds charts in layers using
the following structure:
 
```r
ggplot(data, aes(x = ..., y = ...)) +
  geom_...()
```
 
- `ggplot(data, ...)` starts the chart and says which data frame to use
- `aes()` ("aesthetic mapping") says which columns map to which parts of the
  chart, typically `x` and `y`
- `geom_...()` says what kind of chart to draw, for example `geom_col()` for
  bars or `geom_line()` for a line chart
- Layers are combined with `+`, not with the pipe `|>`
 
We use these building blocks to answer the monitoring question:
*How has the OA share changed over the publication years?*
 
We build the chart directly in the placeholder chunk in the **left column** of the second
row on the "Overview" page. Its `title` option gives the card its title. We extend the chunk
step by step and run it after each step, so that we do not have to
render the whole dashboard.
 
First, we calculate the OA share per year with `group_by()` and `summarise()`.
We use the same calculation as before, but now for each year: the number of OA articles
divided by the number of all articles. Inside `summarise()`, the function `n()`
counts the number of rows in each group, here the number of articles for each year.
Replace the placeholder text in the chunk:
 
```r
#| title: "Open Access Share by Publication Year"
 
oa_df |>
  group_by(publication_year) |>
  summarise(oa_share = sum(is_oa) / n() * 100)
```
 
Running the chunk shows the result:
 

``` output
# A tibble: 6 × 2
  publication_year oa_share
             <dbl>    <dbl>
1             2019     66.0
2             2020     91.0
3             2021     91.8
4             2022     92.3
5             2023     87.4
6             2024     84.8
```
 
Now we pass this result on to `ggplot()` with the pipe. We add a pipe
at the end of the `summarise()` line, followed by the `ggplot()` and
`geom_col()` layers:
 
```r
#| title: "Open Access Share by Publication Year"
 
oa_df |>
  group_by(publication_year) |>
  summarise(oa_share = sum(is_oa) / n() * 100) |>
  ggplot(aes(x = factor(publication_year), y = oa_share)) +
  geom_col()
```
 
<img src="fig/04-oa-content-rendered-unnamed-chunk-7-1.png" alt="Bar chart of the open access share in percent for each publication year" style="display: block; margin: auto;" />
 
The pipe feeds the summarized data into `ggplot()` as its first argument. Only
after the `ggplot()` call do we switch to `+` for adding layers. The function
`factor(publication_year)` tells R to treat each year as a category, so every
year becomes a label on the x axis.
 
Finally, we add `labs()`. It sets readable axis labels. Without it, the
axes show the column names `publication_year` and `oa_share`:
 
```r
#| title: "Open Access Share by Publication Year"
 
oa_df |>
  group_by(publication_year) |>
  summarise(oa_share = sum(is_oa) / n() * 100) |>
  ggplot(aes(x = factor(publication_year), y = oa_share)) +
  geom_col() +
  labs(x = "Publication year", y = "Open access share (%)")
```
 
<img src="fig/04-oa-content-rendered-unnamed-chunk-8-1.png" alt="Bar chart of the open access share in percent for each publication year" style="display: block; margin: auto;" />
 
Render the dashboard and check the result.
 
## An interactive table
 
A static table answers the questions we thought of in advance. An interactive
table lets users explore the data themselves. In a Quarto dashboard,
this needs no extra server, because the interactive elements can run directly in the
user's browser.
 
We fill the second page, "Publications", with such an interactive table. First, we need a
summary with one row per publisher: the number of publications, the number of
OA publications and the OA share.
 
We build the table directly in the placeholder chunk on the "Publications" page.
We use the functions `group_by()`, `summarise()` and `arrange()` to create the summary.
The function `summarise()` can calculate several values at once. We separate each
calculation with commas. The function `n()` counts the rows in each group, and `desc()`
inside `arrange()` puts the largest number of publications first:
 
```r
#| title: "Publications by Publisher"
 
oa_by_publisher <- oa_df |>
  group_by(publisher) |>
  summarise(
    publications = n(),
    oa_publications = sum(is_oa),
    oa_share = round(sum(is_oa) / n() * 100, 1)
  ) |>
  arrange(desc(publications))
 
oa_by_publisher
```
 

``` output
# A tibble: 43 × 4
   publisher                       publications oa_publications oa_share
   <chr>                                  <int>           <int>    <dbl>
 1 Wiley                                   1282            1098     85.6
 2 Springer Science+Business Media          643             579     90  
 3 Elsevier BV                              235             177     75.3
 4 Nature Portfolio                         215             199     92.6
 5 BioMed Central                           128             128    100  
 6 Springer Nature                           93              88     94.6
 7 Royal Society of Chemistry                67              66     98.5
 8 American Chemical Society                 62              54     87.1
 9 Cambridge University Press                48              39     81.2
10 SAGE Publishing                           44              33     75  
# ℹ 33 more rows
```
 
If you run the chunk, R prints the table and displays `A tibble: 43 × 4` at the top.
This means that the result is a tibble that has 43 rows and 4 columns.
A tibble is the tidyverse version of a data frame.
 
The `DT` package provides the `datatable()` function that turns a data frame
into an interactive table with sorting, searching and paging. We already loaded the
package with `library(DT)` in the first setup chunk. To display the summary as an
interactive table, we replace the last line of the chunk, `oa_by_publisher`, with
`datatable(oa_by_publisher)`:
 
```r
#| title: "Publications by Publisher"
 
oa_by_publisher <- oa_df |>
  group_by(publisher) |>
  summarise(
    publications = n(),
    oa_publications = sum(is_oa),
    oa_share = round(sum(is_oa) / n() * 100, 1)
  ) |>
  arrange(desc(publications))
 
datatable(oa_by_publisher)
```
 
Render the dashboard and switch to the "Publications" page. Click a column
header to sort, or type into the search box to try out the table.
 
The default table already allows sorting and searching, but `datatable()` has
arguments to further adapt its display:
 
```r
datatable(
  oa_by_publisher,
  rownames = FALSE,
  colnames = c("Publisher", "Publications", "OA publications", "OA share (%)"),
  filter = "top"
)
```
 
- `rownames = FALSE` removes the row numbers
- `colnames` sets readable column headers, in the same order as the columns
- `filter = "top"` adds a filter field above each column
 
:::::::::::::::::::::::::::::::::::::: instructor
 
Depending on the learners' experience with R you might explain `c()` (again): it combines several values into one vector.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
The arguments inside `datatable()` are separated by commas. Replace the
`datatable(oa_by_publisher)` line in the chunk with this version and render
again.
 
:::::::::::::::::::::::::::::::::::::: instructor
 
Challenge 2 can be shown as a demonstration if time is short.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
::::::::::::::::::::::::::::::::::::: challenge
 
## Challenge 2: Only larger publishers
 
The budget office wants the table for the annual OA report, but publishers with
only a few articles make it long. Change the code of the table so that it only
shows publishers with at least 20 publications.
 
:::::::::::::::::::::::: hint
 
Add a `filter()` step. It goes after `summarise()`, because the number of
publications only exists after the summary. Use `>=` for "greater than or
equal to".
 
:::::::::::::::::::::::::::::
 
:::::::::::::::::::::::: solution
 
## Solution
 
```r
#| title: "Publications by Publisher"
 
oa_by_publisher <- oa_df |>
  group_by(publisher) |>
  summarise(
    publications = n(),
    oa_publications = sum(is_oa),
    oa_share = round(sum(is_oa) / n() * 100, 1)
  ) |>
  filter(publications >= 20) |>
  arrange(desc(publications))
 
datatable(
  oa_by_publisher,
  rownames = FALSE,
  colnames = c("Publisher", "Publications", "OA publications", "OA share (%)"),
  filter = "top"
)
```
 
With the Göttingen data, 12 publishers should remain in the table.
 
:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::
 
::::::::::::::::::::::::::::::::::::: keypoints
 
- `mutate()` adds a column, for example `is_oa`
- `sum()` of a `TRUE`/`FALSE` column counts the `TRUE` values; dividing by `nrow()` or `n()` gives their share
- A `ggplot2` chart starts with `ggplot(data, aes(x, y))`, followed by a `geom_...()` layer, joined with `+`
- `datatable()` from the DT package turns a data frame into a sortable, searchable table
 
::::::::::::::::::::::::::::::::::::::::::::::::
