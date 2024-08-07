This page highlights some initial considerations around the archiving of data in the vAirify platform.

As the vAirify platform continues to gather data with daily runs of the ETL processes the overall size of both the database and pre-processed data textures volumes will continue to grow. Currently there is no upper limit to this growth.

The forecast ETL runs twice a day. The In-Situ data ETL runs once an hour.

Having run both the forecast and In-Situ ETL processes over three days I had the below stored in my local database:


| Date    | Forecast documents | In Situ documents | Data Textures documents |
|:-------:|:------------------:|:-----------------:|:-----------------------:|
| 3rd Aug | 18,819             | 35,141            | 63                      |
| 4th Aug | 18,819             | 35,984            | 60                      |
| 5th Aug | 18,819             | 35,434            | 60                      |
