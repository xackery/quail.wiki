```
ATP_###, where ### correlates to zone_point database number
e.g. ATP_1 will correlate to zone_point number 100
or ATP_123 will correlate to zone point number 123
or ATP_001 will correlate to zone point number 1
or ATP_01 will correlate to zone point number 10

#reload zone_points to reload information in db, you need to exit zone and re-enter for it to apply

09/29/2023 DZ Update:
Can confirm ATP_10-99 work for zone point numbers 100-990 respectively.  
After reloading zone points you can simply do #shutdown then hop back in 
to get in.  And for the LOVE OF ALL THAT IS SANITY, set Max Expansion to 
-1 in MariaDB or PEQ, or you are going to have a bad time.
```