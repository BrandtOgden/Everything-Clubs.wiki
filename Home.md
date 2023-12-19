# Welcome to the EverythingClubs wiki!
## What is EverythingClubs

EverythingClubs is a versatile and dynamic application which assists administrators of clubs and groups to more efficiently manage their organization. Fields of management vary from financial capabilities to Calendar event planning, ensuring the seamless operation of one’s club that EverythingClubs strives to help achieve.  Along with the forum feature as well as the direct messaging features, EverythingClubs aims to create an environment of healthy communication between group members, organized finances, and a communal calendar to ensure everyone is in the loop!

## Full-Stack Diagram
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/FullStackDiagram.png)

## Database Schema
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/DBSchema.png)

## App Screens and Descriptions of Blocks

### Login Screen
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Login1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Login2.png)

In the screenshot above we have two functions.
Signup Function: The signup function takes the information the user inputs and inputs it into Firebase's signup function provided by Thunkable. If the user wants to save their user information to their device, it will be stored on a variable email and variable password.
Signin Function: The signin function takes the user input information and sends that to Firebase to authenticate the user. If there's an error like an incorrect password or email, the error will be shown in the error label.  If the user’s sign in is successful, they will be navigated to the Landing Page showing their list of Clubs of which they are members.


### Landing Page
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Landing1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Landing2.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Landing3.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Landing4.png)

Once navigated to the Landing Page, the user will be prompted to either join or create a club. Their selection of “Join” or “Create” will navigate them to each option’s respective page, the “Join Clubs” or “Create Clubs” page.
If the user is already in one or more clubs, those clubs will be aptly shown, and if a club is selected, the user will be brought to the Individual club page.  The app variable “counter” perpetuates the 5 club limit for each User.  When a club is joined, the user is assigned a unique ID number under the variable “UserID”, which is stored within the respective club.


### Join Club
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Join1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Join2.png)

The user is prompted to enter the ID which was sent to their email through the invitation of a member of a pre-existing club, which will allow the user to enter the club.  If the user is already a member of the club, the user will be shown “You are already in this club”.  If the integration of the user into the club is successful, their UserID is added to the club, and the User is navigated to the Individual Club Page.


### Create Club
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Create1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Create2.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Create3.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/Create4.png)

If the user presses the “Cancel”, they will be returned to the Landing Page.  If the user enters the name of their new club, they will be navigated to the “Description” subpage, with three options: “Next”, “Cancel”, “Previous”.  Cancel will deliver the user to the Landing Page, Previous to the original “Join Clubs” page, and if a description is provided, “Next” will deliver the user to the invite page, wherein they will be prompted to invite another user to be the first club member.  


### Individual Club Page
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub2.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub3.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub4.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub5.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub6.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/IndivClub7.png)

The initial block of code determines the User Interface by the status of the User within the club (i.e. Owner, Executive, Member).  The user will also be presented with a settings capability based on the same status, seeing the appropriate button for their rank in the Club (established as OwnerSettingsGroup, ExecSettingsGroup, and MemberSettingsGroup respectively).  The Confirm Settings function operates on a numerical system of 0-9, with 0 canceling the editing, 1 allowing the member to leave the Club, 2 allows a executive or owner to change the name of the club, 3 allows for a change of the Club description, 4 allows for a change of profile, 5 removes members, 6 promotes members, 7 demotes members, 8 changes owner, and 9 dissolves club (Seeing as if an owner wanted to leave, the club would be disbanded).  The Sort function ensures that the userID index remains organized, for if a member leaves the group, it leaves a gap in the index, so this function will concatenate the UserID’s higher than the gap down one index.  The following functions ensure each button passes its own value to one function which controls which settings button was pressed and therefore the action to be taken, with the confirm button ensuring the user is taking the correct action.


### List of Members
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ListMembers1.png)

This_Club is a shortcut to get the current Club, instead of having to use /ClubID.  getMaxID finds the maximum index to establish how many possible members there are to display.  LM1List handles the event of the user clicking the button and updates internal variables accordingly.  The App variables selected ID is a representation of the state of which group is being shown, so if null, the first group is being shown, if 1, the second group is shown, and when the selected ID changes, the view is updated to match the variable.  Back button function simply returns the user to the previous screen.  getMemberProperty retrieves a member property from the database.  update1 allows the most recent version of a Club to be edited with newest updates before it is displayed again.  update2 retrieves the Member object from Firebase with the UserID to get the selected property.


### Event Planner
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventPlanner1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventPlanner2.png)

The initial function ensures that when the Event Planner (EP) screen is opened, if there are no existing events, then there will be a cloud variable (NewEventID) created for a new event.  checkInputs assures that all inputs into a new event entry are valid, and if not, will void the event.  The time and location switch functions allow the user to input new values into the respective variable.  The cancel function will navigate the user to the Individual Club Page.  The create function first checks the validity of the user’s variable inputs, ensuring the inputs are existent, warning the user “Fill out all fields before continuing” if the inputs are invalid, then creates a new event with the parameters the user has selected (time & location).


### Event Viewer
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventViewer1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventViewer2.png)

The initialization of the app variables EventList sets the list as empty, prepared to receive the events from the database.  When the Event Viewer page is opened, the function retrieves all available properties from the database and displays them accordingly and in an organized manner, repeating this process until the list has iterated to 0.  The Event List’s text item’s are then set to the app variable EventList.


### Send Notification
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SendNotif1.png)

The variable membersCounter is created to index the message chain the user has created, with the Previous button indexing to the previous message, and the Next button the next message, and the Cancel button navigating to the Individual Club Page.  updateLabel ensures that the recipient of the User’s message is being presented with the most recently updated Name, retrieving the property from the database and displaying it.  The Send Button function ensures that the message input is being sent to the correct recipient, retrieving the number of the recipient from the database and matching it with the correct index by utilizing the membersCounter variable.  The final function checks the membersCounter index to establish the visibility of the Previous and Next buttons, because if the user has not yet sent a message there would be no previous or next message chain to be redirected to.


### Club-Wide Forum
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ClubForum1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ClubForum2.png)

The first function establishes the user’s view of the existing conversation between other members, retrieving the properties from the database and presenting them in a list format and displaying them using a list viewer element.  The Back button will navigate the User to the Individual Club Page.  The final function first determines whether the Users message is empty or not, and if valid, incorporates the most recent message into the cloud variable ClubForum. ClubForum is a string of text separated by the delimiter /d so all of the individual messages are separated by /d. When parsing this string all of the messages are put into a list by using this delimiter.


### Executive Forum
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ExecForum1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ExecForum2.png)

Same structure and syntax as ClubForum, though variables are specified for Executive viewing and messaging.


### Sign-Out Screen
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SignOut1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SignOut2.png)

Logs user out of Firebase and returns to Login Screen.

