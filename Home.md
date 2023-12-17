# Welcome to the EverythingClubs wiki!
## What is EverythingClubs
MindMaster supports students who cannot afford subscription based flash or students who don't have much time to make up ways to study for themselves and are always on the move. MindMaster is an app, and also web-based, that provides a free and easy way to create study sets on the go. Users can create decks that store flashcards and from these flashcards, MindMaster can quickly generate quizzes.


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



### List of Members
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ListMembers1.png)

### Event Planner
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventPlanner1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventPlanner2.png)

### Event Viewer
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventViewer1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/EventViewer2.png)

### Send Notification
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SendNotif1.png)

### Club-Wide Forum
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ClubForum1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ClubForum2.png)

### Executive Forum
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ExecForum1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/ExecForum2.png)

### Sign-Out Screen
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SignOut1.png)
![Logo](https://github.com/BrandtOgden/CSC305Team225/blob/main/src/SignOut2.png)
