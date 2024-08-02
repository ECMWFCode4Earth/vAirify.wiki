# Charter: Manually calculate AQI value using a mocked response to ensure accuracy
  

# Testers:
   - Maxwell Nyamunda

# Date:
 01/08/2024

# Duration:
  -  45 - 90 mins

# Scope:
  -  CityPage UI, JSON mocks

# References:
  Response payload/objects/ echarts

# Test Approach:
 - Manually calculate the value of the point that should be plotted as an in-situ line. Then compare it to the displayed value on screen.
 - Based on current understanding of the in-situ line we should be able to manually calculate the values that should be plotted 
# Notes:
Manually tested on Beijing 01/08/2024 12:00 settings
AQI at a time is averaged if there are any other sites within the same time.


# Conclusion
Manual calculations match up


