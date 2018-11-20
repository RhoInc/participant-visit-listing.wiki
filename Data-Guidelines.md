The Participant Visit Listing accepts [JSON](https://en.wikipedia.org/wiki/JSON) data of the format returned by [`d3.csv()`](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md). The collection of displays visualizes clinical schedule of events data with **one row per participant per visit** plus the required variables specified below.

## Data structure
one record per participant per visit

## Data specification
required and optional variables:

| Setting | Default | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|**site_col**|site_name|string|name of variable that captures site|**Y**|
|**id_col**|subjectnameoridentifier|string|name of variable that captures participant ID|**Y**|
|**id_status_col**|subject_status|string|name of variable that captures participant status|**Y**|
|**visit_col**|visit_name|string|name of variable that captures visit|**Y**|
|**visit_order_col**|visit_number|string|name of variable that captures sort order of visit|**N**|
|**visit_date_col**|visit_date|string|name of variable that captures date of visit|**Y**|
|**visit_day_col**|visit_day|string|name of variable that captures study day of visit|**Y**|
|**visit_status_col**|visit_status|string|name of variable that captures status of visit|**Y**|
|**visit_status_order_col**|visit_status_order|string|name of variable that captures sort order of visit status|**N**|
|**visit_text_col**|visit_text|string|name of variable that captures text to be printed in listing cells|**N**|
|**visit_text_color_col**|visit_text_color|string|name of variable that captures desired color of visit status|**N**|
|**visit_status_description_col**|visit_status_description|string|name of variable that captures a more detailed description of the visit status|**N**|
|**visit_status_exclusion_col**|plot_exclude|string|name of variable that identifies visit statuses to exclude from visit status legend|**N**|
|**filter_cols[0]**|subset1|array|subset1|**N**|
|**filter_cols[1]**|subset2|array|subset2|**N**|
|**filter_cols[2]**|subset3|array|subset3|**N**|
|**filter_cols[3]**|overdue2|array|overdue2|**N**|
