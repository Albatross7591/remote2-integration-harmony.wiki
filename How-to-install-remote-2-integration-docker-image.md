

Installation docker container:
I have a Synology NAS, so I will describe the installation on a Synology. Hopefully this will also detailed enough for users with other devices.

The docker container runs rootless (for volume mapping use a folder which is accessible for the group 'users' USER_ID 1000). The network binding for the container needs to be the host (not bridged). The container needs two environment variables: SERVICE_IP (IP of the host to bind the webservice) and SERVICE_PORT (port to be used by the binding).

A volume mapping (/app/config) is needed to store the settings file outside of the container. (The group 'users' (USER_UID 1000) must have write access to this volume!)

## Detail steps (with screenshots) to setup:

### Step 1 Create a folder
 
Create a folder to store config settings and apply security settings (make group 'users' owner of the folder)

![Select properties](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_1_folder.png)

![Set security](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_2_folder_security.png)


### Step 2 install Container manager on NAS

![Install container manager](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_3_install_container_manager.png)


### Step 3 setup container manager 

I am not sure if this is needed, but to be complete I added this step.

![Check repository](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_4_check_hubs.png)

### Step 4 search and download docker image

![Download image](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_5_search_and_download.png)

### Step 5 start docker image

A configuration wizard will start. Apply the settings as described below.

![Start image](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_6_run.png)

### Step 6 config mapping

_(under advanced settings)_

Select the folder you created in step 1.

![Volume mapping](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_7_config_mapping.png)

### Step 7 add environment variables

_(still under advanced settings)_

IP address is the IP of the host, port is a free port.

![IP settings service](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_8_config_service.png)

### Step 8 config network settings
 
_(still under advanced settings)_

Select 'host'. Very important (bridged will not work).

After selecting 'host' finish steps. Container will start (after a 1 minute the integration should be discoverable on the Remote 2)

![Network settings](https://github.com/Albatross7591/remote2-integration-harmony/blob/main/images/step_9_network.png)
