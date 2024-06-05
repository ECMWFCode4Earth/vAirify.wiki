### Charter:
* Explore the in situ database in conjunction with Postman to discover if the correct data is being filtered based on units

### Testers:
* Mike Walker-Rose
### Date:
* 5/06/24
### Duration:
* 45 - 90 mins
### Scope:
* This charter is focused on verifying that OpenAQ data containing units ppm is filtered out, while ugm3 is retained
### References:
* In situ qa database
* Postman GET request mimicking request in in situ script
### Test Approach:
* Establish the state of the database
* Run the in situ script
* Simultaneously make the request in Postman
* Explore the changed data in db vs Postman response
### Notes
* 
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/1ad4141f-4858-40c5-9a07-18c454a7dcbe)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/d3bec50f-cfd1-4091-ade7-a1a202825c56)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/24d62185-cf17-4fac-8629-0317fa8c9042)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/08226144-b219-41d7-98f0-81a620407b95)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/b309a8b9-9886-4169-b4c4-e60db128f39b)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/90d43116-5c88-4b14-8890-10921962a83c)

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/c55ad1fa-8a8d-43d6-b484-50f059d608c1)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/8165b98f-8c99-4000-bd3d-9d846acbcf3a)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/be0db451-5634-4713-8c6e-e9586d595700)
![image](https://github.com/ECMWFCode4Earth/vAirify/assets/110834691/baf114be-9e6c-42a3-9894-a6affd4d572b)

### Conclusion
* PPM data is being filtered out
