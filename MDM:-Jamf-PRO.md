[Follow Jamf's instructions](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/Scripts.html) to upload the Patch_Helper.sh script.

It is recommended to test the script before using the variable 4 `debugMode` to set the value to `true`.


![Bildschirmfoto 2023-07-24 um 15 35 40](https://github.com/avogel-mac/Patch-Helper/assets/55537498/e75b712d-4dbb-477b-935f-858d3704b22a)

In dem Skript sind in vielen der Variablen Standardwerte gesetzt. 

- Variable 4  = `debugMode` _true(default) | false)_ If the value is false, no policies are executed, only those that are pending for the device are displayed.

- Variable 5  = `BannerImage` _Image displayed above_ a default, is defined in the script.

- Variable 6  = `InfoboxIcon` _Image displayed on the left side and as overlay icon is_ a default, defined in the script.

- Variable 7  = `StartInterval` _3600 (default) Value in seconds_ How often the script should restart.. 

- Variable 8  = `UpdateDeferral_Value` _4 (default)_ How many times the user may move the message until this is forced. 

- Variable 9  = `TimePromtUser` _300 (default) Value in seconds_ How long the script waits for the user's feedback..

- Variable 10 = `jamfpro_url` _URL to your Jamf Pro https://yoururl.jamfcloud.com_

- Variable 11 = `encodedCredentials` _Credentials in BASE64 Encrypted_ 

