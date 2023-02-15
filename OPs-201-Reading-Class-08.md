### Readings: System Log Analysis, Registry, Control Panel
[Windows Registry Demystified: What You Can Do With It](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)

+ Windows registry is a database; stores configuration settings
+ can edit to enable hidden features and tweak "registry hacks"
+ Windows registry is a collection of several databases.
+ system-wide registry settings that apply to all users
+  Windows user account has user-specific settings.
+ Windows 10/7 the system-wide registry settings are stored in files under 

       C:\Windows\System32\Config\ 

+ each Windows user account has its own NTUSER.dat file containing its user-specific keys in its        

        C:\Windows\Users\Name directory.
Cannot not edit directly 
+ Registry contains folder-like “keys” and “values”. 
+ Keys can contain numbers, text, or other data. + The registry is made up of multiple groups of keys and values like HKEY_CURRENT_USER and HKEY_LOCAL_MACHINE. 
+ Groups are called “hives” 
### Why you might want to edit the registry
+ Can be edited with the Registry Editor, included in Windows
+ can find registry hacks online
+ Other settings are available in Group Policy on Professional editions of Windows

+ **only change the settings you’re instructed to change**
+ **deleting or changing things-could mess up your system’s configuration—and potentially even render Windows unbootable**

### How to Edit the Registry

+ open the Registry Editor application
+  press Windows+R to open the Run dialog
+ Type “regedit” and then press Enter
+ **or** open the Start menu, type “regedit.exe” into the search box, and press then Enter.
+ agree to User Account Control Prompt
+ see registry hacks on site: https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/

[What is Event Viewer and How to Use it in Windows 10](https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/)
### Introduction - What is the Event Viewer?
+ A detailed analysis of the working of all the applications in Windows 10
+ Also provides a list of all the error events that occurred while running any application
+ Helps us to determine the root cause of all the problems

### Using Event Viewer in Windows 10
+ Type Event Viewer in the search section of your taskbar and click on the search result to launch the Event Viewer window.
+ To view different types of event logs, you will need to expand the Windows Logs tab.
+ The **Application Log** records those events that are related to the interface and other important components that are necessary for an application to run. 
+ **Security Log** is concerned with the events related to login attempts and other security features of Windows 10.
+ The **System Log** tracks those events that are related to the pre-installed programs of Windows 10.

See more on: 

 https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/

