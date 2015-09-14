**Test Case: Open on Home Page**
<br>ID: 
TC1
<br>Associated Use Cases: 
UC1
<br>Test Case Description: 
When the application is opened on your local machine or via an AccessPoint it opens on the Home Page of the application using a macro that will set the sheet variable to the Home Page
<br>Priority: 
High
<br>Pass: 
<text colour="green">When app opened the user is welcomed on the Home Page</text>
<br>Fail:
When app opened the user lands on any screen but the Home Page

***

**Test Case: Watch Qlikview Product Tour**
<br>ID: 
TC2
<br>Associated Use Cases: 
UC2
<br>Test Case Description: 
When the user is on the home page and they click on “Watch the Product Tour” link a web browser is opened to the following link https://www.youtube.com/watch?v=sqILcEwlHSI is loaded.
<br>Priority: 
Medium
<br>Pass: 
When clicked on the link a new browser is opened loading with the correct URL provided the user is connected to the internet.
<br>Fail:
When clicked on to the link no browser is opened or the browser is opened with the incorrect, broken or old link.

***

**Test Case: Navigating Through the Sheets in the App**
<br>ID: 
TC3
<br>Associated Use Cases: 
UC3, UC4, UC5, U6, U7, U8
<br>Test Case Description: 
When the user is busy using the app and clicks on any “Next”, “Back”, or learning category button, the user is directed to the correct corresponding sheet. If this were to fail, the user would not be able to progress though the app and render the app unusable.
<br>Priority: 
High
<br>Pass: 
When a navigational button is clicked, the variable holding the current she ID is changed and the user is taken to the correct corresponding sheet.
<br>Fail:
If a navigational button is clicked and the app remains on the same sheet or the user is directed to the incorrect sheet.

***

**Test Case: Basic Selection Image change**
<br>ID: 
TC4
<br>Associated Use Cases: 
UC5
<br>Test Case Description: 
During the “Basic Selection” learning category the user will be prompt to select a value from a list box that will teach them the basic Green/White/Grey principle of Qlikview. The app will verify the user’s selection and change the change the main image on the screen to reflect the user’s selection.
<br>Priority: 
Medium
<br>Pass: 
When the user selects the advised value in the list box the image is changed to the correct image that reflects the user’s selection
<br>Fail:
If the user selects the correct value from the list box and the image either does not change, displays no image or an incorrect image. As well as if they select the wrong value from the list box and the image changes.

***

**Test Case: Using Chart Cyclic Groups**
<br>ID: 
TC5
<br>Associated Use Cases: 
UC6
<br>Test Case Description: 
During the “Charts” learning category the user will be prompt to cyclic through what is called a Cyclic group in a Qlikview chart to learn what they are and how to use them. The app will verify that the user cycles to the correct value, then a text description and button to allow the user to proceed to the next step should become visible. If this were to not work the user will not be able to proceed and render the app useless from then on.
<br>Priority: 
High
<br>Pass: 
When the cyclic group is clicked as advised to the correct group the text description and the “Next” button must be displayed.
<br>Fail:
When the cyclic group is clicked as advised to the correct group either the text description or the “Next” button are not displayed, or one of them are displayed before the correct group is selected within the cyclic group.

***

**Test Case: Displaying Different Calendar Types**
<br>ID: 
TC6
<br>Associated Use Cases: 
UC7
<br>Test Case Description: 
During the “Dates” learning category the user will be prompt to select a the Financial Calendar from the normal Julian Calendar, the dates must then change to represent a financial calendar and show the difference that different calendar types can have in Qlikview.
<br>Priority: 
High
<br>Pass: 
When the user changes the Calendar type the dates must change to the corresponding Calendar type.
<br>Fail:
When the user changes the Calendar type and the dates do not change or they display the incorrect dates for that selected Calendar type.

***

**Test Case: Bookmark Created for Collaboration**
<br>ID: 
TC7
<br>Associated Use Cases: 
UC7
<br>Test Case Description: 
During the “Collaboration” learning category the user will be prompt to create and save a bookmark in the app. The app will then check if a bookmark is created and allow the user to move on. If this were to not work the last step of the app would be unable to be completed thus being unable to complete the entire app.
<br>Priority: 
High
<br>Pass: 
When the user creates and saves a bookmark the app must verify that a bookmark is then created and the “Next” button should be displayed.
<br>Fail:
When the user creates and saves a bookmark and the app cannot tell if a bookmark has been created or it identifies a bookmark has been created when it has not yet been created.

***
