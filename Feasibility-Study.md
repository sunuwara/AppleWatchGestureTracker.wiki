### Overview

DecontaminAide is an Apple Watch application that will help users track how often they are touching their face as well other objects. The application will use different tools and frameworks to detect the movement, sound, and/or location to provide data that can be used to provide meaningful suggestions and data to users.

# Technical Content

### Languages

The development of DecontaminAide will be done on XCode and will be written in Apple's Swift programming language. We do not expect to use any other languages at this time.

### Frameworks, Libraries, APIs, SDKs

#### WatchKit Framework
We will be using the WatchKit framework for most of the work done on the watch. The WatchKit framework will allow us to use many watchOS features such as background task manager and accessing the Digital Crown. WatchKit framework also allows us to access device-specific information about the Apple Watch running our app, register remote notifications among many other features. The WatchKit framework is essential for any Apple Watch application.

#### SwiftUI
To create our user interface we will be using Apple's SwiftUI. SwiftUI is designed to build user interfaces for any Apple device. We will use its tools and APIs to create our watch app. 

#### Core Motion Framework
To get the motion data, we will be using the framework called Core Motion which is built into Swift. Core Motion reports motion- and environment-related data using onboard hardware such as accelerometers, gyroscopes, pedometer, magnetometer and barometer. We will use the Core Motion framework to get the motion data for our app.

#### Core Location Framework
If the project progresses on time we will also be using the framework called Core Location to obtain the geographic location of the user. We will use this information to send reminders to wear masks in public.

#### Sound Analysis Framework
We will be using the Sound Analysis framework to detect different sounds. We will use this information to provide suggestions to the user. For example, reminder to wash hands after coughing or set timer for when hand washing is detected.

#### MongoDB Realm iOS SDK
The MongoDB Realm iOS SDK enables client applications on the iOS, macOS, tvOS, and watchOS platforms to access data stored in local realms and interact with MongoDB Realm services. We will use the features provided by MongoDB Realm SDK to store our data into a database and also to process it.

### Code Repository Organization

