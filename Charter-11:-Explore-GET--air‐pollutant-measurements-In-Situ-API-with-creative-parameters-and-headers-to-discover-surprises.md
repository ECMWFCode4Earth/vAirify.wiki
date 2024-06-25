### Charter:
* Explore GET air‐pollutant measurements In Situ API with creative parameters and headers to discover surprises

### Testers:
* Mike Walker-Rose
### Date:
* 25/06/24
### Duration:
* 45 - 90 mins
### Scope:
* Assessing response of the API to different headers and parameters
### References:
* Postman
* MongoDB
### Test Approach:
* Seed the QA database with expected data
* Using Postman and different test heuristics for inputs, try to generate unexpected results
* Observe if response error is clear and helpful
### Notes
`date_from`
  * missing - 422, "msg": "Field required"
  * empty - 422, "msg": "Input should be a valid datetime or date, input is too short",
  * date format
    * / 422, "msg": "Input should be a valid datetime or date, invalid date separator, expected `-`",
    * . 
    * 20-07-2024T14%3A00%3A00.000%2B00%3A00 (/,.) 422
    * 2024/07/20T14%2A00%3A00.000%2B00%3A00  422, "msg": "Input should be a valid datetime or date, invalid character in year",
  * number - 1: 200, returns all, 20000000000: 200 []
  * negative number - -200000, 200 returns all
  * decimal - 0.1: 200, returns all 
  * whitespace -  "Input should be a valid datetime or date, input is too short",
  * leading spaces - 422, "msg": "Input should be a valid datetime or date, invalid character in year",
  * trailing space - 422, "msg": "Input should be a valid datetime or date, unexpected extra characters at the end of the input",
  * middle space - "msg": 422, "msg": "Input should be a valid datetime or date, unexpected extra characters at the end of the input",
  * long paragraph -"msg": 422, "msg": "Input should be a valid datetime or date, invalid character in year",
  * <>, 422, "msg": "Input should be a valid datetime or date, input is too short",

`date_to`
  * missing - 422, "msg": "Field required"
  * empty - 422, "msg": "Input should be a valid datetime or date, input is too short",
  * date format
    * / - 422,"msg": "Input should be a valid datetime or date, invalid date separator, expected `-`",
    * . - 422,"msg": "Input should be a valid datetime or date, invalid date separator, expected `-`",
    * 2024/07/20T14%2A00%3A00.000%2B00%3A00 "msg": "Input should be a valid datetime or date, invalid character in year",
  * number - 2000: 200 empty array, 200000000000000: 200 all results
  * negative number - -3 200 empty array
  * leading spaces - 422, "msg": "Input should be a valid datetime or date, invalid character in year",
  * trailing space - 422, "msg": "Input should be a valid datetime or date, unexpected extra characters at the end of the input",
  * middle space - 422, "msg": "Input should be a valid datetime or date, unexpected extra characters at the end of the input",
  * long paragraph -"msg": 422, "msg": "Input should be a valid datetime or date, invalid character in year",
  * <>, 422 "msg": "Input should be a valid datetime or date, input is too short",

`location_type`
  * missing - 422 "msg": "Field required",
  * empty - 422, "msg": "Input should be 'city'",
  * number - 422, "msg": "Input should be 'city'",
  * negative number - 422, "msg": "Input should be 'city'",
  * Various spellings and capitalizations of 'city' - 422, "msg": "Input should be 'city'",
  * whitespace - 422, "msg": "Input should be 'city'",
  * leading spaces - 422, "msg": "Input should be 'city'",
  * trailing space - 422, "msg": "Input should be 'city'",
  * middle space - 422, "msg": "Input should be 'city'",
  * long paragraph  -422, "msg": "Input should be 'city'",
  * <> and other symbols in conjunction with city, 422, "msg": "Input should be 'city'"
  * [city,city] 422, "msg": "Input should be 'city'"

`location_names` 
  * empty - 200 OK, empty array
  * number (big, small, decimal) - 200 OK, empty array
  * negative number (big, small, decimal) - 200 OK, empty array
  * whitespace -  200 OK, empty array
  * leading spaces - 200 OK, empty array
  * trailing space - 200 OK, empty array
  * middle space - 200 OK, empty array
  * long paragraph - 200 OK, empty array
  * <> and other symbols - 200 OK, empty array
  * can support multiple parameters? 
    * Add lots of duplicates, works the same
    * various permutations
    * param value that doesn't exist in there

`api_source`
  * empty - 200 OK, empty array
  * number (big, small, decimal) - 200 OK, empty array
  * negative number (big, small, decimal) - 200 OK, empty array
  * whitespace -  200 OK, empty array
  * leading spaces - 200 OK, empty array
  * trailing space - 200 OK, empty array
  * middle space - 200 OK, empty array
  * long paragraph - 200 OK, empty array
  *  Various spellings and capitalizations of 'OpenAQ' - 200 OK, empty array
  * <> and other symbols 200 OK, empty array

### Conclusions
* `date_from` and `date_to` 
    * 500 internal server error if you set the year to 0000
    * Can send a number as a date (+/-)
* `location_names` and `api_sources` don't seem to have any validation
