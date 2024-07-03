### Charter:
* Explore UI after data outage to verify display
### Testers:
* Mike Walker-Rose
### Date:
* 3/7/24
### Duration:
* 45 - 90 mins
### Scope:
* UI summary and city tables and graphs
### References:
* MongoDB
* Postman
* UI
### Test Approach:
* Make the same API calls as the UI in postman and compare with data represented in tables / graphs

### Notes
* UI summary page
  * Forecast data - GET request to `http://64.225.143.231/api/air-pollutant/forecast?location_type=city&valid_time_from=2024-07-02T00%3A00%3A00%2B00%3A00&valid_time_to=2024-07-03T09%3A00%3A00%2B00%3A00&base_time=2024-07-02T00%3A00%3A00%2B00%3A00&location_name=London`
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/9b60d9f4-2180-43d8-9aef-5b2a4e502d9f)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/a9bf62c9-1830-4075-ab60-b0a46a5093f3)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/a6202701-3b89-45af-89e9-f6d8307345b3)
  * Able to verify that the forecast measurements match for pollutants ✅ 
  * What is the logic for the AQI level figure?
  * Measured data - GET request to for example `http://64.225.143.231/api/air-pollutant/measurements/summary?measurement_base_time=2024-07-03T09%3A00%3A00%2B00%3A00&measurement_time_range=90&location_type=city`
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/0707460f-13d8-4d84-acbf-d20c4966590e)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/1616f04b-fc4d-4a57-a783-7cebb68bd638)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/e4674d00-7f51-4417-8b5a-a1c3860cb75f)
  * able to verify measured matches request ✅ 
* City page
  * GET request to `http://64.225.143.231/api/air-pollutant/forecast?location_type=city&valid_time_from=2024-07-02T00%3A00%3A00%2B00%3A00&valid_time_to=2024-07-07T00%3A00%3A00%2B00%3A00&base_time=2024-07-02T00%3A00%3A00%2B00%3A00&location_names=Baku`
  * Baku - check AQI plot against responses ✅ 
  * check pollutant plots ✅ 
  * GET request to `http://64.225.143.231/api/air-pollutant/forecast?location_type=city&valid_time_from=2024-07-02T00%3A00%3A00%2B00%3A00&valid_time_to=2024-07-07T00%3A00%3A00%2B00%3A00&base_time=2024-07-02T00%3A00%3A00%2B00%3A00&location_name=Baku`
  * check pollutant plots ✅ 
