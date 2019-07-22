# Introduction
Voice Controlled Accessibility and Testing(VCAT) tool is primarily aimed to help users to perform the following two tasks:
1. Webpage navigation by giving voice commands.
2. Automatically generate Java-Selenium testcases.

VCAT is a chrome browser extension that runs on the browser. The tool waits for the users to speak into the microphone and provide instructions and tries to execute the command on the webpage that is currently open. The following are the requirements for VCAT to work currently:
1. Once instance of VCAT options page must be open at all the times.
2. A working microphone is connected to the computer.

When VCAT tool is installed for the first time, the browser requests permission for access for Microphone access. The user must click allow to let the tool get access to the microphone.
The tool executes the commands that are given by the user on the currently active tab.

## List of commands available on the VCAT tool
The VCAT tool expects users to speak the command in a specific syntax as explained below:

1. Scrolling on the webpage:

   i. Scroll Page Up: Used to scroll the web page up by one screen.

   ii. Scroll Page Down: Used to scroll the web page down by one screen.

   iii. Scroll Page to Top: Used to scroll the web page to the top end.

   iv. Scroll Page to End:  Used to scroll the web page to the bottom end.

2. Generate Selenium Test case:
Selenium test case will be generated with the sequence of commands instructing the VCAT as follows:

   i. Generate Test Case: This will turn on the test case generation mode of the tool. All of the successful voice commands will be recorded to be used in the test case generation.

   ii. Complete Test Case: This will turn off the test case generation mode of the tool. In this mode the VCAT tool will continue to accept voice commands and try to execute it on the web page but does not record any steps. The Commands that have been recorded until then will be submitted to the VCAT service via an AJAX call. Once the VCAT service generates the test case and responds back to the VCAT tool, the generated source code is displayed on the browser on the overlay message dialog.

3. Close Message: Used to close the message dialog overlay from the Step 2.ii

4. Select Command: The select command is used to highlight a specific element on the web page. There are two types of possible select operation on the web page:

   i. Select all <Type>: This is used to select all of the elements on the webpage of a particular type. The following types of elements are recognized by VCAT:

   a. **Link** : Link

   b. **Text box** : Text box

   c. **Button** : Button

   d. **Check box** : Check box

   e. **Combo box** : Combo box

   f. **Select** : Select

Example usage: Select all Link, Select all button, Select all text box

   ii. Select number *number: Once the elements have been numbered in the Step 4.a, this command is used to pick a particular element on which the user wants to trigger further action. Example: Select number 1

5. Deselect: Can be used to de-select all the selected elements on the page. 

6. Click on number <number>: The command is used along with the select all command. Used to issue a click command to any selected element on the webpage. Example: Click on number 5

7. Click on <label>: Used to click a element that can be identified by an associated label on the webpage. Labels described by the aria tags can also be used in this command. Example : Click on home.

8. Enter value hash <keyname>: Used to set the value of the selected text box to the value of the key configured in the VCAT configuration page. If the given key in the command is not found in the configuration the command is ignored.
Example:

   a. Select all text box.

   b. Select number 5

   c. Enter value hash username

9. Enter value <text> : Used to set the value of the selected text box to the given value.
Example:

   a. Select all text box.
   
   b. Select number 5
   
   c. Enter value “Java selenium”

10. Set <label> as <value> : Used to set the value of the element identified by the label on the webpage to the given value. Example: set search as java

11. Open new tab: Used to launch a new blank tab 

12. Open <url>: Used to launch the url provided in the command in the current tab. The url must be described with each separated qualified word in the url with a “dot”. Example: open google dot com to launch "google.com".

13. Refresh page|webpage : Used to refresh the current tab.

14. Go back: Used to trigger the even back button click on the current tab

15. Go Forward: Used to trigger the forward button on the current tab.

16. Close tab: Used to close the current tab

17. Close message: Used to close the message dialog displaying the selenium code.

## VCAT Configuration Page specific commands:

1. Add row: Used to add a new row to the auto-complete configuration table

2. Save: Used to save the changes made on the auto-complete configuration table

3. Delete row <number>: Used to delete the entry in the auto-complete configuration table identified by its row number.

4. Select key number <number>: Used to select the key of the row in the auto-complete configuration table identified by the row number.

5. Select value number <number>: Used to select the value of the row in the auto-complete configuration table identified by the row number.

6. Expand auto complete configuration: Used to expand the Autocomplete accordion tab.
 
## VCAT Trigger word:
After prolonged inactivity in VCAT, the speech recognition would go into a sleep mode. A detection of any speech would activate VCAT again into listening mode. Sometimes it was observed that the first word was missed between the activation of VCAT into the listening mode and recognition of the spoken words. Hence to ensure that the complete command is recognized a hot word “computer” is used. Hence every command in VCAT should be prefixed by the hot word “Computer”. Skipping the hot word would not stop the VCAT from recognizing or executing the recognized command but the efficiency of success is low.
 
