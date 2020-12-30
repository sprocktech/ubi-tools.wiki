### Required Steps
* Open **_Network and Sharing Center_**, from the run box: `control /name Microsoft.NetworkAndSharingCenter`
* Click **_Set up a new connection or network_**
* Choose **_Connect to a workplace_**
* If prompted to use a connection you already have, choose **_No, create a new connection_**
* Choose **_Use my Internet connection (VPN)_**
* Enter the IP address or hostname in the **_Internet address_** field
* Enter a description in **_Destination name_**
* After the new connection set up window closes, click on **_Change adapter settings_**
* Right-click the new VPN connection and click on **_Properties_**
* On the Security tab, choose the **_L2TP/IPSec_** option for _Type of VPN_
* Click the **_Advanced settings_** button
* Select **_Use preshared key for authentication_** and enter the PSK then click OK
* Back on the Security tab, select **_Allow these protocols_** and then checkmark the **_MS-CHAP v2_** option

### Optional Steps for Split Tunnel
* Continuing from the steps above, go to the Networking tab and double-click the **_Internet Protocol Version 4_** item
* Click the **_Advanced_** button
* Uncheck **_Use default gateway on remote network_**
* On the DNS tab, enter the **_DNS suffix for this connection_** then click OK
* Click OK two more times to save and close the new VPN connection
* Open a PowerShell window and assign a route to the VPN connection for the remote network, example: `Add-VpnConnectionRoute -ConnectionName "VPN Connection" -DestinationPrefix "10.10.0.0/16" -PassThru`

### Fix for UDP Encapsulation Issues
`REG ADD HKLM\SYSTEM\CurrentControlSet\Services\PolicyAgent /v AssumeUDPEncapsulationContextOnSendRule /t REG_DWORD /d 0x2 /f`