# Charter:
   - Charter 28: Explore singe city page graph exports to discover surprises

# Testers:
   - Benjamin Ell-Jones

# Date:
  - 16/08/2024

# Duration:
  -  45-90 mins

# Scope:
  - singe city page

# References:
  - singe city page
  - graph exports

# Test Approach:
  - Try a verity of cities and export the graphs to check if they export as we expect
# Notes:
Going through and testing may graphs in multiple cities (did not place all of what I looked at just some) this is with all default params:
![image](https://github.com/user-attachments/assets/aa1d011e-0981-4e70-af91-52b262d074f3)
This one was quite interesting as the line is quite light. Might be worth preventing such light colours as it is quite hard to see.
On the page, it's quite hard to see:
![image](https://github.com/user-attachments/assets/05b89566-b16b-4e49-8cc1-ac240244d132)

![image](https://github.com/user-attachments/assets/3e922239-e240-4d8d-a490-7a95375073ff)

![Geneva - AQI](https://github.com/user-attachments/assets/c6977761-3ae3-4638-b6a7-17c1dd1df472)

![Geneva - Sulphur Dioxide](https://github.com/user-attachments/assets/4885e310-d9a7-40f4-9bcb-040429f1bd17)

After changing forecast base date an exporting:
![Lisbon - AQI](https://github.com/user-attachments/assets/b8048370-3417-4659-b136-5623c28a642a)
![Lisbon - PM2 5](https://github.com/user-attachments/assets/22605c09-1afc-442f-83c8-bfc7d2615551)
![Lisbon - PM10](https://github.com/user-attachments/assets/1e6cf922-2d6d-46b9-834c-82a84bebec8a)
![Lisbon - Sulphur Dioxide](https://github.com/user-attachments/assets/aa6f8abc-029b-4e9d-b31e-72300dca9413)
After changing forecast window date an exporting:
![Lisbon - AQI(1)](https://github.com/user-attachments/assets/9baf4d3a-9580-48e7-a27a-ed8db5262fa1)
![Lisbon - PM2 5(1)](https://github.com/user-attachments/assets/30e668ef-159f-4603-a1b4-6863916ab1ed)
![Lisbon - PM10(1)](https://github.com/user-attachments/assets/f94dbdf3-de83-4512-b89d-3688f1b28639)
Conclusion:
Export seems to work ok. Although I did have one unrelated point, we may want to change the line colour determiner to make it so we can control exactly what colours are used as I found an example of a really light coloured line which was really hard to see.