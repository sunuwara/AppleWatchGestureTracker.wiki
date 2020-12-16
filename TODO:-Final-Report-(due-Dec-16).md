Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Abstract:

Our Apple Watch app, DecontaminAide is designed to assist the user in monitoring everyday actions that could increase their risk of getting Covid-19. Utilizing the features and capabilities of the Apple Watch, we designed a program to use machine learning model to tell the user the number of times the user touches their face throughout the day. We also use another machine learning model to stream audio and detect if the user is coughing or sneezing when their face is touched. On top of that, we use the users location to notify them when they are leaving their home to mask up, and use the app. The overall goal is to increase awareness of bad habits done everyday and reduce the risk of getting Covid-19.

## Introduction:

To start using DecontaminAide, the user must open the application on the Apple Watch. This application has no iPhone companion app and runs standalone on the Apple Watch itself. Once the app is opened, the user must start a tracking session that will activate the motion sensors inside of the Apple Watch (Figure 2). The user can then go about their day as normal while wearing the watch. Throughout the day, the watch will be continuously running, passing data from the sensors to the machine learning model which is discussed in detail later on in the report. When a face touch is detected by the model, it adds a counter to the face touch counter and enables the microphone. We will note that no recordings will be taken and this setting can be turned off for privacy reasons if necessary. The microphone will start to listen for certain sounds and have it run against the sound analysis model which tries to determine if the sound is a cough, sneeze, scratching the head or just background noise. If any of those sounds are detected, the model will notify the application that the user may have just coughed or sneezed into their hand. Trying to bring awareness and limit these actions with their hands is ultimately what the goal of DecontaminAide is. 

The entire flow of the application is shown below in Figure 1.

Figure 1. Application Architecture

![Figure 1](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/architecture.png)

## DecontaminAide:

### Frameworks

#### WatchKit Framework

We used the WatchKit framework for the overarching work done on the watch. The WatchKit framework allowed us to access device-specific information about the Apple Watch running our app, register remote notifications, and save local data such as the home address of the user. The WatchKit framework is essential for any Apple Watch application.

#### SwiftUI

To create our user interface we used Apple's SwiftUI. SwiftUI is a fairly new method to build user interfaces for any Apple device in a more modern approach. We used its tools and APIs to create our watch app’s user interface.

#### Core Motion Framework

To get the motion data, we used the framework called Core Motion which is built into the Swift programming language. Core Motion reports motion and environment related data using onboard hardware such as accelerometers, gyroscopes, pedometer, magnetometer and barometer. We used the Core Motion framework to get the motion data for our app and be able to run it against our machine learning models.

#### Core Location Framework

Core Location was used to grab the home address of the user and store it locally on the device. Using this information, we were able to send notifications reminding the user to wear a mask or start using our app. 

#### CoreML/CreateML

CreateML is a developer tool that Apple provides to create machine learning models in a very easy and simple way. We used 2 separate CreateML models in the project, which were essential in our journey through detecting face touch and sound. CoreML is the framework that implements the machine learning model created.

### Face Touch Machine Learning Model

After starting the app, the user can navigate to the page to start the tracking session. Here we simply have displayed the count of face touches to the user, however internally the app starts collecting device sensor data. The data is then sent to the Activity Classifier machine learning model and then the prediction output is determined by the model. The algorithm we have for the face touch detection requires getting a face touch detection probability of at least 99.9% to ensure that the app won’t detect more face touch than necessary. Also after the model detects a face touch, it takes a few seconds for the probability to settle down to less than 99% so the algorithm also considers this takes a look at recent detection flag to allow the probability to settle.

The specific data that is retrieved from the sensors are device gravity, user acceleration, rotation rate and the attitude. Each of these have their respective x, y, z, pitch, roll, yaw for attitude, datasets, so we have 12 series of datasets that the machine learning model is making its prediction with. The model will take in these sensor datasets in a window of about 3 seconds. This means that when collecting data samples to train the model we had to collect them in 3 second intervals. To train the model we collected 10 face touch sitting, 10 face touch standing, 10 no face touch sitting, and 10 no face touch standing for a total of 40 data samples. As you can see below in Figure 2, this results in 2 classes, face touch and no face touch, and we also split the data set into 80% training and 20% testing.

