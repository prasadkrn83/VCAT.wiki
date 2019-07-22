# Introduction
The Voice Controlled Accessibility and Testing (VCAT) tool is primarily aimed to help users perform the following tasks:

1. Navigate the web using voice commands, and
2. Automatically generate Java-Selenium test cases.

VCAT is a browser extension that runs in the chrome browser. The tool waits for the user to speak into the microphone and provide commands, and executes those commands on the currently opened web page. The following are requirements in order for VCAT to work properly:

1. A working microphone is connected to the computer.
2. After following the installation instructions below, the VCAT options page will automatically open every time the chrome browser is launched.  Note - the VCAT options tab must be kept open at all times in order for VCAT to accept and execute voice commands. In case the options page is closed, then click on the VCAT icon next to the address bar on the browser and then click on options.

When the VCAT tool is installed for the first time, the browser requests permission to access your microphone. You must click "Allow", to let the tool access your microphone.  As noted, the VCAT tool executes the commands that are given by the user on the currently active tab.

### What to do if VCAT is unresponsive or not able to recognize voice commands?
Reducing all background noise will significantly help increase the VCAT tools' voice recognition efficiency. If at any point in time VCAT becomes unresponsive, please close and relaunch the browser.

## Steps to install VCAT
1. Download the VCAT extension from the following link and extract the contents to a folder named "VCAT".
   Link to Download VCAT : [VCAT](https://github.com/prasadkrn83/VCAT/archive/master.zip)
2. Open your chrome browser.
3. Open the Extension Management page by navigating to **chrome://extensions**.  The Extension Management page can also be opened by clicking on the Chrome menu, hovering over More Tools, then selecting Extensions.
4. Next, enable Developer Mode by clicking the toggle switch next to Developer mode.
5. Click the LOAD UNPACKED button and select the VCAT extension directory, where you extracted the VCAT.zip file.  Make sure to select the VCAT directory name.

## VCAT Trigger word:
The VCAT tool requires a predefined trigger word before each voice command.  The trigger word is **Computer**.  Please use "Computer" before **each** command listed below.

## List of commands available on the VCAT tool
The VCAT tool requires users to speak commands in a specific syntax, as explained below:

1. Scrolling through the web page:

   i. **Scroll Page Up**: Used to scroll the web page up by one screen.

   ii. **Scroll Page Down**: Used to scroll the web page down by one screen.

   iii. **Scroll Page to Top**: Used to scroll the web page to the top.

   iv. **Scroll Page to End**:  Used to scroll the web page to the bottom.


3. Select Command: The select command is used to highlight a specific element on the web page. There are two types of possible select operations on the web page:

   i. Select all <Type>: This is used to select all of the elements on the web page of a particular type. The following types of elements are recognized by VCAT:

   a. **Links** : Link

   b. **Text boxes** : Text box

   c. **Buttons** : Button

   d. **Check boxes** : Check box

   e. **Combo boxes** : Combo box

Example usage: Select all Links, Select all Buttons, Select all Text Boxes

   ii. Select number <number>: Once the elements have been selected, they will be numbered. This command is used to select an element on which the user wants to trigger further action. Example: Select number 1

5. **Deselect**: Can be used to deselect all selected elements on the page. 

6. **Click on number <number>**: The command is used along with the select all command. Used to issue a click command to any selected element on the web page. Example: Click on Number 5.

7. **Click on <label>**: Used to click a element that can be identified by an associated label on the web page. Labels described by the aria tags can also be used in this command. Example : Click on Home.

8. **Enter Value <text>** : Used to set the value of the selected text box to the given value.
Example of steps to enter text into a text box:

   a. Select All Text Boxes.
   b. Select Number 5.
   c. Enter Value “Java selenium”.

9. **Enter Value Hash <keyname>**: Used to set the value of the currently selected text box, to the value of the key defined in the VCAT configuration page. If the given key in the command is not found in the configuration page, then the command is ignored.

Example of steps to use Hash Values:

   a. Select All Text Boxes.
   b. Select Number 5.
   c. Enter Value Hash UserName
      (note - in this example, UserName was predefined as a key-value pair in the configurations page.)



10. Set <label> as <value> : Used to set the value of the element identified by the label on the webpage to the given value. Example: set search as java

11. Open new tab: Used to launch a new blank tab 

12. Open <url>: Used to launch the url provided in the command in the current tab. The url must be described with each separated qualified word in the url with a “dot”. Example: open google dot com to launch "google.com".

13. Refresh page|webpage : Used to refresh the current tab.

14. Go back: Used to trigger the even back button click on the current tab

15. Go Forward: Used to trigger the forward button on the current tab.

16. Close tab: Used to close the current tab

17. Generate Selenium Test case:
Selenium test case will be generated with the sequence of commands instructing the VCAT as follows:

   i. Generate Test Case: This will turn on the test case generation mode of the tool. All of the successful voice commands will be recorded to be used in the test case generation.

   ii. Complete Test Case: This will turn off the test case generation mode of the tool. In this mode the VCAT tool will continue to accept voice commands and try to execute it on the web page but does not record any steps. The Commands that have been recorded until then will be submitted to the VCAT service via an AJAX call. Once the VCAT service generates the test case and responds back to the VCAT tool, the generated source code is displayed on the browser on the overlay message dialog.

3. Close Message: Used to close the message dialog overlay from the Step 2.ii

## VCAT Configuration Page specific commands:

1. Add row: Used to add a new row to the auto-complete configuration table

2. Save: Used to save the changes made on the auto-complete configuration table

3. Delete row <number>: Used to delete the entry in the auto-complete configuration table identified by its row number.

4. Select key number <number>: Used to select the key of the row in the auto-complete configuration table identified by the row number.

5. Select value number <number>: Used to select the value of the row in the auto-complete configuration table identified by the row number.

6. Expand auto complete configuration: Used to expand the Autocomplete accordion tab.
 

 
## Auto complete configuration
In situation where certain texts have to be used in text box which are not normal english words the auto complete configuration can be used. The auto complete entries are identified by "key"-"value" pair. The key denotes the reference to the text value and the the "value" denotes its value. 

Note: The requirement for the auto complete to work the key must be a normal english word recognizable by the VCAT tool.

For example say a user has a username as "user_12name"
This is not an normal english word and it can be configured in the auto complete configuration as "username"="user_12name".
To reference this entry while filling up any form text field, the key must be referenced as **hash <key>**
Example : Set value to hash username
This command will set the selected text field value to "user_12name"