## Auto complete configuration
In situation where certain texts have to be used in text box which are not normal english words the auto complete configuration can be used. The auto complete entries are identified by "key"-"value" pair. The key denotes the reference to the text value and the the "value" denotes its value. 

Note: The requirement for the auto complete to work the key must be a normal english word recognizable by the VCAT tool.

For example say a user has a username as "user_12name"
This is not an normal english word and it can be configured in the auto complete configuration as "username"="user_12name".
To reference this entry while filling up any form text field, the key must be referenced as **hash <key>**
Example : Set value to hash username
This command will set the selected text field value to "user_12name"

# Testing of Microphone on the computer
To ensure the microphone is working correctly on the computer please run the test on your computer as described in the following link:
* [Test microphone on Windows](https://support.microsoft.com/en-us/help/4027981/windows-10-how-to-set-up-and-test-microphones)
* [Test microphone on MAC](https://support.apple.com/guide/mac-help/control-access-to-your-microphone-on-mac-mchla1b1e1fe/mac)

# Steps to install VCAT
1. Download the VCAT extension from the following link and extract its content to a folder "VCAT"
   Link to Download VCAT : [VCAT](https://github.com/prasadkrn83/VCAT/archive/master.zip)
2. Launch chrome browser
3. Open the Extension Management page by navigating to chrome://extensions.The Extension Management page can also be opened by clicking on the Chrome menu, hovering over More Tools then selecting Extensions.
4. Enable Developer Mode by clicking the toggle switch next to Developer mode.
5. Click the LOAD UNPACKED button and select the extension directory.

# Testcases for the Study participation

a. After installing the VCAT extension restart the browser. 
b. The VCAT configuration page opens by default. Keep it opened at all time to enable VCAT to recognize and execute voice commands.
c. In the options page enter the study participation username as provided to you and click set.

## Setting Auto complete configuration.

Create an auto complete configuration entry as  "username"="_username provided to you_" 

Create an auto complete configuration entry as  "emailid"="test@gmail.com"

Create an auto complete configuration entry as  "password"="_password of your choice_" 
 


  ### Testcase 1: Registration and Login

  A simple Registration and login test case : [Testcase 1](http://www.prasadkrn.com/register.php)

   a. Open a new tab in the chrome browser.

   b. Open the registration page : "http://www.prasadkrn.com/register.php"

   Voice command sequence for registration : 

   1. Computer Generate Test case
   2. Computer Set username as hash username
   2. Computer Set email as hash email
   3. Computer Set password as hash password
   4. Computer Set repeat password as hash password
   5. Computer Click on Register
   6. Computer Complete test case

   Voice command sequence for login : 

   1. Computer generate test case
   2. Computer set username as hash username
   3. Computer set password as hash password
   4. Computer click on login
   5. Computer complete test case.

### Testcase 2: Google Search : To perform google search test case: [Google](www.google.com)

   1. Computer open new tab
   2. Computer open google dot com
   3. Computer generate test case
   4. Computer set search as Java
   5. Computer click on google search
   6. Computer complete test case.

### Testcase 3:  Amazon Shopping cart : Search for an item on amazon and add to shopping cart test case : [Amazon](www.amazon.com)

   1. Computer open new tab
   2. Computer open expedia dot com
   3. Computer generate test case
   4. Computer Select all text box
   5. Computer Select number 4
   6. Computer enter value Austin
   7. Computer Select number 5
   8. Computer enter value Dallas
   9. Computer Select number 6
   10. Computer enter value 10 August 2019
   11. Computer Select number 7
   12. Computer enter value 20 August 2019
   13. Computer select all buttons
   14. Computer click number 5
   15. Computer complete test case

### Testcase 4:  Expedia flight search : To perform a flight search at the Expedia website [Expedia](www.expedia.com)

   1. Computer open new tab
   2. Computer open amazon dot com
   3. Computer generate test case
   4. Computer set search to paint brushes
   5. Computer click on go
   6. Computer scroll down
   7. Computer select all images
   8. Computer click on number 5
   9. Computer Click on Add to cart
   10. Computer complete test case

 ### Testcase 5: University of Texas at Arlington(UTA) website Navigation  : To navigate in the UTA website : [UTA](www.uta.edu)
   1. Computer open new tab
   2. Computer open uta dot edu
   3. Computer generate test case
   4. Computer scroll to end of the page
   5. Computer click on link admissions
   6. Computer scroll to end of the page
   7. Computer click on apply today
   8. Computer complete test case
