# Charter:
   - Explore 'fill in' gaps functionality in the forecast etl

# Testers:
   - Benjamin Ell-Jones

# Date:
  - 05/08/2024

# Duration:
  -  45-90 mins

# Scope:
  - Test 'fill in' gaps in the forecast data etl script

# References:
  - forecast data etl script
  - MongoDB

# Test Approach:
  - Use the script and MongoDB to check if this functionality works
  - Test different input parameters such as adjusting FORECAST_RETRIEVAL_PERIOD to be a half day etc. 
# Notes:
First ran with params:
"FORECAST_BASE_TIME": "2024-6-4 00",
"STORE_GRIB_FILES": "True",
"FORECAST_RETRIEVAL_PERIOD": "1"
![image](https://github.com/user-attachments/assets/d0f70fff-09c9-4394-a9f2-771cd5750f21)
Deleted some data with {"forecast_base_time": ISODate('2024-06-03T12:00:00.000+00:00')}
![image](https://github.com/user-attachments/assets/a7fc99bd-3110-4712-8cd2-24bc9c4fa069)
Recovered data by running again
![image](https://github.com/user-attachments/assets/685b3ecd-6d9a-4a7d-af96-8bc0ed35f079)

Trying with half day:
![image](https://github.com/user-attachments/assets/091baae0-96b1-47e3-bb6d-2d8ac9e51319)
Not supported

Running without FORECAST_RETRIEVAL_PERIOD:
![image](https://github.com/user-attachments/assets/53f32432-8167-441f-9535-bea92a0e8570)
![image](https://github.com/user-attachments/assets/f090c898-0031-4758-aa5e-65e65735211b)
Should have outputted 7 days worth of data however I think there was an issue with my laptop / internet that caused it to take a long time then fail. For others it seems to be running fine.

![image](https://github.com/user-attachments/assets/aa5c6b18-2643-4340-9091-f8867ed2c1f7)
Set default to 1 to test.
![image](https://github.com/user-attachments/assets/eac19e71-7150-45d7-a011-06605c938339)
Works fine
![image](https://github.com/user-attachments/assets/378e2de9-a08c-4569-bcc1-acdc7e777f26)
Putting anything other than an int gives an error, which is to be expected

Conclusion:
Everything seem to work as expected