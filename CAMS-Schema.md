![image](https://github.com/ECMWFCode4Earth/vAirify/assets/142179888/61c64796-7fec-4f3e-ae6c-d44f07ed3c51)
* _id : unique id given to a document. Useful for tracking changes made to the document.
* name: This is one of the 153 city names given by ECMWF
* forecast_valid_time : This is the time of which the forecast corresponds to e.g. the levels are predicted to so like so at on 2024-05-25T00:00:00.000+00:00 (Start of the day)
These increment in 3 hours. So should ideally only display 00:00, 03:00, 06:00, 09:00, 12:00, 15:00, 18:00, 21:00, 23:00.
* last_modified_time : This refers to the last time something was changed in the document. Let's say today is Monday and we have predications for the entire week. The forecast we get today may be different CAMS new forecast release. We though AQI would be 5 on a Friday for London, but this new forecast is showing 3. Therefore our document for London would update and our last_modified_time would change to whenever that new document was uploaded.
* created_time : This one is fairly straight forward. I run the program at XX:XX time and the new documents upserted will also convey the same time. This field should stay the same as nothing is getting replaced but rather updated.
* location_type : CAMS has various location types. In our program we are using cities as opposed to countries.
* 