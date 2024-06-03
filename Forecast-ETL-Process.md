Our data source for world forecasted pollutant values is CAMS. More detail about the API can be found [here](https://github.com/ECMWFCode4Earth/vAirify/wiki/CAMS-Schema)

The high level ETL process is as follows:
1. Fetch list of cities in scope from the locations collection
1. Retrieve pollutant forecast data from CAMS for the next 5 days and latest forecast model
1. Use location lat/lng positions to retrieve the pollutant forecast values for each city using bilinear interpolation 
1. Transform data into appropriate structure and persist each forecast into the database


### Location Association Mechanism

Cities in the locations collection all contain a latitude/longitude coordinate pair indicating their location. Forecast for this specific location is calculated via bilinear interpolation on the CAMS data i.e. a weighted average of the forecast around the 4 surrounding lat/lng points of this location.

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110030119/8f99df9b-6c08-431d-9c53-ec38f9e2a274)


