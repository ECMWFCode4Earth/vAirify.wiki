Our data source for world forecasted pollutant values is CAMS. More detail about the API can be found [here](https://github.com/ECMWFCode4Earth/vAirify/wiki/CAMS-Schema)

The high level ETL process is as follows:
1. Fetch list of cities in scope from the locations collection
1. Retrieve pollutant forecast data from CAMS for the next 5 days and latest forecast model
1. Use location lat/lng positions to retrieve the pollutant forecast values for each city using bilinear interpolation 
1. Transform and persist each forecast into the database

