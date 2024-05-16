## File names 
- `/notebooks/01_openaq-data-overview.ipynb`
- `/notebooks/01_openaq-data-overview.py`

## Motivation
[OpenAQ](https://openaq.org) provides access to thousands of real-time air pollution measurement stations via a free API. For our target list of cities around the world, we want to explore the following questions:
1. How many cities are covered by the OpneAQ database for individual pollutants?
2. How homogeneous is the data across different stations for the same city?
3. Will spurious measurements be a problem? How can we detect outliers?

## Methods
- fetch all available data for the last 7 days for each city from the OpenAQ API
- save all data for stations providing any of ["o3", "no2", "so2", "pm10", "pm25"] within a radius of 25 km (i.e. API max)
- plot global maps of cities with available data and time series for all stations for the last 7 days grouped by city 

## Results
### Global coverage
- no data for any pollutant at any point over the last week for 50 out of the 153 cities 
- best coverage for Europe, North America and Eastern Asia
- average of $\sim$ 9 stations per location
- most measurements for $PM_{2.5}$, fewest for $SO_{2}$ and $O_{3}$

<img src="https://github.com/ECMWFCode4Earth/vAirify/assets/80361118/c92bc6af-be88-42db-9e7b-a8fc536f70d7" width="800">

### Local Variability
- consistency between stations within the same city/region highly variable (e.g. see below for dominant diurnal ozone cycle in Warsaw; large spread in Athens, non-stationary)
<img src="https://github.com/ECMWFCode4Earth/vAirify/assets/80361118/50e827cb-7284-4329-b991-3caa4373cdc1" width="800">
<img src="https://github.com/ECMWFCode4Earth/vAirify/assets/80361118/453c597b-1cd3-4c14-989f-7358e71cd290" width="800">

- air quality stations likely clustered around pollution hot spots, e.g. see $SO_{2}$ peaks around large streets (Hallein A10, Hallein B159) in Salzburg
<img src="(https://github.com/ECMWFCode4Earth/vAirify/assets/80361118/943d47c9-5f4a-468e-a9db-cb34a4dd6aba" width="800">

- large spread across stations for all pollutants in Lima (see below)
- e.g. for $PM_{10}$, choice of station/averaging makes difference between AQI level 1 (<20) or 6 (>150)
<img src="https://github.com/ECMWFCode4Earth/vAirify/files/15341439/Lima_OpenAQ_individual_pollutants_20240510_20240516.pdf" width="800">


