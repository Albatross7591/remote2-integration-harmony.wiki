

Install and setup Logitech Harmony Hub integration:
This guide describes the steps for setup up the Logitech Harmony Hub integration on a UC Remote 2. 

A video of the setup (with the results: [setup video](https://youtu.be/Fne3kIkJm7w) )


I have a Synology NAS, so I will describe the installation on a Synology. Hopefully this will also detailed enough for users with other devices.

### Step 1 Start adding integration
 
![Start](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step0_start.png)

### Step 2 Start discover and select integration

Press the Discover button to discover the Harmony Hub integration and select Harmony Hub when found.

![Discover](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step1_discover.png)

### Step 3 Enter Pincode

The pincode will used once to generate an API key. The API key is necessary for creating UI items.

![Pin](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step2_pin.png)

### Step 4 Select or enter Hubs
The integration will try to detect (all) your hub(s). In this step you can select one or more hubs. If a Hub is not found you can enter the IP address of a hub manually.

![Hub](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step3_select.png)

### Step 5 Profile selection
In this step you can select in which profiles a harmony page(s) must be created (for each hub a separate page will be created).

![Profile](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step4_select_profile.png)

### Step 6 Page name
You enter a name for the page (the name of the hub will be added to page name).

![Pagename](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step5_pagename.png)

### Step 7 Select entities
The integration will try to copy the activities found on a Hub. There it is necessary to copy all entities during this step.

![entities](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step6_selectall.png)

### Step 8 WAIT ... for restart of Remote 2 
 
Remote 2 will present a message you're done, but the integration will continue to configure the UI (for 30 seconds). After it is done, the remote will restart. After the restart the setup is done and you can continue.

![wait](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/setup_step7_wait.png)
