## Reviewing Site Survey for post deployment/troubleshooting.
0. Finish Site Survey
1. Go to [Link Live AirMapper](https://www.link-live.com/airmapper/647f4681156927004bd38e90)
2. Select Wi-Fi Site Survey.\
![Imgur](https://i.imgur.com/aZVVsUs.png)
3. At the bottom left set the dBm -60
4. At the top left select Filters
5. Select the SSID drop down and uncheck all SSIDs that are not used by the dealership
6. Any areas of the dealership map that don't show as green or blue lack the needed signal strength required\
**Dealership IT should be advised of areas needing improvement either with AP movement or power changes**
7. Back out of the heat map and select Analysis\
![Imgur](https://i.imgur.com/aZVVsUs.png)
8. On the left select SSIDs\
![Imgur](https://i.imgur.com/ObkM88B.png)
9. Find the SSID being worked on and compare its Type, Securities, and Signal\
**Reynolds looks for signal no lower than -60 dbm for service touch and -76 for normal use**

[Back to Site Survey ](https://github.com/bigj19995/ReyReyRepo/wiki/Performing-Site-Survey)
## Sending files to customers or CSEs
In the Results, Files, Analysis, & AirMapper pages an Add to Album button is present.\
 ![Image](https://i.imgur.com/gKY454T.png)\
This option lets us put collections of data together to share with customers or other Reynolds employees.\
After an album is put together we can go to Share Albums and create a temporary read only link that provides viewing access to the data.\
![Image](https://i.imgur.com/yzCpxee.png) ![Image](https://i.imgur.com/WDVuiC1.png)
 \
After creation the link can be shared by the best means of the receiver and data can be viewed with or without Reynolds assistance.

## Making PDF reports.
1. In both AirMapper and Analysis views of the current filters can be made by expanding the purple button at the bottom right and selecting "Create View"\
**Views make up the page of generated reports**\
![Imgur](https://i.imgur.com/8InVEAS.png)
2. When creating reports for more than one SSID remove the text from the Description box for all but the last SSID of the View.
3. Create the following views in Wi-Fi Survey:
<br/> 

**View Set 1:**
* Map Type: Signal(dbm) .
* SSID: one view per SSID on our APs
* Name: {SSID} Signal Map
* Description: Default
<br/> <br/>

**View Set 2:**
* Map Type: Adjacent Channel Interference 
* SSID: one view per SSID on our APs
* Name: {SSID} Adjacent Channel Map
* Description: Default
<br/> <br/>

**View Set 3:**
* Map Type: Co-Channel Interference
* SSID: one view per SSID on our APs 
* Name: {SSID} Co-Channel Map
* Description: Default
<br/> <br/>

**View Set 4:**
* Map Type: AP Radio coverage
* SSID: one view per SSID on our APs
* Threshold: -72 dBm
* Name: {SSID} AP Coverage Map
* Description: Default
<br/> <br/>

**View Set 5 (for Service Touch customers):**
* Map Type: Signal (dBm)
* SSID: SSID used by service touch tablets
* Band: 2.4 GHz
* Filter to -60
* Name: Service Touch 2.4 GHz Coverage Map
* Description: Signal heatmap show RF strength and coverage of the survey area. Wireless clients must receive adequate signal levels from its Access Point to insure Service Touch will function without issue. The acceptable signal set for
Reynolds service touch is -60 dBm to 0 dBm. Areas marked with color in the survey have passed this evaluation.
<br/> <br/>

**View Set 6 (for Service Touch customers):**
* Map Type: Signal (dBm)
* SSID: SSID used by service touch tablets
* Band : 5 GHz
* Filter to -60
* Name: Service Touch 5 GHz Coverage Map
* Description: Signal heatmap show RF strength and coverage of the survey area. Wireless clients must receive adequate signal levels from its Access Point to insure Service Touch will function without issue. The acceptable signal set for
Reynolds service touch is -60 dBm to 0 dBm. Areas marked with color in the survey have passed this evaluation.

4. Generate a report for Reynolds documentation\customer IT by expanding the purple button at the bottom right and selecting Generate Report.
5. Uncheck current view and order the views by type.
6. Go to the File tab and export/download the report made after generation is completed.
7. After download safe to the Network Design folder (keeping no more than the 2 most recent files) and send the PDF to the needed parties.
