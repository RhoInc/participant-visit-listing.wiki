# User Requirements


# Regression Tests
**Maximize**
- Confirm that each chart can be minimized or maximized, or split half-screen  

**Tabs**
- Confirm that both charts appear on the charts tab
- Confirm Unscheduled/early termination visits do not appear in the listing or in the Schedule of Events by Visit chart 
- Confirm Unscheduled/early termination vists appear in the Schedule of Events by Study Day chart

**Filters**
- Confirm that Analysis Subset 2 subsets the set of visits presented in the listing and charts  

**Hover and Legend**
- Confirm the visit status legend info icons (ⓘ) have tooltips that match the contents of the visit_status_description column in the [data](https://github.com/RhoInc/viz-library/blob/master/data/dataCleaning/visits/dmv_Visits.csv)
- Confirm Visit Statuses flagged by the plot_exclude column do not appear in the visit status legend
- Confirm Visit dates appear in all visit cell tooltips in the listing and in all visit mark tooltips in the charts
- Confirm Visit columns in the listing sort by visit date