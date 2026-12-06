---
title: "Styling the Dashboard"
teaching: 25
exercises: 8
---

:::::::::::::::::::::::::::::::::::::: questions

- How do you set the overall look of a dashboard with a built-in theme and add a logo?
- How do you choose value box colors that match the theme?
- How do you style charts and format numbers consistently?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Set the overall look of a dashboard with a built-in theme and add a logo in the YAML header
- Choose value box colors that match the chosen theme
- Apply a `ggplot2` theme and custom OA colors to charts
- Format large numbers consistently with `format()`

::::::::::::::::::::::::::::::::::::::::::::::::

## Time to make it look good

In the skeleton episode, we left styling for later. Now is the time.
We change the look of the whole dashboard with a few lines in the YAML header,
and then style the charts and numbers.

## Choosing a theme and adding a logo

Quarto dashboards come with built-in themes based on a project called
Bootswatch. Each one changes fonts, colors and spacing across the whole
dashboard with a single YAML setting. A logo is shown next to the title in the
navigation bar. Both are settings of the dashboard format, so they go *inside*
`dashboard:`, indented one level further, just like `orientation` in the
skeleton episode:

```yaml
---
title: "Open Access Monitoring Dashboard"
format:
  dashboard:
    theme: morph
    logo: https://raw.githubusercontent.com/LibraryCarpentry/lc-styleguide/refs/heads/main/hex/lc-hex-white.svg
---
```

The `logo` setting accepts a web address, so we do not have to download
anything. It also accepts the path to a file in the project, for example
`images/logo.svg`, if a logo should work without an internet connection. Render
the dashboard to see the new look. As with the image in the skeleton episode,
the computer needs to have an internet connection while rendering.

You can browse the full list of themes, with previews, in the
[Quarto theming documentation](https://quarto.org/docs/output-formats/html-themes.html).
Try a few and see which one fits your institution.

## Value box colors

Recall the `color` option of the value boxes (`primary`, `success`, `warning`,
`info`). These names refer to a fixed set of color roles defined by Bootstrap,
the framework that dashboards are built on: `primary`, `secondary`, `success`,
`info`, `warning`, `danger`, `light` and `dark`. The theme defines what each
role looks like, so the value boxes automatically match the theme, without
looking up color codes. 

If we need a color outside this set, for example a color from an institution's
corporate design, the `color` option also accepts any CSS color value, such as a hex code.
Here the "Open Access Share" box uses a light blue:

```r
#| content: valuebox
#| title: "Open Access Share"
#| icon: percent
#| color: "#B5D7F7"

round(mean(oa_df$is_oa) * 100, 1)
```

Note the quotation marks around the hex code. Without them, the `#` starts a
comment in the chunk options, and rendering fails with an error about invalid
YAML.

## Styling charts to match

Our `ggplot2` charts do not automatically pick up the theme of the dashboard.
They need their own styling. 

We make two additions to our `ggplot2` code: 

**Using a built-in `ggplot2` theme**, added with `+` like any other layer. 
The function `theme_minimal()` removes the grey background, 
which fits dashboard cards well.

We add it to the chart in the "Overview" page:

```r
#| title: "Open Access Share by Publication Year"

oa_df |>
  group_by(publication_year) |>
  summarise(oa_share = mean(is_oa) * 100) |>
  ggplot(aes(x = factor(publication_year), y = oa_share)) +
  geom_col() +
  labs(x = "Publication year", y = "Open access share (%)") +
  theme_minimal()
```

**Defining our own OA colors.** For a second chart we want every OA status to have its own
color. A *named vector* is a series of values in which every entry has a name. We create a 
color vector, by using the OA statuses as names and color names as values. 

The function `scale_fill_manual()` from `ggplot2` can apply such a vector to the plot: 
it assigns each bar the color whose name matches its status.

Because the colors are used in the whole dashboard, we define them in a new
setup chunk below the two existing ones. Check the statuses in your data first
with `count(oa_df, oa_status)` in the Console. Then add one entry for each
status that occurs:

```r
#| include: false
oa_colors <- c(
  gold = "gold",
  hybrid = "orange",
  green = "forestgreen",
  bronze = "chocolate",
  diamond = "skyblue",
  closed = "grey"
)
```

Run the chunk with the green play arrow. Now we add a second chart card below
the first one in the left column. It shows the share of each OA status per
publication year. We count the articles per year and status, calculate the share
of each status within its year, and map `oa_status` to the bar color with
`fill = oa_status`:

```r
#| title: "Open Access Status by Publication Year"

oa_df |>
  count(publication_year, oa_status) |>
  group_by(publication_year) |>
  mutate(share = n / sum(n) * 100) |>
  ggplot(aes(x = factor(publication_year), y = share, fill = oa_status)) +
  geom_col() +
  scale_fill_manual(values = oa_colors) +
  labs(x = "Publication year", y = "Share of articles (%)", fill = "OA status") +
  theme_minimal()
```

Render the dashboard. The bars of each year add up to 100%, and every OA status
has the same color wherever it appears.

## Formatting numbers consistently

For value boxes, and anywhere else we display a large number, a comma as the
thousands separator makes numbers easier to read at a glance, for example `3047` versus
`3,047`. The `format()` function with its `big.mark` argument adds a thousands 
separator to large numbers:

```r
format(nrow(oa_df), big.mark = ",")
```

We wrap it around the value in the "Total Publications" box:

```r
#| content: valuebox
#| title: "Total Publications"
#| icon: book
#| color: primary

format(nrow(oa_df), big.mark = ",")
```

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: Apply the styling everywhere

Go through the dashboard and check the following:

1. The count value boxes "Total Publications" and "Open Access Publications"
   use `format(..., big.mark = ",")`.
2. Both charts have `theme_minimal()`.
3. The YAML header contains a theme and a logo.

Then choose a different theme, change the color of one value box and render the
dashboard again. Does everything still look consistent?

:::::::::::::::::::::::: solution

## Solution

```r
#| content: valuebox
#| title: "Open Access Publications"
#| icon: unlock
#| color: success

format(sum(oa_df$is_oa), big.mark = ",")
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints

- Set `theme` and `logo` inside `dashboard:` in the YAML header to style the whole dashboard at once
- Value box `color` options (`primary`, `success`, `warning`, ...) automatically match the theme
- `ggplot2` charts need their own styling, such as `theme_minimal()`
- The color option of a value box also accepts any CSS color value, such as a hex code in quotation marks
- A named vector of colors, passed to `scale_fill_manual()`, gives each OA status a consistent color
- `format(x, big.mark = ",")` adds thousands separators to numbers we display

::::::::::::::::::::::::::::::::::::::::::::::::
