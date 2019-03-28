# User Requirements

## Regression Tests

**Legend**
- Confirm a legend appears in the top left labeled _Visit Status_ with one legend item per visit status.
- Confirm visit statuses flagged in the [data](https://github.com/RhoInc/viz-library/blob/master/data/dataCleaning/visits/dmv_Visits.csv) by the `plot_exclude` column do not appear in the visit status legend.
- Confirm the visit status legend info icons (&#9432;) have tooltips that match the contents of the `visit_status_description` column in the [data](https://github.com/RhoInc/viz-library/blob/master/data/dataCleaning/visits/dmv_Visits.csv).
- The info icon tooltips of expected/overdue visit statuses in the Visit Status legend should describe the visual appearance of expected/overdue visits in the charts
- Verify # of participants appears in the same place in both Charts and Listing. It should be in the right corner below the filter drop downs and above the charts/listing.
- The number of participants appears in the same place in both Charts and Listing. It should be in the right corner below the filter drop downs and above the charts/listing

**Filters**
- Confirm the controls section contains _Site_, _Participant Status_, _Analysis Subset 1_, _Analysis Subset 2_, _Analysis Subset 3_, and _>1 Overdue Visits_ filters.
- Confirm the _Participant Status_ dropdown allows zero or more selections.
- Confirm the _Analysis Subset 2_ subsets the set of visits presented in the listing and charts.
- Confirm the listing and charts react as expected when filters change.
- Verify that the # of Overdue Visits dropdown updates the subset of participants as expected. For example, set the dropdown to 2 and verify that those participants actually have two overdue visits (you may need to view the Study Day Chart/Schedule of Events by Study Day to confirm).
- Verify the >1 Overdue Visits dropdown no longer appears
- Verify The # of Overdue Visits dropdown is present, and appears before the Analysis Subsetter filters
- Confirm that the minimum option for # of Overdue Visits dropdown is 0. It can have more but at least 0 must be present.
- Specify a nonexistent filter variable in the Custom Filter Variables field. No filter representing that variable should appear and the webpage should render as expected.

**Tabs**
- Confirm the listing displays initially.
- Confirm the listing tab is highlighted initially.
- Confirm that clicking the _Charts_ tab hides the listing, displays the charts, removes the _Listing_ tab highlighting, and highlights the _Charts_ tab.
- Confirm that depending on which tab the user is on, the corresponding three animated balls should appear when the user changes any controls or switches tabs
- Confirm the three animated balls should disappear as soon as the view is updated

**Listing**
- Confirm the listing displays as a heat map without text by default.
- Confirm when loading the listing, three animated balls appear to the left of the Listing tab
- Confirm when loading the charts, three animated balls appear to the right of the Charts tab
- Confirm the listing has a checkbox in the upper left labeled _Display cell text_.
- Confirm the non-visit columns sort alphanumerically.
- Confirm the visit columns sort by chronologically, i.e. by visit date.
- Confirm a `div` appears to the right of _Display cell text_ containing the text of the clicked column, an arrow indiciating sort direction, and an _X_.
- Confirm clicking the `div` removes that column from the sort order.
- Confirm hovering over visit column headers reveals a breakdown of visit status for that visit.
- Confirm hovering over any table body row displays a black border underneath that row.
- Confirm hovering over a participant ID cell reveals a breakdown of visit status for that participant ID.
- Confirm _each and every_ visit cell tooltip contains participant ID, visit, visit date, and visit status.
- Confirm checking the _Display cell text_ checkbox reveals the text in each cell and changes the row backgrounds to white and gray striping.
- Confirm unchecking the _Display cell text_ checkbox hides the text in each cell and sets the cell backgrounds to the color of the associated visit status.
- Confirm one or more export buttons appear at the bottom of the chart: _CSV_; _XLSX_ if one of the _xlsx_ or _xlsx-style_ libraries is loaded; and _PDF_ if the _jspdf_ and _jspdf-autotable_ libraries are loaded (PDF is still experimental, ignore this for now, per Spencer).
- Confirm upon clicking an export button a file of the selected format downloads and contains a table with the same structure as the listing.
- Verify the heat map feature in listing has been removed and only display text

** Charts**
- Confirm the settings form in CAT should load controls for each setting.
- Confirm a chart with participant on the y-axis and visit on the x-axis appears in the Charts tab on the left.
- Confirm a chart with participant on the y-axis and study day on the x-axis appears in the Charts tab on the right
- Confirm that each chart can be minimized, split half-screen, or maximized via the buttons in the top right of each chart.
- Confirm completed/missed visits do not have a white circle in their center, i.e. are solid.
- Confirm future/expected/overdue visits have a white circle in their center.
- Confirm visit values are rotated by 45° in the _Schedule of Events by Visit_ chart both at the top of the chart and at the bottom.
- Confirm _Schedule of Events by Visit_ chart contains rectangles instead of circles for each visit and participant intersection.
- Confirm unscheduled/early termination visits appear only in the _Schedule of Events by Study Day_ chart.
- Confirm unscheduled/early termination visits are annotated in the _Schedule of Events by Study Day_ chart with the first character of the visit value, e.g. _U_ for _Unscheduled Visit_ or _E_ for _Early Termination Visit_.
- Confirm Charts should be rendered on separate tabs when chart_layout = 'tabbed'.
(When the layout is tabbed, you'll also need to make sure "active_tab" setting is set to 'Visit Chart' or 'Study Day Chart')
- Confirm Charts should be rendered on the same tab when chart_layout = 'side-by-side'.
(When the layout is side-by-side, you'll also need to make sure "active_tab" setting is set to 'Charts' or 'Listing')