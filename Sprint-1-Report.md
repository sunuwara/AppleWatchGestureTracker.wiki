# Sprint 1 Report
Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Intended Progress:

Mitchell's plan for this sprint was to communicate with the sponsor on our progress and keep the team on task and make sure everything gets done for the upcoming sprint report. He planned on doing some coding with CoreMotion.

Jessica's plan was to focus on SwiftUI, creating a basic functionality and application layout for users.

Aron's goal for this sprint was to research and start implementing motion detection features, as well as testing the results on the watch.

Karan's goal was to learn more about CoreMotion and implement the motion detection features. Also testing it on his Apple watch.

## Progress Reflection:

Mitchell thinks the team is going in the right direction and is making good progress. Learning CoreMotion and SwiftUI isn't easy since it is new to most people on the team, but we are doing a great job on the problem solving and getting stuff done. So far in the project, Mitchell has coded the main functionality of CoreMotion to display the motion data to the user, which is the core of our entire project. Another thing is that we need to be better on knowing exactly what to tell the sponsor when the meeting comes up.

Jessica thinks the team got off to a slow start learning Swift and getting familiar with Xcode, but overall thinks they're on track. She wants to focus on creating an agenda for sponsor meetings so the team knows what to talk about.

Aron believes that the team has done well meeting the goals of this sprint so far through each of the members busy schedules. The project did seem to start off slow but he believes that this was because our goal this sprint was only to lay a basic foundation. Aron is glad that the team had the time during this sprint to sort out some issues, before the project starts really picking up. For this sprint, the motion detection is working and detecting movements but the upcoming goals will be to get meaningful information from the data and implement specific movement detections. Some other things we need to work on for the next sprint are client communication and issue tracking on Zenhub.

Karan thinks that the progress of the team to date is going well. The team has completed the task that we planned for the sprint1. The task for the sprint1 was to detect the motion using a physical device. The team is on the right track. The thing the team can improve is on communication with the sponsor and keeping track of each team member's work in the Zenhub. Sometimes we forget to create and update issues when working on something.

## Problems Encountered:

Mitchell encountered some problems when it came to building the project at first. There were issues with the signing because we were all using individual Apple ID's so the certificates weren't working. To fix this, we created a team Apple ID that we all can sign into and build the project from there, Aron did a great job of finding a work around for this. Another problem Mitchell encountered was a SwiftUI problem. When he was trying to display the values to the user on the UI, it was giving him a problem where it wouldn't update the variables because the UI wasn't correctly listening to the motion class for the values. In the end he ended up fixing this problem once he learned more about variable types in swift. 

Jessica is the only member without a Mac and has been using Grand Valley's remote Maclab to gain access to Xcode. What she did not realize until later in the sprint, is that because GVSU's local Macs do not have the most recent version of Xcode, some SwiftUI commands are not recognized and the most recent WatchOS version (7.0) is not supported. Luckily, she's been in contact with IT and they've been really helpful getting it updated. Hopefully, that will be soon (yay!). 

The initial challenges for Aron was getting used to Swift and building projects on Xcode. The team experienced an issue with building the project and testing on device because Apple set a limit for the number of app ids free developer accounts can create. This was a critical issue because CoreMotion framework requires testing using a physical watch. A simulator is helpful for testing some features of the app however it is useless for getting any motion data. He found Xcode’s settings very complicated specially for beginners and the resources found about this issue were outdated and not helpful. One solution to fix this issue was to pay $100 for a paid developer account, however Aron was able to come up with a solution by properly changing the project settings and ensuring the team follows the proper steps to fix the issue. There was also a problem with merging the develop branch to the sprint1 branch so we had to delete it. We planned to create multiple sprint branches, but Aron believes that using master and develop branch only and tagging the sprints to track releases will be a better branching method.

The significant problem that Karan encountered was learning Xcode tools and features. When trying to test the application on his Apple watch, Xcode didn't recognize his device. Xcode has a simulator which is very helpful for testing applications, however CoreMotion requires a physical device to test the features so he was unable to see the results. Without a physical device, there is no other option to try to test the features that the team added in the application. He did some research on Apple documentation and other developers' suggestions, finally, he was able to test the new features on his device. 

## Projected Progress:

Mitchell projects that we will be able to take in all the data we are able to produce now and look for trends to see what the data actually looks like when someone is touching their face. Right now it is just a bunch of numbers that are being logged, but in the next sprint he thinks that we will be able to make sense of it all. We had some issues with getting rolling, but now that those are all out of the way, we will be able to tackle more than we did in the last sprint.

Jessica hopes to increase her velocity for sprint 2 to make up some time lost to problems faced in sprint 1. Overall, the amount of tasks she has are very reasonable.

The velocity for Aron will increase for the next sprint. This sprint we were only aiming to get some data from the motion detection and since we had an issue with not being able to test on our watch, as a team we weren’t able to get more done. Fixing the project building issue took a significant amount of time this sprint, but with the initial issues all figured out he expects the next sprint to be busier with more features to work on.

As we planned for sprint1, we were able to complete the task to access the data using the watch's accelerometer and gyroscope. In sprint 1, Karan spent a huge amount of time fixing the issue that he had with the Xcode. Xcode did not recognize his device. After doing research on Apple's documentation and other developers' review, he is now able to test on his device. Now that issue is fixed, so he will focus on adding more features and testing in sprint2. Karan's velocity for the sprint2 will increase. 

## Burndown Chart Update:

![](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/burndown%20report.PNG)

## Teamwork Reflections:

Mitchell likes the communication that is set up for the team. We have a Discord that we are using which seems to be a little more casual than the Slack channel and more responsive, since we all already used Discord. One thing we could improve on is being all on the same page for our sponsor meetings that are every Friday. The sponsor mentioned how we should have a clear plan when we come to him and we should know what to tell him. Mitchell will take steps in the future to make sure this is a reality.

Jessica believes the team communication is going very well. She wants the team to make a better effort to update Zenhub day-to-day so they have a more accurate burndown chart. she enjoys the efficiency of using discord since it has an easy built in voice channel to hold team meetings. 

In Aron's perspective the teamwork and communication has been good so far. Holding team meetings on Discord is easier than Slack so the team prefers Discord. The meetings with the sponsor has been alright, however we do need to work on improving our communication with him. Each team members were busy this sprint but the team did well managing their issues and getting the sprint completed. As a team we all need to work on tracking the issues better on Zenhub (creating and updating issues, estimating, assigning yourself, etc.) in order for our burndown chart to be more accurate and meaningful.

Karan believes that the team's communication with each other as well as with the sponsor is going well. Mostly we use Discord since we all use Discord for other GVSU courses. Discord is very easy to use as well as the tools that Discord has are very useful, such as a voice channels, where the team can communicate when it is necessary. Each of the team members were busy this sprint, but the team still managed to handle this sprint well. Everyone is working hard on their given tasks even though we had some problems this sprint. The team will keep improving on better communication with sponsor and updating Zenhub for the next sprint.

## Conclusion:

Overall, the team finished logging the basic motion data, getting a UI to display this data, and team members are now able to test the features on our own Apple watches. They have developed a great foundation for being able to analyze this data in the coming sprints. They are very happy with the direction that this project is going and have already learned a lot about project setup and Swift inside of Xcode. The major issue they will encounter for the next sprint is the detecting specific hand movements and conduction proper calculations for determining if the user is touching their face. However, the team is excited to continue learning and implementing features for the next sprint in order to provide more meaningful data and better experience for the users.