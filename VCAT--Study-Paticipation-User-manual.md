# Testing Your Computer's Microphone
To ensure the microphone is working correctly, please run the test on your computer as described in the following link:
* [Test microphone on Windows](https://support.microsoft.com/en-us/help/4027981/windows-10-how-to-set-up-and-test-microphones)
* [Test microphone on MAC](https://support.apple.com/guide/mac-help/control-access-to-your-microphone-on-mac-mchla1b1e1fe/mac)

# Steps to install VCAT
1. Download the VCAT extension from the following link and extract its content to a folder "VCAT"
   Link to Download VCAT : [VCAT](https://github.com/prasadkrn83/VCAT/archive/master.zip)
2. Launch chrome browser.
3. Open the Extension Management page by navigating to chrome://extensions.The Extension Management page can also be opened by clicking on the Chrome menu, hovering over More Tools then selecting Extensions.
4. Enable Developer Mode by clicking the toggle switch next to Developer mode.
5. Click the LOAD UNPACKED button and select the extension directory.

# Test Cases for the Study Participation

a. After installing the VCAT extension, please restart your chrome browser. 
b. The VCAT configuration page will open by default. Keep it open at all times, to enable VCAT to recognize and execute voice commands.
c. In the options page, enter the study participation username as provided to you and click set.

# Post-Participation Survey
After you've completed the following steps and test cases, please remember to complete the [Post Participation Survey](https://uta.qualtrics.com/jfe/form/SV_2nQ2UXhYqBxCX0F)

## Setting-up the Auto Complete Configuration Section.
1. Create an auto complete configuration entry as  "username"="_username provided to you_".
2. Create an auto complete configuration entry as  "email"="test@gmail.com".
3. Create an auto complete configuration entry as  "password"="_password of your choice_".
   (Note - please do not use a personal password, since this information is stored for using VCAT to test a login page, as part of participation study.  Therefore, please use a generic, non-personal password.)  

### Test Case 1: Registration and Login
A simple Registration and login test case. The demo of the execution of this test case is available on this link: [Test case 1 demo](https://youtu.be/wqvZv4_lBfM)

   a. With the VCAT options tab open, open a new tab in the chrome browser.
   b. Open the test registration page, in the new tab: [http://www.prasadkrn.com/register.php](http://www.prasadkrn.com/register.php)

   Voice command sequence for registration : 

   1. Computer Generate Test Case
   2. Computer Set Username as Hash Username
   2. Computer Set Email as Hash Email
   3. Computer Set Password as Hash Password
   4. Computer Set Confirm Password as Hash Password
   5. Computer Click on Submit
   6. Computer Complete Test Case

   Voice command sequence for login: 

   After completing the test registration portion above, use these voice commands:

   1. Computer Generate Test Case
   2. Computer Set Username as Hash Username
   3. Computer Set Password as Hash Password
   4. Computer Click on Login
   5. Computer Complete Test Case.

### Test Case 2: Google Search 

   1. Computer Open New Tab
   2. Computer Open Google Dot Com
   3. Computer Generate Test Case
   4. Computer Set Search as Java
   5. Computer Click on Google Search
   6. Computer Complete Test Case.

### Test Case 3:  Expedia Flight Search  

   1. Computer Open New Tab
   2. Computer Open Expedia Dot Com
   3. Computer Generate Test Case
   4. Computer Select all Text Boxes
   5. Computer Select Number <#> _(Note - the # corresponding to the Origin field.) _
   6. Computer Enter Value Dallas
   7. Computer Select Number <#> _(Note - the # corresponding to the Destination field.) _
   8. Computer Enter Value New York
   9. Computer Select Number <#> _(Note - the # corresponding to the Departure date field.) _
   10. Computer Enter value 10 August 2019
   11. Computer Select number <#> _(Note - the # corresponding to the Return date field.) _
   12. Computer Enter value 20 August 2019
   13. Computer Select All Buttons
   14. Computer Click Number <#> _(Note - the # corresponding to the Flight Search button.) _
   15. Computer Complete Test Case

### Testcase 4:  Amazon Shopping Cart

   1. Computer Open New Tab
   2. Computer Open Amazon Dot Com
   3. Computer Generate Test Case
   4. Computer Set Search as Paint Brushes
   5. Computer Submit
   6. Computer Scroll Page Down
   7. Computer Select All Links
   8. Computer Click Number <#> _(Note - any # corresponding to any image of Paint Brushes) _
   9. Computer Click on Add To Cart
   10. Computer Complete Test Case

### Test Case 5: University of Texas at Arlington (UTA) Website Navigation

   1. Computer Open New Tab
   2. Computer Open UTA Dot Edu
   3. Computer Generate Test Case
   4. Computer Scroll Page to End
   5. Computer Click on Admissions
   6. Computer Scroll Page to End
   7. Computer Click on Apply Today
   8. Computer Complete Test Case

### Reminder - Please Complete the [Post Participation Survey](https://uta.qualtrics.com/jfe/form/SV_2nQ2UXhYqBxCX0F)