### Charter:
* Exploratory testing: Explore summary page with different forecast base times to discover reliability of diff '0' calculation

### Testers:
* Mike Walker-Rose
### Date:
* 16/07/24
### Duration:
* 45 mins
### Scope:
* This charter is focused on verifying the behaviour of the summary table where the diff is described as 0. 
* A bug has existed where the pollutants have an AQI diff but this is not represented
### References:
* deployed UI http://64.225.143.231/city/summary
### Test Approach:
* Navigate to deployed UI
* Explore different base forecast dates 
* Look for diffs of 0 and check if the pollutant values are sensible for this diff
### Notes