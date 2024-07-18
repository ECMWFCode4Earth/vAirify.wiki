### Charter:
* Explore summary page with 'Summary Page Explanation' to discover if table logic is as described

### Testers:
* 
### Date:
* 
### Duration:
* 45 - 90 mins
### Scope:
* This charter is focused on verifying the behaviour of the summary table where multiple pollutants have the same diff
* The behaviour of the table is now described in a wiki document and we will need to verify
* When there is a draw between different pollutants
  * the AQI values displayed will be the ones with highest overall AQI value
* When there is still a draw (i.e. a 4 and a 6, and a 6 and a 4)
  * the AQI values with a positive difference will be preferred
### References:
* [deployed UI](http://64.225.143.231/city/summary)
* '[Summary Page Explanation](https://github.com/ECMWFCode4Earth/vAirify/wiki/Summary-Page-Explanation)'
### Test Approach:
* Navigate to deployed UI
* Set up mock data to represent diffs of different sizes
* Check what is represented in the overall forecast / measured / diff is in line with wiki
### Notes

### Conclusion
Cutting test short after 25 minutes, satisfied this bug is fixed

