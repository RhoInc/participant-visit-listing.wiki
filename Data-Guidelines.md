¡data guidelines!

The Participant Visit Listing accepts [JSON](https://en.wikipedia.org/wiki/JSON) data of the format returned by `[d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md)`. The collection of displays visualizes clinical schedule of events data with **one row per participant per visit** plus the required variables specified below.

## Data structure
one record per participant per visit

## Data specification
required and optional variables:

| Setting | Data Type | Description | Required? |
|:--------|:----------|:------------|:----------|
|site_col|string|name of variable that captures site|true|
|id_col|string|name of variable that captures participant ID|true|
|id_status_col|string|name of variable that captures participant status|true|
|visit_col|string|name of variable that captures visit|true|
|visit_order_col|string|name of variable that captures sort order of visit|false|
|visit_date_col|string|name of variable that captures date of visit|true|
|visit_day_col|string|name of variable that captures study day of visit|true|
|visit_status_col|string|name of variable that captures status of visit|true|
|visit_status_order_col|string|name of variable that captures sort order of visit status|false|
|visit_text_col|string|name of variable that captures text to be printed in listing cells|false|
|visit_text_color_col|string|name of variable that captures desired color of visit status|false|
|visit_status_description_col|string|name of variable that captures a more detailed description of the visit status|false|
|visit_status_exclusion_col|string|name of variable that identifies visit statuses to exclude from visit status legend|false|
|filter_cols|array|custom filter variables, in addition to site and participant status|false|
