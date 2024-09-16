## Charter: Explore retrieved forecast range using different cities to discover if range is implemented correctly

### Testers:
* Mike Walker-Rose

### Date:
* 28/05/24

### Duration:
* 45 mins

### Scope:

This charter is focused on understanding if the range of retrieved forecast data is T+5 days (rather than T+1-5), using different cities and any other variables to observe if the forecast for a city is 5 days ahead with 3hr increments

## References:
* The `forecast` database 

### Test Approach:
* Explore using the list of cities to establish if there are any differences using different data
* Delete all db data, run `run_forecast_etl.py`
* export dataset as csv
* Explore data in excel to establish if behaviour is correct around `forecast_base_time` & `forecast_valid_time`

### Notes
* ran check to see if every single `forecast_base_time` was the same
* ran check to see if every single `last_modified_time` was the same
* ran check to see if every single `created_time` was the same
* ran check to see if every single city had same pattern of valid_date_times (line by line checking each matched an expected valid time that was taken from the Vienna dataset (which had been manually checked to verify incrementing by 3 hrs from `valid_base_time`)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/37001142-e416-4529-b2c1-8c59f6beaf76)


### Conclusion
* No surprises in the data, all checks in the Notes section passed