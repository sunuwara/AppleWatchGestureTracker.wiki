Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

[Example Final Report](https://drive.google.com/file/d/0B6YIADNjhPsxc05GenE2SU9TNlk/view)

## Abstract:

Our Apple Watch app, DecontaminAide is designed to assist the user in monitoring everyday actions that could increase their risk of getting Covid-19. Utilizing the features and capabilities of the Apple Watch, we designed a program to use machine learning model to tell the user the number of times the user touches their face throughout the day. We also use another machine learning model to stream audio and detect if the user is coughing or sneezing when their face is touched. On top of that, we use the users location to notify them when they are leaving their home to mask up, and use the app. The overall goal is to increase awareness of bad habits done everyday and reduce the risk of getting Covid-19.

## Introduction:

To start using DecontaminAide, the user must open the application on the Apple Watch. This application has no iPhone companion app and runs standalone on the Apple Watch itself. Once the app is opened, the user must start a tracking session that will activate the motion sensors inside of the Apple Watch (Figure 2). The user can then go about their day as normal while wearing the watch. Throughout the day, the watch will be continuously running, passing data from the sensors to the machine learning model which is discussed in detail later on in the report. When a face touch is detected by the model, it adds a counter to the face touch counter and enables the microphone. We will note that no recordings will be taken and this setting can be turned off for privacy reasons if necessary. The microphone will start to listen for certain sounds and have it run against the sound analysis model which tries to determine if the sound is a cough, sneeze, scratching the head or just background noise. If any of those sounds are detected, the model will notify the application that the user may have just coughed or sneezed into their hand. Trying to bring awareness and limit these actions with their hands is ultimately what the goal of DecontaminAide is. 

The entire flow of the application is shown below in Figure 1.

## TODO: DecontaminAide:

This section will contain the bulk of your report. The body of the report should have subsections detailing each major component of your system. Use drawings and illustrations where appropriate to improve the readability of your report.  You will likely be utilizing some of the material from your feasibility study in this final report, though you may need to revise it to reflect the actual implementation.  Your report body should also discuss non-functional requirements such as performance, security, etc. If a deployment involving actual users was achieved, you will want to include details on that (e.g. analytics gathered, user response). Be sure to highlight your two areas of technical growth.

### Frameworks

### Face Touch Machine Learning Model

### Sound Analysis Machine Learning Model

When a face touch is detected, the application turns on the microphone and starts collecting an ongoing stream of audio for a few seconds. The audio is then run against a Sound Analysis machine learning model. The goal of this is to attempt to detect if the user is forming bad habits such as coughing/sneezing into their hands, biting nails, etc.. By using CreateML, we created a model that used over 50 sound samples to train and analyze sound patterns of coughs and sneezes. The model returns a value of how confident it is that it has detected the sound correctly. If the confidence level is above a certain threshold, it is counted as a cough and will add one to the cough counter inside the code. Unfortunately, we were unable to display these statistics but it is something that could be implemented in the future. In Figure __ below, you can see there are 51 items separated into 4 different classes. The classes were coughing, sneezing, scratching, and background. Background is a combination of noise ranging from a busy street corner, to small coffee shop ambience. Figure __ shows the training accuracy that the model felt it had when trying to distinguish between the different sounds.

### Location Tracking
When the user installs the application for the first time, it will request the user to give permission to track the location. The user will have three options to chose from. They are allowed once, allow while using the app, and don’t allow. If the user chose to allow once then the user will be asked again the next time when using the application. After the user selects the option, the program will take the user’s coordinates and save it as a home address. The program will store the coordinates in the user default. The program will keep tracking the user’s location as well as calculating the distance between the user’s current location and saved location while running the application. If the user is more than 50 meters away from the home location then it means the user is leaving home. The program will use that information to remind users to wear a mask. 

### Notifications
Based on location tracking, we intended to have the application push notifications to remind the user to open the application. Using geo-fencing the user could choose certain places they want to be reminded, such as home, work, stores, etc...  Unfortunately, due to limitations of having an apple watch application without a companion app, this could not be implemented. 

## TODO: Code Repository Organization

## TODO: Research

## TODO: Areas of Technical Growth

#### Mitchell

Throughout this project, I grew a lot in the aspect of machine learning. Before this project, I had no experience with any type of machine learning and thought it was something that was extremely complex and difficult to implement. I have since gained the understanding of working with CreateML and CoreML and will be able to use that knowledge in future projects. Not only using the machine learning for detecting face touches but also sound was something I didn't even know I would be getting into. 

Through reading a lot of official Apple documentation, I have learned more about the apple watch framework and how certain applications work on a watch. I also now understand how many restrictions Apple puts on developers for creating apple watch applications. I certainly did not realize that it was so limited. Venturing through this documentation was a great learning experience to get better at diving deep into official documentation, rather than what some other people have posted about it. 

I have also improved my knowledge of Xcode and the Swift programming language overall.

#### Jessica
At the start of this project, I thought the hardest aspect would be adapting to the swift language and the IOS environment. I was wrong. While my education has prepared me for easily learning new programming languages, I was not prepared for the constant trajectory changes of a research project. I learned that things rarely go as planned and that learning to quickly adapt is crucial.
 I am glad to have gotten professional zoom meeting experience. Learning how to navigate the digital world for work/education. 

#### Aron

#### Karan
Before this project, I had no prior experience in swift development. When I was selected for this project, I was nervous because I had no idea what to do. But while working on this project I started to learning swift development and using Apple development tools. I have learned more about the apple framework. Through reading a lot of apple documents, I was able to understand the framework features and able to implement them in the project. There were many outdated documents because apple keeps changing them. Also, there are limited features available in the apple watch than an iPhone, which made it harder for us to build a few features in the application. This made me read more available documents that are related to the feature that I was working on. It was a great learning experience while working on this application.

## TODO: Software Engineering Code of Ethics and Professional Practice:

Reflect on the 8 principles that you identified in the prospectus. For each such item, state it and then give a brief and clear comment on how your team addressed that item, or how that item influenced the team during the development of the project.

#### 1.01. Accept full responsibility for their own work.

_We had clear guidelines on what needed to be done and by who throughout the whole project. Everyone knew what work they needed to complete and did the best they could. In the case that someone needed help was unable to get their part done, they informed the rest of the group._

#### 1.06. Be fair and avoid deception in all statements, particularly public ones, concerning software or related documents, methods and tools.

_Complete_

#### 2.05. Keep private any confidential information gained in their professional work, where such confidentiality is consistent with the public interest and consistent with the law.

_Complete_

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

_Complete_

#### 3.08. Ensure that specifications for software on which they work have been well documented, satisfy the users’ requirements and have the appropriate approvals.

_Complete_

#### 3.09. Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.

_Complete_

#### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

_Complete_

#### 7.03. Credit fully the work of others and refrain from taking undue credit.

_Complete_

#### 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

_Complete_

## TODO: Teamwork Reflections:

Reflect on your experiences working on a team. How have you grown as professionals in your ability to work on a team? This section may have individual subsections for each team member.

#### Mitchell

Our team had weekly meetings with our sponsor to demonstrate and seek guidance on this project. These team meetings were crucial in keeping us on track and making sure we were implementing features that P&G was interested in seeing. Our team worked very well together by staying in constant communication with each other on Discord. If anyone had a question, we always went to Discord and either answered it on the spot or hopped in a quick call. This project really helped all of us develop teamwork skills on a large project. Being able to count on other team members was essential to making sure we were never overloaded with work to do, while also getting a lot done. Our capstone project was successful due to our communication efforts and organization we maintained throughout the project. 

#### Jessica

#### Aron

#### Karan
We had a weekly meeting with our sponsor where all team members share their progress and what they are working on that week. We had to give updates on all the tasks that we planned to work on. If we had any issue, we used to share with the sponsor. This was a great experience for all of us because it is a similar experience to the real world where all team members give updates to their leaders. Our team uses discord to communicate with each other. There was not any communication issue on the team. We all responded on time and worked on the task that we took responsibility for. This team worked very well on completing the task on time.

## TODO: Conclusions:

State here an objective assessment of lessons learned, major difficulties encountered, things you wish you had done differently, and any opportunities you see for further work to enhance and/or extend your system. What specific knowledge and/or disciplines/methodologies, etc. were key to the team’s success? E.g., scrums, project management software, frequency of meetings, a shared vision, version control, etc. What do you wish you would have known (either technical or soft skills) before tackling a project of this size and scope? In other words, how could the CS curriculum better prepare you for the capstone? What should you have pad more attention to?