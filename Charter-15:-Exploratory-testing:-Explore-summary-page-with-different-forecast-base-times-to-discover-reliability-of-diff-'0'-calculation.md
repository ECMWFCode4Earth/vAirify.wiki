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
* should not see any differences in colour between forecast and measured for pollutants when the diff is 0
### Notes
* Most recent base time where I can get a 0 is 12/07 12:00
* went back a week, checked every 0 diff for basetimes of 00 and 12, confirmed there was no instance of the bug repeating
![image](https://github.com/user-attachments/assets/35de435b-715a-4798-8f01-81c2296af295)

### Conclusion
Cutting test short after 25 minutes, satisfied this bug is fixed

