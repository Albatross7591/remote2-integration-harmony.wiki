

Installation docker container:
I have a Synology NAS, so I will describe the installation on a Synology. Hopefully this will also detailed enough for users with other devices.

![Select properties](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step%201%20folder.png)


Step 1 Create a folder to store config settings and app

Step 2 install Container manager on NAS

Step 3 setup container manager (I am not sure if this is needed, but to be complete I added this step

Step 4 search and download docker image

Step 5 start docker image

Step 6 config mapping (under advanced settings): select te folder you created in step 1

Step 7 add environment variables (still under advanced settings)

Step 8 config network settings: select host (still under advanced settings). Very important (bridged will not work). After selecting host finish steps. Container will start (after a 1 minute the integration should be discoverable on the Remote 2)
