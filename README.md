# GDAS_latency
The goal of this repository to evaluate the latency of GDAS files with respect to HLS (Landsat and Sentinel-2) granules 


The excel files used to generate the figures are in the below Google Drive
https://drive.google.com/drive/folders/1Q2fU7LWZ6PYD835C9vWnnolEkZXUzDmc?usp=sharing


There are two sets of notebooks in the 'notebooks' folder.
The first set of notebooks 'cmr_granule_delay_all**' does the following
1. Reads the excel file corresponding to one month, gets the minimum and maximum date and time for all the S2 granules list
2. Uses this date and time range, to obtain corresponding GDAS files from NOAA AWS bucket
3. Appends three columns at the end of the excel sheet 'granules' with information regarding the closest gdas file, it's UTC landing time in AWS bucket and the delay calculated with respect to S-2 granule 'entered' time column. 
