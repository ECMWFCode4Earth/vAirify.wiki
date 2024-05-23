![image](https://github.com/ECMWFCode4Earth/vAirify/assets/142179888/61c64796-7fec-4f3e-ae6c-d44f07ed3c51)
* _id : unique id given to a document. Useful for tracking changes made to the document.
* name: This is one of the 153 city names given by ECMWF
* forecast_valid_time : This is the time of which the forecast corresponds to e.g. the levels are predicted to so like so at on 2024-05-25T00:00:00.000+00:00 (Start of the day)
These increment in 3 hours. So should ideally only display 00:00, 03:00, 06:00, 09:00, 12:00, 15:00, 18:00, 21:00, 23:00.
* last_modified_time : This refers to the last time something was changed in the document. Let's say today is Monday and we have predications for the entire week. The forecast we get today may be different CAMS new forecast release. We though AQI would be 5 on a Friday for London, but this new forecast is showing 3. Therefore our document for London would update and our last_modified_time would change to whenever that new document was uploaded.
* created_time : This one is fairly straight forward. I run the program at XX:XX time and the new documents upserted will also convey the same time. This field should stay the same as nothing is getting replaced but rather updated.
* location_type : CAMS has various location types. In our program we are using cities as opposed to countries.
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/142179888/1455a1c0-147b-49b6-8076-d62bf77bafbc)
* This is how we are currently assigning what a "city" is. With a latitude and longitude.
* forecast_base_time : This is the time at which CAMS released the forecast. It can either be at midnight or midday. We are only using midnight. 
* forecast_range : This is like a time marker in the forecast. So essentially in the screenshot above that forecast is predicted for 96 hours ahead of the forecast_base_time Which adds up as we have a 4 day gap between forecast_base_time and forecast_valid_time. (Basically the hourly difference between the two)
* overall_aqi_level : This is what will be displayed for a location overall. It will always show the highest value of our 5 individual pollutants.
Since all of our individual pollutants are 1, the overall_aqi_level is also 1. If they were 1, 3, 4, 1, 1, then our overall_aqi_level would resolve to 4.
* source : This is used to identify which source the data is coming from. In this case it is CAMS.
* aqi_level: This is the level of each individual pollutant. Which is measured and determined by the chart below.
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/142179888/c87afadc-de31-429e-8a1b-e78e122df051)
* value: These are the measured values of each pollutant. These are standardised and then used to determine the aqi_level of each pollutant.