Figure 2. Face touch Activity Classifier Training Dataset

![Figure 2](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/facetouchtraining.png)

### Sound Analysis Machine Learning Model

When a face touch is detected, the application turns on the microphone and starts collecting an ongoing stream of audio for a few seconds. The audio is then run against a Sound Analysis machine learning model. The goal of this is to attempt to detect if the user is forming bad habits such as coughing/sneezing into their hands, biting nails, etc.. By using CreateML, we created a model that used over 50 sound samples to train and analyze sound patterns of coughs and sneezes. The model returns a value of how confident it is that it has detected the sound correctly. If the confidence level is above a certain threshold, it is counted as a cough and will add one to the cough counter inside the code. Unfortunately, we were unable to display these statistics but it is something that could be implemented in the future. In Figure 3 below, you can see there are 51 items separated into 4 different classes. The classes were coughing, sneezing, scratching, and background. Background is a combination of noise ranging from a busy street corner, to small coffee shop ambience. Figure 4 shows the training accuracy that the model felt it had when trying to distinguish between the different sounds.

Figure 3. Sound Training Dataset

![Figure 3](https://cdn.discordapp.com/attachments/765020796417605642/788512952805228614/Screen_Shot_2020-12-15_at_4.08.04_PM.png)

Figure 4. Model Accuracy Graph

![Figure 4](https://cdn.discordapp.com/attachments/765020796417605642/788513259640193034/Screen_Shot_2020-12-15_at_4.10.07_PM.png)

### Location Tracking

When the user installs the application for the first time, it will request the user to give permission to track the location (figure 5). The user will have three options to chose from to enable location services. In figure 5 below, the options are “Allow once”, “Allow while using the app” and “Don’t allow”. If the user chose to “Allow once” then the user will be asked again the next time when using the application. After the user selects the option, the program will take the user’s coordinates and save it as a home address. The home address is stored in the UserDefaults. The program will keep tracking the user’s location as well as calculating the distance between the user’s current location and saved location while running the application. When the user is more than 50 meters away from the home location, it means the user is leaving home. The program will use that information to remind users to wear a mask.

Figure 5. Location Request

![Figure 5](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/locationrequest.png)

### Notifications

Based on location tracking, we intended to have the application push notifications to remind the user to open the application. Using geo-fencing the user could choose certain places they want to be reminded or when they were near Covid-19 hotspots, such as home, work, stores, etc. Unfortunately, due to limitations of having an independent Apple Watch application without a companion app, this feature could not be implemented. 

## Code Repository Organization

Initially the code repository organization we had planned was the SCRUM project management organization with a master branch, six sprint branches and develop branch. Within the first sprint we modified this organization slightly and instead of separating our work in separate sprint branches for each sprint we could easily just tag the end of sprint commits with its sprint number. This seemed like a simpler method. 

Throughout the project, we did have some issues with remote repository such as some files not getting pushed or the remote repository getting messy with unintended commit error messages within the code. However, we were able to handle these issues pretty easily

#### Master
The master branch held the most stable version after each sprint with all the sprint tags. Before any code was merged into this branch, it was reviewed and approved by Karan Tamang. He wasn’t able to test the code with unit testing, but he manually tested features each sprint.

#### Develop
This branch contained the currently developing version during the sprint. All local working branches were split from this branch. Each member tested their work before merging their work back to this branch, from this branch the sprint tags were set and merged to master.

#### Sprint 1-6 tags
We had tags for each sprint we completed. Each sprint tag was the latest stable commit at the end of that sprint. 

## Research

Our group knew from the start that we were charting into some unknown territory with this project. We were told that this project was going to be a lot of finding out what the apple watch was capable of so that us and P&G would learn something new. Research was a huge part of this project and took a lot of our time because there was a lot of unknown. We found it quite difficult to find a lot of information on this topic, as many people haven't dove into a similar category. We spent a lot of time reading official Apple documentation, trying to figure out each individual part as we went and we bettered ourselves in the process. Many computer science issues can be sought out online and typically you can find someone else online who ran into a similar issue. This was not the case for Decontaminaide. Understanding the documentation straight from Apple and just testing things over and over again is a skill that can be carried over to any project in the future. Although the vast amount of research seemed like a lot at times, we have all improved in it greatly.

## Areas of Technical Growth

#### Mitchell

Throughout this project, I grew a lot in the aspect of machine learning. Before this project, I had no experience with any type of machine learning and thought it was something that was extremely complex and difficult to implement. I have since gained the understanding of working with CreateML and CoreML and will be able to use that knowledge in future projects. Not only using the machine learning for detecting face touches but also sound was something I didn't even know I would be getting into. 

Through reading a lot of official Apple documentation, I have learned more about the apple watch framework and how certain applications work on a watch. I also now understand how many restrictions Apple puts on developers for creating apple watch applications. I certainly did not realize that it was so limited. Venturing through this documentation was a great learning experience to get better at diving deep into official documentation, rather than what some other people have posted about it. 

I have also improved my knowledge of Xcode and the Swift programming language overall.

#### Jessica

At the start of this project, I thought the hardest aspect would be adapting to the swift language and the IOS environment. I was wrong. While my education has prepared me for easily learning new programming languages, I was not prepared for the constant trajectory changes of a research project. I learned that things rarely go as planned and that learning to quickly adapt is crucial.
I am glad to have gotten professional zoom meeting experience. Learning how to navigate the digital world for work/education. 

#### Aron

Beginning this project, I had no experience with any Apple development and specially WatchOS development. I expected to learn Swift programming language and maybe some machine learning and that is exactly what I got. It was a good experience for me to learn working with Apple because I understand the aspects I like and I don’t like about this field and can make a more informed career decision. 

Working with machine learning models however was a surprising experience. I had some knowledge about machine learning and had interest in this field prior to this project. I always expected machine learning was going to be lots of data collection, advanced mathematics and complex implementation. While the data collection was as expected, the method of collection and how easy it was to train a model and implement it into the app was a surprise. Apple makes working machine learning so easy any developer could spend only a little bit of time and be able to implement into their apps. However, to really make an app with machine learning professional and final end product would still require more time and work.

#### Karan

Before this project, I had no prior experience in swift development. When I was selected for this project, I was nervous because I had no idea what to do. But while working on this project I started to learning swift development and using Apple development tools. I have learned more about the apple framework. Through reading a lot of apple documents, I was able to understand the framework features and able to implement them in the project. There were many outdated documents because apple keeps changing them. Also, there are limited features available in the apple watch than an iPhone, which made it harder for us to build a few features in the application. This made me read more available documents that are related to the feature that I was working on. It was a great learning experience while working on this application.

## Software Engineering Code of Ethics and Professional Practice:

#### 1.01. Accept full responsibility for their own work.

_We had clear guidelines on what needed to be done and by who throughout the whole project. Everyone knew what work they needed to complete and did the best they could. In the case that someone needed help was unable to get their part done, they informed the rest of the group._

#### 1.06. Be fair and avoid deception in all statements, particularly public ones, concerning software or related documents, methods and tools.

_We were honest about our progress and had to understand our limitations with certain aspects. We learned as we went and if there was something we didn't understand, we made it clear and did not lie._

#### 2.05. Keep private any confidential information gained in their professional work, where such confidentiality is consistent with the public interest and consistent with the law.

_We only shared our work with team members and our contact at P&G._

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

_As a group, we made sure no one was overworked or had too much on their plate. Everyone's weekly goals were attainable and if something was too much, that individual spoke up._

#### 3.08. Ensure that specifications for software on which they work have been well documented, satisfy the users’ requirements and have the appropriate approvals.

_We always made sure we were under the scope of our sponsor and that everything was well documented to the handoff is seamless._

#### 3.09. Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.

_Our group as a whole was very open with issues with schedules or if someone was going to be too busy to finish anything._

#### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

_Testing was something that we tried to do as often as possible being that a lot of our project was venturing into the unknown. We had to do a lot of review of the documentation from Apple which helped us understand how to efficiently test._

#### 7.03. Credit fully the work of others and refrain from taking undue credit.

_Each of us had a set task that we specialized in and had the most knowledge of. Each of us are proud of the work we did and would never take credit for something that we did not do._

#### 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

_Being forced to read Apple documentation and understand everything at its core helped us create reliable and useful software in the given time frame._

## TODO: Teamwork Reflections:

Reflect on your experiences working on a team. How have you grown as professionals in your ability to work on a team? This section may have individual subsections for each team member.

#### Mitchell

Our team had weekly meetings with our sponsor to demonstrate and seek guidance on this project. These team meetings were crucial in keeping us on track and making sure we were implementing features that P&G was interested in seeing. Our team worked very well together by staying in constant communication with each other on Discord. If anyone had a question, we always went to Discord and either answered it on the spot or hopped in a quick call. This project really helped all of us develop teamwork skills on a large project. Being able to count on other team members was essential to making sure we were never overloaded with work to do, while also getting a lot done. Our capstone project was successful due to our communication efforts and organization we maintained throughout the project. 

#### Jessica

Working with this team has been a great experience. Everyone was very open and communicative with each other. Weekly meetings with our sponsor helped us keep momentum and stay accountable. We often used discord instead of slack, because it allows for easy group video/sounds calls on mobile and desktop. While everyone had different schedules, the team was flexible enough to get things done. This teamwork made our capstone project painless to get through. 

#### Aron

Working with this team on this project was a very enlightening experience. We had planned out the project, but many times things didn’t go according to plan. However, each of us communicated what they learned about the issue and worked on getting around it. The weekly meetings with the sponsor provided us with experience on communicating with the client, professional meeting etiquette and also receiving guidance on handling issues. As a team we all faced our own issues but with good communication and teamwork we learned many new skills and tools and had fun with the experience.

#### Karan

We had a weekly meeting with our sponsor where all team members share their progress and what they are working on that week. We had to give updates on all the tasks that we planned to work on. If we had any issue, we used to share with the sponsor. This was a great experience for all of us because it is a similar experience to the real world where all team members give updates to their leaders. Our team uses discord to communicate with each other. There was not any communication issue on the team. We all responded on time and worked on the task that we took responsibility for. This team worked very well on completing the task on time.

## Conclusions:

Throughout this semester, we knew that this project was finding out what the apple watch was even capable of doing. We never let our many roadblocks get in our way and we kept pushing through. Utilizing Core Motion and CoreML we developed an application that was solving a problem that quite frankly we didn't know needed to be solved. This project was dipping all of our toes into something new and we came out of it learning a lot.

#### Major Challenges Encountered

Something that happened near the start of the project was the scope of our project being shifted a little bit off course. We had assumed that any application developed could be run in the background 24/7 with no restrictions. In hindsight, it seems obvious that Apple wouldn't allow everyone to create apps running all the time. We had to figure out a way to still use the gyroscope and accelerometer inside of the watch but without doing it all the time. Our solution was to create a workout-like app that had to be manually started. 

The many different starting positions of a hand when it goes to the face presents a challenge with getting sufficient data to be able to still track when the hand goes to the face. We realized that we would need a lot more data and a lot more of a variety of data from real people to fully train the facetouch machine learning model. This was a problem we were okay with, considering we were only a team of four and would not be able to get this amount of data on our own. 

#### Future Work

We found out throughout this project that having a lot of data makes things much easier. With P&G taking over this project, they have the resources and capabilities to gather a lot of data from people with apple watches. Another thing that could be implemented would be an advanced breakdown with charts explaining some of the actions they made over the past days/weeks. Finally, a companion app on the iPhone would be something that could help the overall efficiency of the calculations in the machine learning model, as well as being able to add a couple features that just aren't available on the apple watch.

#### Keys to Success

We as a team feel that the preliminary work done in this class helped prepare us a lot for the overall project. Doing the prospectus and feasibility study are two things that were crucial to the organization and success of our project. Another huge aspect that helped us out immensely was a weekly meeting with our sponsor. This kept us on taks and we always felt we had to produce something every week rather than every two weeks. In the end, that helped us achieve more during sprints since we sometimes felt we were on a week to week schedule. Our last key to success was constant communication between each and every group member. In our group, every single person was open and honest with each other and let everyone know where they stood with their parts of the project. Without every single one of us being this way, the team would fall apart and make things much more difficult. We are all thankful for the opportunity to work with the great people at P&G and especially with each other. 
