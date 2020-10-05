# Sprint 1 Report
Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Intended Progress:
Mitchell's plan for this sprint was to communicate with the sponsor on our progress and keep the team on task and make sure everything gets done for the upcoming sprint report. He planned on doing some coding with CoreMotion.

Jessica plans to focus on swiftUI, creating a basic functionality and application layout for users.

Aron's goal for this sprint was to research and start implementing motion detection features, as well as testing the results on the watch.

Karan's goal was to learn more about core motion and implement the motion detection features. And also testing it on the apple watch.

## Progress Reflection:
Mitchell thinks the team is going in the right direction and is making good progress. Learning CoreMotion and SwiftUI isn't easy since it is new to most people on the team, but we are doing a great job on the problem solving and getting stuff done. So far in the project, Mitchell has coded the main functionality of CoreMotion to display the motion data to the user, which is the core of our entire project. Another thing is that we need to be better on knowing exactly what to tell the sponsor when the meeting comes up.

Jessica thinks the team got off to a slow start learning swift and getting familiar with Xcode, but overall thinks they're on track. she wants to focus on creating an agenda for sponsor meetings so the team knows what to talk about.

Aron believes that the team has done well meeting the goals of this sprint so far through each of our busy schedules. The project did seem to start off slow but he believes that this was because our goal this sprint was only to lay a basic foundation. Aron is glad that the team had the time during this sprint to sort out some issues, before the project starts really picking up. The motion detection is working and detecting movements but upcoming goals will be to get meaningful information from the data and implement specific movement detections. Some other things we need to work on for the next sprint are client communication and issue tracking on Zenhub.

For Karan, he thinks the progress of the team to date is going well. The team is on a right track according to the sprint planning. One thing the team can improve is to track each team member's work in the zenhub. Sometimes team members forget to create issues when working on something.

## Problems Encountered:
Mitchell encountered some problems when it came to building the project at first. There were issues with the signing becuase we were all using individual Apple ID's so the certificates weren't working. To fix this, we created a central Apple ID that we all can sign into and build the project from there, Aron did a great job of finding a work around for this. Another problem Mitchell encountered was a SwiftUI problem. When he was trying to display the values to the user on the UI, it was giving him a problem where it wouldn't update the variables because the UI wasn't correctly listening to the motion class for the values. In the end he ended up fixing this problem once he learned more about variable types in swift. 

Jessica is the only member without a Mac and has been using Grand Valleys remote Maclab to gain access to Xcode. what she did not realize until later in the sprint, is that because GVSU's local macs do not have the most recent version of Xcode, some swiftUI commands are not recognized and the most recent WatchOS version (7.0) is not supported. Luckily, she's been in contact with IT and they've been really helpful getting it updated. Hopefully, that will be soon (yay!). 

The initial challenges for Aron was getting used to Swift and building projects on Xcode. The team experienced an issue with building the project and testing on device because Apple set a limit for the number of app ids free developer accounts can create. This was a critical issue because CoreMotion framework requires testing using a physical watch and using a simulator is useless for getting any motion data. He found Xcode’s settings very complicated specially for beginners and the resources found about this issue were outdated and not helpful. One solution to fix this issue was to pay $100 for a paid developer account, however Aron was able to come up with a solution by properly changing the project settings and ensuring the team follows the proper steps to fix the issue.

The significant problem that Karan encountered was learning Xcode tools and features. When trying to test the application on his Apple watch, Xcode didn't recognize his device. Xcode has a simulator which is very helpful for testing applications. Since core motion requires a physical device to test the features he was unable to see the result. Without a physical device, there is no other option to try to test the features that the team added in the application. He did some research on apple documentation and other developers' suggestions, finally, he was able to test new features on his device. 

## Projected Progress:
Mitchell projects that we will be able to take in all the data we are able to produce now and look for trends to see what the data actually looks like when someone is touching their face. Right now it is just a bunch of numbers that are being logged, but in the next spring he thinks that we will be able to make sense of it all. We had some issues with getting rolling, but now that those are all out of the way, we will be able to tackle more than we did in the last sprint.

Jessica hopes to increase her velocity for sprint 2 to make up some time lost to problems faced in sprint 1. overall, the amount of tasks she has are very reasonable.

The velocity for Aron will increase for the next sprint. This sprint we were only aiming to get some data from the motion detection and since we had an issue with not being able to test on our watch, we all weren’t able to get more done. Fixing the project building issue took a significant amount of time this sprint for Aron. However, with the initial issues all figured out he expects next sprint to be busier with more features to work on.

Karan's velocity for the sprint2 will increase. In sprint1, he was unable to test on his watch. So fixing this problem took a huge amount of time in sprint1. Since he is now able to test on his device so, now he can focus on adding more features and testing.

## Burn Down Chart Update:

![](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/burndown%20report.PNG)

## Teamwork Reflections:
Mitchell likes the communication that is set up for the team. We have a discord that we are using which seems to be a little more casual than the Slack channel and more responsive, since we all already used discord. One thing we could improve on is being all on the same page for our sponsor meetings that are every Friday. The sponsor mentioned how we should have a clear plan when we come to him and we should know what to tell him. Mitchell will take steps in the future to make sure this is a reality.

Jessica believes Team communication is going very well. she wants the team to make a better effort to update zenhub day-to-day so they have a more accurate burnout chart. 

The teamwork and communication has been good so far. Holding team meetings on Discord is easier that Slack so the team prefers Discord. The meetings with the sponsor has been okay, however we do need to work on improving our communication with him. Each team members were busy this sprint but the team did well managing their issues and getting the sprint completed. As a team we all need to work on tracking the issues better on Zenhub (creating issues, estimating, assigning yourself, etc.) in order for our burndown chart to be more accurate and meaningful.

For Karan, the team's communication with each other as well as with the sponsor is going well. As all team members were busy this sprint, but the team still managed to handle this sprint well. All team members are working hard and doing their given tasks. The team will keep improving and try to give the best in the next sprint.

## Conclusion: