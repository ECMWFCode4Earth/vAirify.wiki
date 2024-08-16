# Charter:
   - Explore forecast window functionality to check for surprises

# Testers:
   - Benjamin Ell-Jones

# Date:
  - 16/08/2024

# Duration:
  -  45-90 mins

# Scope:
  - singe city page
  - summary page

# References:
  - singe city page
  - summary page

# Test Approach:
  - Try a verity of inputs in forecast window, to see if it fails at any point
# Notes:
Tried putting a series of different characters in the drop-down box, it just changes it back to 1 (or whichever valid number was displayed last) when you click off tested on both single and summary page just to be safe.

Also did the above and check to see if a request was sent when an invalid input was given and the OK button was clicked. No request was sent.

Sometimes doesn't send any requests at all for example when changing from 4 to 5, but this is very inconsistent for me, sometimes it works, sometimes it doesn't, this only seems to be an issue on the summary page, however. It works great on the single city page:
![image](https://github.com/user-attachments/assets/bdc72861-f65c-4cb9-8c81-e4c53bad1b49)

Also tried all these things in both the single city view and the summary view

Conclusion:
Need to make a ticket to investigate:
Sometimes doesn't send any requests at all for example when changing from 4 to 5, but this is very inconsistent for me, sometimes it works, sometimes it doesn't, this only seems to be an issue on the summary page, however. It works great on the single city page.