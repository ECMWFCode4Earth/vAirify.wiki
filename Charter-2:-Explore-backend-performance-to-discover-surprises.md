## Charter:
Explore backend performance to discover surprises

### Testers:
* Mike Walker-Rose

### Date:
* 28/05/24, 04/06/24

### Duration:
* 45 mins

### Scope:
* This charter is focused on improvements in performance, which can be measured using the logging of the system. It used to take 10 minutes to perform ETL, this should be faster while having not broken the system.

### References:
* N/A

### Test Approach:
* running after CAMS update

### Notes from 28/05
* running after CAMS update (00:02:17.985)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/a5fcc697-e2e2-4ad1-9ae9-1f54b116af13)
* running _again_ after CAMS update (before next) (Result: 00:00:46.294)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/fa26689a-0b23-4e4e-91ee-df80da696e7f)
* And again... (Result: 00:00:46.25)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/2e7686f0-13c5-4567-b146-3c9fa3dcb239)

* Delete database data & re-run (Result: 00:00:55.586)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/326014d5-3455-490c-9d5f-64c8f189e5ca)

* Delete grib files and re-run (Result: 00:01:24:509)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/84da2f3a-99ad-4475-8947-839ed98b04e3)

* Delete grib files & database data and re-run (Result: 00:02:03.754)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/89833d55-caae-41e5-b1b6-fe2f3a131784)

* Re-run forecast (Result: 00:00:46.201)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/71c8f126-9203-4d83-8bd5-b1d617e31115)

* Delete grib files and re-run (Result: 00:02:05.325)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/af9bd65a-5ead-4864-99e6-890b6bc5cee5)

* Delete grib files & database data and re-run (Result: 00:02:04.835)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/5e7400cb-6714-4b79-80e1-b1d4ef7321c8)

* Delete database data & re-run (Result: 00:00:59.114)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/69ab2c4e-0789-42a8-9b73-06283838d366)

* Delete grib files and re-run (Result: 00:01:32.182)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/2c8ce512-06a6-4134-b323-f3fd81d3cbee)



### Conclusion
| Version                                                                | Time                |
|------------------------------------------------------------------------|---------------------|
| Initial run after new model base date                                  | circa 2:17          | 
| subsequent runs with existing gribs and database data                  | circa 46s           |
| running the process using the same grib files, but deleting the db     | circa 55-60s        |
| running the process using the same db data but deleting the grib files | circa 1:24 - 2:05 * | 
| running the process after deleting db data and grib files              | circa 2:04          |


(*however 2 of 3 test runs were in range of 1:24 - 1:32, possible human error in outlier?)

### Notes from 04/06
* running after CAMS update (00:01:14.499)
* re-running (00:00:18:956)
* re-running (00:00:19:893)
* Delete database data & re-run (00:00:37.895)
* Delete database data & re-run (00:00:32.17)
* Delete grib files & database data & re-run (00:01:16.459)
* Delete grib files & database data & re-run (00:00:58.869)
* Delete grib files & re-run (00:00:55.886)
* Delete grib files & re-run (00:00:36.212)


| Version                                                                | Time                |
|------------------------------------------------------------------------|---------------------|
| Initial run after new model base date                                  | circa 1:14          | 
| Subsequent runs with existing gribs and database data                  | 19 - 20s            |
| Delete only database data & re-run                                     | 32 - 37s            |
| Delete only grib files    & re-run                                     | 36 - 55s            | 
| running the process after deleting db data and grib files              | 58s - 1:16          |