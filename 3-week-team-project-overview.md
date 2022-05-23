Data set collection started

Collection method:

1. Store information on nearby Wi-Fi
2. User specified information about the location
3. Calibrate through Wi-Fi information at that location for 30 seconds
4. Information is stored in the local database on the phone

issue:

1. When positioning inside 412 and 413 and 412 and 413 mating faces (412 blackboards), and in each corridor, the results were accurate, but on the opposite side, 433, the results were inaccurate.
2. Since the wifi stored in Room 412 and 413 is far from Room 433, we decided to continue to store the new wifi.
3. However, it was found that there was a limit to adding AP to the wifi list, and it was not possible to produce accurate results because the wifi could not be added anymore

solution:

1. The source code analysis found that the Wi-Fi with the same name is deleted and newly saved before saving the nearby Wi-Fi.
2. After annotating the code in that part, the experiment confirmed that the number of stored Wi-Fi increased. In conclusion, increase the limits of the AP list.

update:

1. The MAC address and ssid of Wi-Fi are displayed on the screen where Wi-Fi is stored.