# Q&A
## How do I add a new location to the database?

Add the ID, city, country, latitude, longitude and timezone to the CAMS_locations_V1.csv file. Then 
python add_cities_to_locations.py <db_url> <db_name>

## How do I add a new measuring station?

By default, all measuring stations are retrieved

## How do I increase the radius for including stations?

To change the radius of the OpenAq request, open the openaq_dao.py in air-quality-backend/etl/src/in_situ/openaq_dao.py and adjust the radius parameter in the query_params dictionary. 
There is no radius setting for the forecast request.


