# Charter:
   - Verify that despite screen size, user is able to scroll each element into view

# Testers:
   - Benjamin Ell-Jones

# Date:
  - 25/07/2024

# Duration:
  -  45 mins

# Scope:
  -  City page UI/ AQI and Pollutant graphs/charts

# References:
  - E-charts

# Test Approach:

  - Explore the Single City page, check that the graphs are viewable in multiple screen sizes.

# Notes:
# PC monitors
Using Firefox's device emulator, I created a custom pc monitor device and have tested the most common resolutions:
## 1. 1920×1080 - works fine
![image](https://github.com/user-attachments/assets/bcd4c6d2-2d7d-4b5d-adbd-e9ca2845e0b4)
Bar is not present as expected
## 2. 1366×768
![image](https://github.com/user-attachments/assets/1f5242fb-38fe-4e4a-b3b6-634d7a287253)
Bar is present and works
## 3. 1280×1024
![image](https://github.com/user-attachments/assets/dce04685-aeea-40ee-8742-78d05edec542)
Bar is present and works
## 4. 1440×900
![image](https://github.com/user-attachments/assets/811b4e53-7c8a-43ea-89bd-22d1e6b98723)
Bar is present and works
## 5. 1600×900
![image](https://github.com/user-attachments/assets/0b5381c0-4f6a-4ef9-964b-eac9b339491b)
Bar is present and works
## 6. 1680×1050
![image](https://github.com/user-attachments/assets/a3926090-dad5-42c2-843f-2b4d6d387fc2)
Bar is present and works
## 7. 1280×800
![image](https://github.com/user-attachments/assets/9298830c-c4ea-4913-b8bf-2e413d36d74f)
Bar is present and works
## 8. 1024×768
![image](https://github.com/user-attachments/assets/2ef654f8-ffc7-4f6e-b749-98d9d543c1bb)

## 9. 2560×1440 (QHD)
![image](https://github.com/user-attachments/assets/2c5057fd-2429-4655-93ce-99f7bca57f6c)
**Might be worth centring the graphs** 
## 10. 3840×2160 (4K UHD)
![image](https://github.com/user-attachments/assets/05b98e9a-737f-46fa-b496-d9af6a75810c)
**Might be worth centring the graphs**
# Laptop monitors:
## Laptop with HiDPI screen
![image](https://github.com/user-attachments/assets/c84f6d18-9d55-4a29-9074-144f49c63c5d)
Seems to function fine
## Laptop with MDPI screen
![image](https://github.com/user-attachments/assets/8bf67b74-cdab-4636-bcfa-0ba71e62892c)
## Laptop with touch screen
![image](https://github.com/user-attachments/assets/a39b83a1-6f51-4528-bca5-18c4561bcc14)
The scroll bar was hard to select, but that could just be because the simulated touch is poor
# Screen shap tests:
![image](https://github.com/user-attachments/assets/c76585cf-4779-4fce-a9ac-6145388e8393)
![image](https://github.com/user-attachments/assets/096cd1c7-5a68-495b-8840-c910daefa41e)

Tested all on Firefox
# Conclusion
Tested multiple resolutions, it might be worth sorting the centring on the greater resolutions like, 2560×1440 and 3840×2160. The scroll bar however seems to function fine.
