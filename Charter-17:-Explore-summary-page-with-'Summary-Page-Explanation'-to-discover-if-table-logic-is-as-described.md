### Charter:
* Explore summary page with 'Summary Page Explanation' to discover if table logic is as described
### Testers:
* Mike Walker-Rose
### Date:
* 23/07/24
### Duration:
* 45 - 90 mins
### Scope:
* This charter is focused on verifying the behaviour of the summary table where multiple pollutants have the same diff
* The behaviour of the table is now described in a wiki document and we will need to verify:
  * Where there are multiple times the data diverges for a particular pollutant with the same overall AQI difference, we will prefer items where the forecast is higher than the measured. I.e if at 12:00 we have forecast 4, measured 6, and at 15:00 we have forecast 6, measured 4, we will display 15:00 values for the pollutant.
  * Where there is no difference here, the time with the highest overall AQI will be shown. I.e if at 12:00 we have forecast 5, measured 3, and at 15:00 we have forecast 6, measured 4, we will display 15:00 values for the pollutant.
  * Where there is no difference, we will usually return the earliest time. I.e if at 12:00 we have forecast 6, measured 4, and at 15:00 we have forecast 6, measured 4, we will display 12:00 values for the pollutant.
  * Where there are multiple pollutants with the same overall AQI difference, we will prefer items where the forecast is higher than the measured. I.e if for PM2.5 we have forecast 4, measured 6, and PM10 we have forecast 6, measured 4, we will display forecast 6, measured 4, difference +2. Effectively we preference a positive difference over a negative difference.
  * Where there is no difference here, the AQI's with the highest overall AQI value will be preferred. I.e if for PM2.5 we have forecast 5, measured 3, and for PM10 we have forecast 6, measured 4, we will display forecast 6, measured 4, difference +2.
  * When there is no further difference it no longer matters, as the displayed value would be the same.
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

