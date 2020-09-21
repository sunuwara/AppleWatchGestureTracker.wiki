### Overview

FaceGuard is an Apple Watch application that will help users track how often they are touching their face as well other objects.

# Technical Content

### Languages
The development of FaceGuard will be done on XCode and will be written in Apple's Swift programming language. We do not expect to use any other languages at this time.

### Frameworks, Libraries, APIs, SDKs

#### WatchKit Framework
We will be using the WatchKit framework for most of the work done on the watch. The WatchKit framework will allow us to use many watchOS features such as background task manager and accessing the Digital Crown. WatchKit framework also allows us to access device-specific information about the Apple Watch running our app, register remote notifications among many other features. The WatchKit framework is essential for any Apple Watch application.

#### SwiftUI
To create our user interface we will be using Apple's SwiftUI. SwiftUI is designed to build user interfaces for any Apple device. We will use its tools and APIs to create our watch app. 

#### Core Motion Framework
To get the motion data, we will be using the framework called Core Motion which is built into Swift. Core Motion reports motion- and environment-related data using onboard hardware such as accelerometers, gyroscopes, pedometer, magnetometer and barometer. We will use the Core Motion framework to get the motion data for our app.

#### Core Location Framework
TODO: we need to decide whether to implement this or not?
We will be using the framework called Core Location to obtain the geographic location of the user. We will use this information to send reminders to wear masks in public.

#### Sound Analysis Framework
We will be using the Sound Analysis framework to detect different sounds. We will use this information to provide suggestions to the user. For example, reminder to wash hands after coughing or set timer for when hand washing is detected.

#### MongoDB Realm iOS SDK
The MongoDB Realm iOS SDK enables client applications on the iOS, macOS, tvOS, and watchOS platforms to access data stored in local realms and interact with MongoDB Realm services. We will use the features provided by MongoDB Realm SDK to store our data into a database and also to process it.

### Code Repository Organization
TODO: Aron
#### Branching

#### Master
The master branch will be the most stable version after each sprint. Before any code is merged into this branch, it will be reviewed and approved by Karan Tamang.

#### Develop
This branch will contain the latest stable version in the current sprint. Before any code is merged into this branch, it will be reviewed and approved by at least two team members.

#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.

#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.
#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.
#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.
#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.
#### Sprint 1
This branch will contain the version until sprint 1 is complete. This branch will be merged into the Develop branch and before any code is merged into this branch, it will be reviewed and approved by at least one team member. All local branch split will be done from this branch.

### System Organization
When opened, Face Guard will show statistics of how often the user touches their face, washes hands, ect. Our main goal is to accurately track different gestures.

### Data Storage and Deployment
We will be using MongoDB to store user data once we get to a point where we will need to store that for a long period of time. We can then use that data to provide advanced statistics or even just basic numbers to show the user.

### Non-trivial Requirement
1. Ability to detect the motion of the user when they touch their face, head throughout the day and at night.
    * One solution for this is to use the CoreMotion framework built into swift to get this data, track it and keep statistics on it. We will be taking motion data, sound que's such as scratching your head or biting your nails and trying to distinguish these actions so the user can start to see a painted picture on what they do on a daily basis. The app will allow the user to look at what they do throughout the day. In order to really make a difference, we decided that we didn't only want to detect these actions, but help the user improve. We plan on using a notification system to help remind the user to wash their hands or even to stop biting their nails if the watch detects it. 
2. Displaying the data to the user
    *  For this task, we will be using SwiftUI to make a nice looking, use friendly user interface built directly into the Watch app. Using Watchkit and SwiftUI, Jessica has decided to take the lead on this task and make the data easy to look at and see where the user may really need some improvement. SwiftUI is a newer framework to creating interfaces on Swift. Released in 2019, it is a cleaner alternative to the storyboard approach previously used by Apple.

### Testing
TODO: Describe our testing plan, will be mentioned in code repo organization. 
Since we are using SCRUM, most of the testing comes at each sprint. Our plan is to assign Karan to be in charge of making sure the code in the master branch is bug free and ready for development before we present for our sprints. Karan will approve the push requests to master and run it on his local machine and his own watch to ensure it is ready for delivery every sprint.

# Team Considerations

### Division of Labor
TODO:
* Describe the division of labor. Describe why the work is being assigned to that particular person(s). Do they have special knowledge in that area? Do they have a keen interest in that topic? 

As a group we decided on splitting up tasks based on our area of expertise, but also collectively working on the coding as a whole. Aron is tasked with setting up the database. Mitchell is tasked with team management which entails communicating with the sponsor,  making sure the group is getting issues done on time, and overall project management. Karan will be testing the code at various stages of the project and making sure the code is ready to deploy at each sprint. Jessica will be tasked with making the UI and the notification system when we get to that point. 

### Work Policies
TODO:
* Briefly describe team's work policies:
    * How will source code repository be used?
    * How/when will integration happen?
    * How will testing occur?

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