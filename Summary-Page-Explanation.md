How is the "aqi level" data selected on the summary page?

![image](https://github.com/user-attachments/assets/0bd7afa0-39c0-4f02-9533-f97667afd181)
#### Take the example city above, all the highlighted values have an AQI diff of one. This happens due to the code below:
![image](https://github.com/user-attachments/assets/29009ea8-a71c-47b4-a7be-0412bb63ec0d)
#### In:
![image](https://github.com/user-attachments/assets/560de121-8627-44d7-80c1-86a507c19007)
#### This small section of code replaces the "AQI level" fields with the forecast and measurement AQI with the highest difference. 