Following the SCRUM project management, the code repository will be organized into a master branch, six sprint branches and a story/develop branch. Branching strategy for scrum below. Our folder structure will contain the main app, features, documentation, and test. In order to keep our code repository clean commits are made with meaningful messages and merge requests will be reviewed and approved by at least one team member in each branch.
![scrum_high_level_branching](https://www.stenusys.com/wp-content/uploads/2018/03/high-level-branching.jpg)

#### Master
The master branch will be the most stable version after each sprint. Before any code is merged into this branch, it will be reviewed and approved by Karan Tamang.

#### Sprint 1-6
We will have a branch for each sprint we are currently on. Each sprint branch will contain the latest stable version for that sprint until the sprint is done. A new sprint branch will be created before starting that sprint. This branch will be merged into the Master branch at the end of the sprint and before any code is merged into this branch, it will be reviewed and approved by at least two team members.

#### Develop
This branch will contain the currently developing version in the sprint. All local branch split will be done from this branch. Before any code is merged into this branch, it will be reviewed and approved by at least one team member.

### System Organization
When opened, DecontaminAide will start off with a welcome page and then will show statistics of how often the user touches their face, washes hands, etc. The application will then be able to run in background and continue collecting the data throughout the day and/or night. It will also provide daily as well as weekly collected data every morning and also whenever the app is opened. The user interface will be user friendly and simple to understand. Our main goal is to accurately track different gestures and help users to avoid touching their face. At this point we are not sure about the type of data we will be able to collect, but the UI will be organized to display the data in a simple but meaningful layout. The collected data will store securely and in private. We will not share user data and it will be only used to improve user experience. The application will also have settings section to adjust system settings as well as notification settings. The app will notify the user when they are touching their face, remind them to wash their hands, start timer when washing hands or give feedback according to advanced detections. Currently we do not know the type of data we are able to correctly retrieve so we don't have set system organization figure.



### Data Storage and Deployment
Our plan is to use MongoDB as our database to store that for a long period of time. We can then use that data to provide advanced statistics or make intelligent suggestions to show the user. We decided to use MongoDB because they have the Realm iOS SDK and P&G uses it for their database. Our deployment plan is not concrete right now, but our plan is to get a paid Apple Developer account through P&G and deploy our app to the app store under P&G's name.

### Non-trivial Requirement

1. Ability to detect the motion of the user when they touch their face or head throughout the day and night.
    * One solution for this is to use the Core Motion framework built into Swift to get this data, track it and keep statistics on it. We will be taking motion data, sound cues such as scratching your head or biting your nails and trying to distinguish these actions so the user can start to see a painted picture of what they do on a daily basis. This app will allow the user to look at these habits throughout the day. In order to really make a difference, we decided that we didn't only want to detect these actions, but help the user improve. We plan on using a notification system to help remind the user to wash their hands or even to stop biting their nails if the watch detects it. 

2. Displaying the data to the user
    *  For this task, we will be using SwiftUI to make a nice looking, use friendly user interface built directly into the Watch app. Using WatchKit and SwiftUI, Jessica has decided to take the lead on this task and make the data easy to look at and see where the user may really need some improvement. SwiftUI is a newer framework to creating interfaces on Swift. Released in 2019, it is a cleaner alternative to the storyboard approach previously used by Apple.

### Testing

Since we are using SCRUM, most of the testing comes at each sprint. Each member will conduct their own preliminary tests before merging to the develop branch and at least two members will review and approve before the code will get merged to the sprint branch. Karan will then be in charge of making sure the code in the master branch is bug free and ready for development before we present our sprints. He will approve the push requests to master and run it on his local machine and his own watch to ensure it is ready for delivery every sprint.

# Team Considerations

### Division of Labor

As a group we decided on splitting up tasks based on our area of expertise, but also collectively working on the coding as a whole. Mitchell is tasked with team management which entails communicating with the sponsor, making sure the group is getting issues done on time, and overall project management. Aron is tasked with as lead programmer and setting up the database as well as helping out in areas that need the most help. Karan will be focusing on testing the code at various stages of the project and making sure the code is ready to deploy at each sprint. Since Jessica has the most experience with Swift she is tasked with making the UI and the notification system when we get to that point. 

### Work Policies

As a team our work policy is to create a reliable and useful app following all the Ethical principles. Our source code repository will be used to provide a working watchOS app that will track the movement of the users hand. Using the data we would like to provide meaningful feedback and reminders to ensure the user stays healthy. For each sprint our app features and tasks will be documented in ZenHub as an issue, each of us will pull the issue we will work on for that sprint. We will also be communicating throughout each week on Slack as well as Discord, holding a meeting to discuss our tasks for the week at the beginning of the week. The testing for our app will first occur locally before merging to remote repository and also before each merge to the master branch. Karan will be in charge of approving and testing before merging to the master branch.

# Sprint Planning

### Deliverables / Milestones

#### Sprint 1
* Create a basic UI - set up the layout of the app
* Implement motion detection to retrieve some data
* Display basic motion data in real time on the UI

#### Sprint 2
* Recognize hand movement towards face
* Recognize hand movement towards objects
* Add location detection feature to send reminder to wear mask - maybe?
* Start setting up the database 

#### Sprint 3
* More advanced movement and sound recognition (ex: coughing into hand)
* Add wash hand reminder feature
* Add timer for when user is washing hands
* Distinguish nail biting
* Distinguish touching face vs touching head
* Integrate database to store user data

#### Sprint 4
* Final Testing and Bugs
* Refine all features as needed
* Gather and present data to the user
* Notifying user of bad actions taken

#### Sprint 5
* Obtain paid apple developer account
* Get uploaded to app store under P&G's name
* Documentation / Polishing

#### Sprint 6
* Presentation and project submission