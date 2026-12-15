---
title: "Rendering, Updating and Sharing"
teaching: 12
exercises: 6
---

:::::::::::::::::::::::::::::::::::::: questions

- How do you turn the dashboard into a file that colleagues can open?
- How do you update the dashboard when new data arrives?
- Where can you go from here?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Render the dashboard to a single, shareable HTML file
- Update the dashboard with new data
- Name next steps for extending the OA dashboard

::::::::::::::::::::::::::::::::::::::::::::::::

## Rendering the dashboard

Every time we click **Render** in RStudio, Quarto runs all the code in the 
document from top to bottom and writes an HTML file with the name of the 
document, here `oa_dashboard.html`. The file is saved in the project folder. 
To open it, click it in the **Files** pane and choose **View in Web Browser**, 
or double-click it in the file manager.

By default, Quarto also creates a folder (`oa_dashboard_files`) with supporting
files that the HTML file needs for its correct display. To share the dashboard 
as **one self-contained file**, for example as an email attachment or on 
an intranet page, we add one more setting to the YAML header. It is a sub-setting 
of `dashboard` called `embed-resources`. We need to indent the `dashboard` setting and add 
`embed-resources: true` below it, indented one level further 
(see the callout on indentation in the skeleton episode):
 
```yaml
---
title: "Open Access Monitoring Dashboard"
format:
  dashboard:
    embed-resources: true
---
```
 
Render again. The resulting dashboard file now embeds everything it needs to be displayed correctly.

## Updating the dashboard

This is where a code-based dashboard pays off. Imagine a new data export arrives
next quarter:

1. Save the new CSV in the `data` folder, either with the same file name or with
   a new name that we change in the data setup chunk
2. Click **Render**

Every value box, chart and table is recalculated. The same works for data from a different
institution: only the file name in the line that reads the data changes.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: One dashboard, two institutions

A colleague from a partner institution would like to see the same dashboard
but for data from Humboldt-Universität zu Berlin. Change the file name in the 
data setup chunk to `oa_data_hu.csv`, and render again.

1. Which value box values change clearly, and which one barely changes?
2. Which publisher has the most publications in the "Publications" table? Is it
   the same publisher as before?
3. How can a reader tell which institution the dashboard shows? Change the
   dashboard so that it does.

:::::::::::::::::::::::: solution

## Solution


1. "Total Publications" (3,047 to 4,125) and "Open Access Publications" change
   clearly. "Open Access Share" is almost the same for both institutions.
2. With both data sets, most publications are published with Wiley. The order of the top
   three publishers is the same, but the numbers differ.
3. Nothing in the dashboard names the institution. Adding it to the title in the
   YAML header fixes this, for example
   `title: "Open Access Monitoring Dashboard: Humboldt-Universität zu Berlin"`.

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Sharing the dashboard

There are several ways to share a dashboard, from straightforward to more involved:

- send the single HTML file by email or put it on a shared drive or intranet page
- publish it on [Quarto Pub](https://quarto.org/docs/publishing/quarto-pub.html) or
  [GitHub Pages](https://quarto.org/docs/publishing/github-pages.html)
- use the institution's web server or an institutional publishing platform

See the Quarto [publishing documentation](https://quarto.org/docs/publishing/)
for details on publishing and sharing.

## Where to go from here

We now have all the building blocks of a Quarto dashboard. Next steps might be:

- change the look of the dashboard with a built-in theme, a logo and custom colors
  (see the Quarto [theming documentation](https://quarto.org/docs/dashboards/theming.html))
- add a **sidebar** and **tabsets** to organize more content
  (see the Quarto [layout documentation](https://quarto.org/docs/dashboards/layout.html))
- add more OA indicators, such as the OA share per transformative agreement
  (`esac_id`), or APC spending if cost data is available
- fetch data directly from open sources such as OpenAlex instead of working
  with a local CSV file
- look at the [Quarto dashboard gallery](https://quarto.org/docs/dashboards/examples/) for ideas

::::::::::::::::::::::::::::::::::::: keypoints

- **Render** runs all code and writes an HTML file; `embed-resources: true` makes it a single shareable file
- To update the dashboard, replace the data and render again
- A dashboard can be shared as a single HTML file, or published on Quarto Pub or GitHub Pages

::::::::::::::::::::::::::::::::::::::::::::::::
