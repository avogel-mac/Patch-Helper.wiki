# Preparation

First of all, you should activate all the titles for which you want to use Patch Helper.


[Follow Jamf's instructions](https://learn.jamf.com/de-DE/bundle/jamf-pro-documentation-current/page/Patch_Reporting.html) to add more Patch Softwaretitels.

After adding the desired titles in Patch Management, you can create Smart Groups by using the values from Patch Reporting to build a group that serves as an Exclusion, for example, to determine which devices have already installed the latest version or are already advanced. 


![Bildschirmfoto 2023-07-24 um 16 11 31](https://github.com/avogel-mac/Patch-Helper/assets/55537498/cca12df3-89b2-4abd-8980-067a4ef5be5e)

After the desired smart groups have been created, you can start creating the desired policies. 


## API User and Privilege Set

When the script is executed, it first reads out the policies that are stopped on the script. See also:
[Function of the script](https://github.com/avogel-mac/Patch-Helper/wiki/About-the-script#function-of-the-script)

In order to do this, we need an API user. 
This user needs the following permissions in Jamf Pro

- Computers `read`
- Policies `read`




# Patch Policies

Create your policies as you like. To have a better overview, which policies are offered in the Self Service and which are only used to update a MacBook, I have set a category "Patch Management" in this category only the policies are executed, which are only meant for patching. However, this is not necessary and only serves for my overview. 

![Bildschirmfoto 2023-07-24 um 18 40 45](https://github.com/avogel-mac/Patch-Helper/assets/55537498/e1cb88f6-864d-4930-80e3-ac8734b09a3b)


[Follow Jamf's instructions to create Categories](https://learn.jamf.com/de-DE/bundle/jamf-pro-documentation-current/page/Categories.html)

In your policy can then be anything, how you want to update your application. This is the advantage because to update an application, you can use:

* a script to download and install an application such as the [Installomator](https://github.com/Installomator/Installomator) from - [Armin Briegel - @scriptingosx](https://github.com/scriptingosx)

* a self-made package with the [Composer](https://learn.jamf.com/de-DE/bundle/composer-user-guide-current/page/Composer_Overview.html) or a package that you have loaded in the Admin console e.g. Adobe

* or a package that must run both an application and a script.

It doesn't matter what the content of the policy is, the main thing is that you know what the policy should do at the end of the day. 

Make sure that one of your patch policies that will patch your application has its display name set correctly. This will then be displayed to the user in the Patch Helper script. 

As trigger select the "Custom" and enter the value `patch_app_updates`. You can of course use another value, but then you have to adjust it in the script.

 
![Bildschirmfoto 2023-07-24 um 18 44 10](https://github.com/avogel-mac/Patch-Helper/assets/55537498/7e5552f1-7c31-4ff5-931d-b4a70fda1f77)


If you have created your policies desired policies, it might look like this:

![Bildschirmfoto 2023-07-24 um 18 51 04](https://github.com/avogel-mac/Patch-Helper/assets/55537498/886d5e30-c883-48ad-9118-5e44ce50ead3)

As I said, it can look like this, but it doesn't have to. Of course, you can also assign the same custom trigger to the policy you use in Self Service.

