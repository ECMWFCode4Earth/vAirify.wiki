# Charter:
   - Explore textures API using different inputs to detect issues

# Testers:
   - Benjamin Ell-Jones

# Date:
  - 05/08/2024

# Duration:
  -  45-90 mins

# Scope:
  - Test Textures API with postman using different inputs to seek any unexpected behaviour
  - Use a heuristics cheat sheet to get inspiration for different inputs

# References:
  - Postman
  - Textures API
  - Ministry of Testing [Test Heuristics Cheat Sheet](https://www.ministryoftesting.com/articles/test-heuristics-cheat-sheet)

# Test Approach:
  - Use Postman to test a variety of parameters
  - Turn off db container and trying to make a request to see if a 500 error code is returned
# Notes:
![image](https://github.com/user-attachments/assets/59a027d4-8d6c-4c6b-8383-65d4ebec60f3)
![image](https://github.com/user-attachments/assets/67e037ea-6f83-4f89-953c-035486a0931a)
![image](https://github.com/user-attachments/assets/ec4911b2-2d07-4dcf-9975-ee70d6452726)

Tried putting spaces in different places for example, before date, after date, throughout the date etc

![image](https://github.com/user-attachments/assets/fdc4e2b3-fd0a-403e-904b-a82bd5acbb88)
Seeded database with leap day date to check that is still returned that bit of data

![image](https://github.com/user-attachments/assets/ed8b0e3a-5b79-4a56-8216-aa9c4493ec46)
![image](https://github.com/user-attachments/assets/b400f0ac-2988-43ea-a3a3-af718b3c6856)
![image](https://github.com/user-attachments/assets/a063514b-6e6f-42ae-8634-479c7e63dafe)
Tried a few always invalid days, they returned 404 rather than an error. Maybe we should disallow these? Seems to work fine for September 31st however

![image](https://github.com/user-attachments/assets/576782eb-1d9e-48e2-bfaf-5dad1329a3b3)
Does seem to reject completely, outlandishly invalid date numbers

![image](https://github.com/user-attachments/assets/062e30e1-4f49-4c42-baa3-7531d1bbd02e)
Tested to see if removing base_time caused and error

![image](https://github.com/user-attachments/assets/ece612cc-39ad-48de-bebe-e3be9974a2a6)
Provided empty date, returned error

![image](https://github.com/user-attachments/assets/35b88198-1162-43ad-a323-e7c32c2834aa)
Checked to see if it errors if given a non leap year date. It does not give an error, it just returns no data (no data like this in database during test it probably should error before then).

![image](https://github.com/user-attachments/assets/1c7f6a28-0ec3-4aca-b837-c285b11ef348)
Does seem to expect a specific date format and does not work with any other.

![image](https://github.com/user-attachments/assets/b1f1d9cb-cb1e-4b85-99e1-6d121dc101ca)
Checked to see if using Z instead of +00:00 works, it does.

![image](https://github.com/user-attachments/assets/fc145b3c-6c42-4b71-b2d9-ea4ce1b47864)
Sent date to api as a string, does not work, as expected

Tried to disable the database and get a 500 error from the api, however this did not seem to work as postman request would not timeout and give any error, it would just keep going.

# Conclusion 
Seems to be fine, for the most part however, there are a few things to note, these may or may not require action:
- Checked to see if it errors if given a non leap year date. It does not give an error, it just returns no data (no data like this in database during test it probably should error before then).
- Tried a few always invalid days, they returned 404 rather than an error. Maybe we should disallow these? Seems to work fine for September 31st however, we get an error as we would expect.