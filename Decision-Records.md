Below is a list of decisions taken on the project, with justification.

| Date     | Who      | Decision                                          | Justification |
| :--------| :------: | :------------------------------------------------ | :------------ |
| 11/06/24 | Team     | UI times will all be in UTC                       | Given it's an international application all times will be displayed in UTC |
| 11/06/24 | Team     | Open AQ measurements in ppm will be used          | After discussions with the mentors we will use the PPM measurements and put in place some functionality to convert |
| 29/05/24 | Team     | OpenAQ measurements in ppm units are not used     | ppm measurements were found to make up a much lower proportion of the measurements received from OpenAQ and didn't have a huge impact on the overall data found for cities. As it is fairly complex to convert ppm to µg/m³, we have discarded these results for now. |
| 20/5/24  | Team     | In situ measurements are stored without AQI or aggregation | Originally the idea was to store in situ measurements for each city in the same way as forecast data, i.e. aggregated to calculate an AQI for each city from many measurements. This aggregation will now be done dynamically when requested from front end as this will allow users to dynamically select which measurements make up a location's AQI |

