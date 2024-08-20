### Charter:
* Explore production summary table with reference to the database to discover accuracy
### Testers:
* Mike Walker-Rose
### Date:
* 20/08/24
### Duration:
* 45 - 90 mins
### Scope:
* UI summary table on prod
### References:
* UI
* prod database
### Test Approach:
* Query the prod forecast database for a specific city and base time
* Query the prod in situ database for a specific city across the different measurement dates for a forecast window of 1
* Manually calculate the average in situ values for each in situ measurement date
* Compare to the forecasts for the window
* compare to the table in the UI

### Notes