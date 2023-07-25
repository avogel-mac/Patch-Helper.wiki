# Goal of the script

Current patch management solutions, unfortunately, do not offer a unified approach where both scripts and packages can be used interchangeably.

* With JAMF Pro's own Patch Management, only packages can be utilized.
* When using Jamf App Catalog, the user receives individual prompts for each application to update them.
* Distributing updates through a policy results in the user either receiving separate notifications for each application or having the update distributed in the background. However, the problem here is that the user lacks information about what is happening, and if the application is closed, it is not apparent to the user whether it was closed due to the update or if it crashed.
* Distributing InHouse applications is usually not possible via either a script or Jamf App Catalog. In such cases, resorting to Jamf Pro Patch Management becomes necessary.
Unfortunately, all these options do not offer a consistent approach when patching an application.

The script "Patch Helper" is designed to inform the user about available updates for the device by displaying a message that lists the applications to be updated.


# Function of the script

As soon as the script starts, it will first check, using the API user, which policies are available for the device.
Please check what permission the API user needs. [Api User and privilege set](https://github.com/avogel-mac/Patch-Helper/wiki/Configuration-of-patch-policies#api-user-and-privilege-set) 

![Bildschirmfoto 2023-07-25 um 14 21 05](https://github.com/avogel-mac/Patch-Helper/assets/55537498/5608448f-2101-4e73-ba75-20ad1bf9d29a)

![Bildschirmfoto 2023-07-25 um 14 22 28](https://github.com/avogel-mac/Patch-Helper/assets/55537498/895c42bc-cca8-43db-aacf-c85bf1839793)


After the script has pulled the list of which policies are available for the device, it separates the policies that are available with the custom trigger `patch_app_updates` and writes the ID'S of each policy into an array. 


![Bildschirmfoto 2023-07-25 um 16 25 55](https://github.com/avogel-mac/Patch-Helper/assets/55537498/d014f7a1-67c5-4561-9ba2-8d7780b55978)

In addition, the number of times `patch_app_updates` occurs is also counted. 
If no policies with the trigger `patch_app_updates` occur, the script is terminated and the user does not notice anything. 

Otherwise it is important for the user to specify in the message whether a policy is called "1 Update" or "2 Updates".

![Bildschirmfoto 2023-07-25 um 16 35 35](https://github.com/avogel-mac/Patch-Helper/assets/55537498/5f1133e9-cefd-48bb-8dc7-8af4d3ffaac2)

Once the script starts, the script waits for the user's action whether to install it now or postpone the update. 
The script waits for a time defined by the administrator.

For information about the available variables, please see here [MDM: JAMPF PRO](https://github.com/avogel-mac/Patch-Helper/wiki/Configuration).

If no action is taken by the user within this time, the script is automatically postponed. 
If the script is postponed, a LaunchDaemon will be created that will restart the script at the interval specified by the system administrator until the user has installed the updates or the count has reached "0". 

When the LaunchDaemon is started, it executes the command `/usr/local/jamf/bin/jamf policy -event update`. 
This executes the policy that is only started by the LaunchDaemon.

So that the user is also informed how often the script is started, the variable is read and translated in the Script:


![Bildschirmfoto 2023-07-25 um 16 47 24](https://github.com/avogel-mac/Patch-Helper/assets/55537498/7ab55ecc-98ac-4cd4-a117-fec7577c1e01)

Once the user has installed the updates, the LaunchDaemon is terminated and deleted from the client. 
The user will be informed about the pending updates again when the Policy Patch Helper is started. 


No matter how many policies are executed, the inventory is always transmitted to Jamf at the end, so that the correct version of the application is displayed in Jamf and so that each policy does not transmit the inventory individually. 
If not every policy sends the inventory, the policies will be executed faster.  



# Creating the "Patch Helper" Policies

In my case, I created two policies with the same script:

- 1 . The first one, which is started regularly at the interval defined by the administrator. 
- 2 . The second, is started by the LaunchDaemon when the user has moved. 

![Bildschirmfoto 2023-07-25 um 17 06 35](https://github.com/avogel-mac/Patch-Helper/assets/55537498/ad604556-16b4-490c-98cd-9af7d8ce06e1)


The first policy is created so that it is 

- executed at the `Recurring Check-in`
- and as Execution Frequency `Once every day`

So that the user is not notified daily that there is only one update, I have set the "Client-Side Limitation" so that the policy starts only on certain days and only during working hours. 

![Bildschirmfoto 2023-07-25 um 17 16 03](https://github.com/avogel-mac/Patch-Helper/assets/55537498/1d77c99c-49a8-4de5-9721-138deee7b04f)


The second policy is set so that it is

- is triggered via the "Custom" trigger `update` 
- and the Execution Frequency is set to `Ongoing`. 


![Bildschirmfoto 2023-07-25 um 17 20 26](https://github.com/avogel-mac/Patch-Helper/assets/55537498/dc828696-c93c-45b6-aa9b-1c3ddb7ed0b9)








