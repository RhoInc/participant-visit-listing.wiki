# User Requirements


# Regression Tests
**Maximize**
- Confirm that each chart can be minimized or maximized, or split half-screen  

**Tabs and Charts**
- Confirm that both charts appear on the charts tab
- Confirm Unscheduled/early termination visits do not appear in the listing or in the Schedule of Events by Visit chart 
- Confirm Unscheduled/early termination vists appear in the Schedule of Events by Study Day chart
- Confirm Unscheduled visits are annotated in the Schedule of Events by Study Day chart with the first character of the visit value, e.g. U for Unscheduled Visit or E for Early Termination
- Confirm Visit values are rotated by 45° in the Schedule of Events by Visit chart both at the top of the chart and at the bottom
- Confirm a chart with participant on the y-axis and study day on the x-axis appears in the Charts tab on the right
- Confirm the chart presents unscheduled visits in addition to scheduled visits
- Confirm unscheduled visits are annotated with a single character
- Confirm expected visits are hollow, i.e. they have no fill
- Expected (future) and overdue visits, e.g. visits with a status of Expected or Overdue, appear in charts as a hollow mark, i.e. one without any filling. A donut if you will

**Filters**
- Confirm that Analysis Subset 2 subsets the set of visits presented in the listing and charts  
- Confirm the chart reacts as expected when filters change

**Hover and Legend**
- Confirm the visit status legend info icons (ⓘ) have tooltips that match the contents of the visit_status_description column in the [data](https://github.com/RhoInc/viz-library/blob/master/data/dataCleaning/visits/dmv_Visits.csv)
- Confirm Visit Statuses flagged by the plot_exclude column do not appear in the visit status legend
- Confirm Visit dates appear in all visit cell tooltips in the listing and in all visit mark tooltips in the charts
- Confirm Visit columns in the listing sort by visit date