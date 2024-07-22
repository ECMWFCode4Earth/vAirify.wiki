# Q&A
## How do I request only one city from API (for debugging summary page)?
Within the air-quality-backend/api/src/forecast_controller.py change location_name parameter of the get_forecast_data_from_database() function within the get_forecast_data() function.
<br> 
Then within the get_averaged() function in air-quality-backend/shared/src/database/in_situ.py, within the match_criteria dictionary add in the key and value "name": <city name> so for example:
```
match_criteria = {
        "name": "London",
        "measurement_date": {
            "$gte": date_from,
            "$lte": date_to,
        },
        "location_type": location_type.value,
    }
```
Then restart the server, and now it should only be serving the city you selected. This is very useful for debugging. 
## How do I add a new location to the database?
Add the ID, city, country, latitude, longitude and timezone to the vAirify\deployment\database\CAMS_locations_V1.csv file.
<br> 
Then change to the vAirify\deployment\database directory (using the cd command) then run the command:
<br>
python add_cities_to_locations.py <db_url> <db_name>

## How do I add a new measuring station?

By default, all measuring stations are retrieved with in a set radius of the city. So any new ones will automatically be fetched.

## How do I increase the radius for including stations?

To change the radius of the OpenAq request, open the openaq_dao.py in air-quality-backend/etl/src/in_situ/openaq_dao.py and adjust the radius parameter in the query_params dictionary. 
There is no radius setting for the forecast request.


