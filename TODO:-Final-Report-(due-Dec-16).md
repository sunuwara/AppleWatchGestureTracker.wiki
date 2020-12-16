Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

[Example Final Report](https://drive.google.com/file/d/0B6YIADNjhPsxc05GenE2SU9TNlk/view)

## Abstract:

Our Apple Watch app, DecontaminAide is designed to assist the user in monitoring everyday actions that could increase their risk of getting Covid-19. Utilizing the features and capabilities of the Apple Watch, we designed a program to use machine learning model to tell the user the number of times the user touches their face throughout the day. We also use another machine learning model to stream audio and detect if the user is coughing or sneezing when their face is touched. On top of that, we use the users location to notify them when they are leaving their home to mask up, and use the app. The overall goal is to increase awareness of bad habits done everyday and reduce the risk of getting Covid-19.

## Introduction:

To start using DecontaminAide, the user must open the application on the Apple Watch. This application has no iPhone companion app and runs standalone on the Apple Watch itself. Once the app is opened, the user must start a tracking session that will activate the motion sensors inside of the Apple Watch (Figure 2). The user can then go about their day as normal while wearing the watch. Throughout the day, the watch will be continuously running, passing data from the sensors to the machine learning model which is discussed in detail later on in the report. When a face touch is detected by the model, it adds a counter to the face touch counter and enables the microphone. We will note that no recordings will be taken and this setting can be turned off for privacy reasons if necessary. The microphone will start to listen for certain sounds and have it run against the sound analysis model which tries to determine if the sound is a cough, sneeze, scratching the head or just background noise. If any of those sounds are detected, the model will notify the application that the user may have just coughed or sneezed into their hand. Trying to bring awareness and limit these actions with their hands is ultimately what the goal of DecontaminAide is. 

The entire flow of the application is shown below in Figure 1.


## DecontaminAide:

This section will contain the bulk of your report. The body of the report should have subsections detailing each major component of your system. Use drawings and illustrations where appropriate to improve the readability of your report.  You will likely be utilizing some of the material from your feasibility study in this final report, though you may need to revise it to reflect the actual implementation.  Your report body should also discuss non-functional requirements such as performance, security, etc. If a deployment involving actual users was achieved, you will want to include details on that (e.g. analytics gathered, user response). Be sure to highlight your two areas of technical growth.

## Software Engineering Code of Ethics and Professional Practice:

Reflect on the 8 principles that you identified in the prospectus. For each such item, state it and then give a brief and clear comment on how your team addressed that item, or how that item influenced the team during the development of the project.

#### 1.01. Accept full responsibility for their own work.

#### 1.06. Be fair and avoid deception in all statements, particularly public ones, concerning software or related documents, methods and tools.

#### 2.05. Keep private any confidential information gained in their professional work, where such confidentiality is consistent with the public interest and consistent with the law.

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

#### 3.08. Ensure that specifications for software on which they work have been well documented, satisfy the users’ requirements and have the appropriate approvals.

#### 3.09. Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates.

#### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

#### 7.03. Credit fully the work of others and refrain from taking undue credit.

#### 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

## Teamwork Reflections:

Reflect on your experiences working on a team. How have you grown as professionals in your ability to work on a team? This section may have individual subsections for each team member.

## Conclusions:

State here an objective assessment of lessons learned, major difficulties encountered, things you wish you had done differently, and any opportunities you see for further work to enhance and/or extend your system. What specific knowledge and/or disciplines/methodologies, etc. were key to the team’s success? E.g., scrums, project management software, frequency of meetings, a shared vision, version control, etc. What do you wish you would have known (either technical or soft skills) before tackling a project of this size and scope? In other words, how could the CS curriculum better prepare you for the capstone? What should you have pad more attention to?