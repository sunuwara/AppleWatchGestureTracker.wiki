### Overview
TODO: add brief overview
[APPNAME] is a watchOS application that will allow users to track the daily interaction of their hands.

# Technical Content

### Languages
The development of [APPNAME] will be done on XCode and will be written in Apple's Swift programming language. We do not expect to use any other languages at this time.

### Frameworks, Libraries, APIs
We will be using the WatchKit framework for most of the work done on the watch. SwiftUI will be used for building the user interface within the watch app. To get the motion data, we will be using the framework called CoreMotion which is built into Swift.

### Code Repository Organization
TODO: Aron

### System Organization
TODO:
* What is the basic organization of the system? (Include figures showing product's software architecture)
* What protocol(s) will be used between system components? Are they standard protocols? If not, you should document them.

### Data Storage and Deployment
We will be using MongoDB to store user data once we get to a point where we will need to store that for a long period of time. We can then use that data to provide advanced statistics or even just basic numbers to show the user.

### Non-trivial Requirement
TODO:
* Each non-trivial requirement, indicate at least one possible solution.
* For non-trivial user interface, provide wireframes or storyboards.

### Testing
TODO: Describe our testing plan, will be mentioned in code repo organization. 
Karan will review and approve each push requests.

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
TODO: add in more deliverables

#### Sprint 1
* Create basic UI
* Display basic motion data in real time on the UI 

#### Sprint 2
* Recognize hand movement towards face 

#### Sprint 3
* More advanced movement and sound recognition (ex: coughing into hand)
* Distinguish touching face vs touching head
* Integrate database to store user data

#### Sprint 4
* Gather and present data to the user
* Notifying user of bad actions taken

#### Sprint 5
* Obtain paid apple developer account
* Get uploaded to app store under P&G's name

#### Sprint 6
* Presentation and project submission