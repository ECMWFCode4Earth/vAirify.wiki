### Charter:
*  Explore forecast window with seeded database data to ensure correct functionality
### Testers:
* Maxwell Nyamunda
### Date:
* 30/08/24
### Duration:
* 45 - 90 mins
### Scope:
* UI summary table on prod
### References:
* UI
* Local database
### Test Approach:
- Seed db with 7 days worth of data. forecast and in-situ
- Each day will have data
- Select forecast window and ensure that only data within said window is shown on the summary table
- test at 00:00 and 12:00 times


### Notes
There are also another 6000+ documents in the DB. These should not show up at all on any options. 

Conclusion:
API filtering is working as expected for 00:00
Window 1:
![image](https://github.com/user-attachments/assets/0aad3e59-9508-4e03-baee-4765750bd3dc)
Window 2:
![image](https://github.com/user-attachments/assets/0102dd03-1635-4a08-99a5-32fbe50a2896)
Window 3:
![image](https://github.com/user-attachments/assets/c4a3d008-a534-4ac4-9573-ed1e63913ffd)
Window 4: 
![image](https://github.com/user-attachments/assets/94cdd161-bee5-46cd-a315-b5f27fdf1e13)
Window 5:
![image](https://github.com/user-attachments/assets/84b20c19-7a7f-4f07-849a-5f70999a0a30)

Same occurence for base time of 12:00 with measurements from noon to midnight
