---
title: "Rendering, Updating and Sharing"
teaching: 24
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
document from top to bottom and writes an output file with the name of the 
document, here `oa_dashboard.html`. The file is saved in the project folder. 
To open it, click it in the **Files** pane and choose **View in Web Browser**, 
or double-click it in the file manager.
 
Look at the **Files** pane. Next to `oa_dashboard.html` there is a second item, 
the folder `oa_dashboard_files`. Quarto creates it by default.
 
:::::::::::::::::::::::::::::::::::::: instructor
 
Let everybody find the HTML file and the folder `oa_dashboard_files` in the 
**Files** pane. Open the HTML file in a web browser, so that learners see 
what can be sent to colleagues.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
## Making the dashboard one file
 
An HTML file contains the text and the structure of the dashboard. To display 
it, a web browser needs more than that: style files that define the layout and 
colors, scripts that make the table searchable and sortable, and images. By 
default, Quarto saves these supporting files in a files folder (here `oa_dashboard_files`), and 
the HTML file refers to them. If we send only `oa_dashboard.html` to a colleague, 
the browser cannot find the supporting files and displays the dashboard 
incompletely. We would have to send the file and the folder together.
 
A **self-contained HTML file** has the supporting files embedded inside it. It 
is one file that a browser can display on its own, for example as an email 
attachment or on an intranet page.
 
We switch this on with one more setting in the YAML header, `embed-resources: true`. 
It is a sub-setting of `dashboard`: `format:` gets its own line, `dashboard:` is 
indented below it and `embed-resources: true` is indented one level further 
(see the callout on indentation in the skeleton episode):
 
```yaml
---
title: "Open Access Monitoring Dashboard"
format:
  dashboard:
    embed-resources: true
---
```
 
Render again and look at the **Files** pane. The folder `oa_dashboard_files` is 
gone. The HTML file does not need it anymore, because everything the dashboard 
needs is embedded inside `oa_dashboard.html`.
 
:::::::::::::::::::::::::::::::::::::: instructor
 
If `oa_dashboard_files` is still shown, the **Files** pane has not been updated. 
Use the refresh button of the pane. If `bad indentation` appears, refer to the 
callout on indentation in Episode 2.
 
Optional check (about 2 minutes): copy `oa_dashboard.html` to another folder, 
for example the desktop, and open it there in a web browser. The dashboard looks 
the same without the folder next to it.
 
::::::::::::::::::::::::::::::::::::::::::::::
 
## Updating the dashboard
 
This is where a code-based dashboard pays off. Imagine a new data export arrives
next quarter:
 
1. Save the new CSV in the `data` folder, either with the same file name or with
   a new name that we change in the data setup chunk
2. Click **Render**
 
Every value box, chart and table is recalculated. The same works for data from a different
institution: only the file name in the line that reads the data changes. In the 
following challenge, we render the dashboard with the data of a second institution.
 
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
for details.
 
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
 
- **Render** runs all code and writes an output file
- By default, the HTML file needs the folder with supporting files; `embed-resources: true` embeds them and makes the dashboard a single, self-contained HTML file
- To update the dashboard, replace the data and render again; to change the institution, change the file name in the data setup chunk
- A dashboard can be shared as a single HTML file, or published via different publishing platforms, such as Quarto Pub or GitHub Pages
 
::::::::::::::::::::::::::::::::::::::::::::::::
 
