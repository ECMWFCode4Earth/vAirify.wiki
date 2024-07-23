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
* The behaviour of the table is now described in a wiki document and we will need to verify this is adhered to
* will be able to verify overall aqi behaviour, but not pollutant behaviour visually
### References:
* [deployed UI](http://64.225.143.231/city/summary)
* '[Summary Page Explanation](https://github.com/ECMWFCode4Earth/vAirify/wiki/Summary-Page-Explanation)'
### Test Approach:
* Navigate to deployed UI
* Check what is represented in the overall forecast / measured / diff is in line with wiki
### Notes
* 'The page is automatically ordered by the AQI difference column, starting with the absolute value and then preferring positive differences over negative ones, i.e. the order would be 6, 6, -6, 5, -5, -4, 2 etc' ✅ 
![image](https://github.com/user-attachments/assets/790ef44b-0e39-413c-8166-fe0337c9296b)
* The individual AQI values with the highest difference are those shown in the left most columns. These are the overall AQI values (i.e. across all pollutants) where the difference was at it's maximum.
![image](https://github.com/user-attachments/assets/f70cacec-0f7e-4bca-8085-7997978e0260)
![image](https://github.com/user-attachments/assets/293fec54-1060-429a-980e-2cfaba4fec9f)
* The difference is dictated by the forecast AQI minus the measured AQI. If the measured is higher than the forecast AQI we have a negative difference.
e.g Asuncion 
![image](https://github.com/user-attachments/assets/22530f7f-e2ad-4f8a-8c35-7d68dd6bb699)
* Where there are multiple pollutants with the same overall AQI difference, we will prefer items where the forecast is higher than the measured.
![image](https://github.com/user-attachments/assets/b1efa982-8d12-4723-ad78-39ab70aad853)
![image](https://github.com/user-attachments/assets/ed6f4353-4eff-4302-94d0-87d9aedc7cd9)
* Where there is no difference here, the AQI's with the highest overall AQI value will be preferred
![image](https://github.com/user-attachments/assets/bcd6e5df-82d9-454b-9140-790a081377eb)
![image](https://github.com/user-attachments/assets/361aaf61-0c98-4b53-80e9-e9940b6466b2)
* Toggle:
  * Colour the pollutants that correspond to the maximum difference between forecast and measured overall AQI. I.e. if Overall AQI diff is 3 and pollutant1 has a AQI diff of 3, pollutant2 has a diff of 1, and pollutant3 has a diff of 3, pollutants 1 and 3 are coloured with their corresponding AQI level. AQI values are always highlighted.
![image](https://github.com/user-attachments/assets/a87f1970-b18f-487c-819b-fda532fcbbc6)
  * All pollutant value grid cells coloured and AQI values
![image](https://github.com/user-attachments/assets/e63a7cf7-a8cc-415d-aae8-2bd9ecf867c9)


### Conclusion

* Along side the automation testing checking specific scenarios, I believe this meets the description of the wiki at present