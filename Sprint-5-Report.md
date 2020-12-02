Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Intended Progress:

Mitchell's intended progress was to make the video for the sponsor during the sprint and try and work on small improvements to the code such as a counter for the coughs and sneezes. He also wanted to just make sure it was in good working condition since we are nearing the end of the project and it should be working as well as possible.

Jessica intended to make some small cosmetic changes to the UI as well as editing together everyone's recordings to make a presentable sponsor video.  

Aron's goal for this sprint was to fix the bug with Face Touch Machine Learning model, where there was an unknown reason for the the model not predicting face touch properly. It was also his goal to see if using machine learning to detect with cause more issues than benefits. Another feature Aron intended to work on was to implement storing simple user data into UserDefaults or workout data on HealthKit. Also, Aron had to work on preparing his part of the video required by the sponsor during this sprint.

Karan’s intended goal for this sprint was to research an alternative database. Since we are not storing anything in the database, so we don’t want to use the database just to store the user’s home address. Karan also intended to test the application features since the last sprint he was not able to because he had an issue in the project build. He also planned to prepare and make a video for the sponsor.


## Progress Reflection:

Mitchell was not able to make as much progress as he intended this sprint. With the holidays he was already a little bit behind in the amount of work and then he ran into a complication. Mitchell's roommate got Covid-19 and Mitchell was unable to go back to Allendale to grab his computer due to his roommate being quarantined, he was stuck at home. He had to spend a lot of time doing work that was able to be done from his phone such as research. He was able to make his part of the video for the sponsor but wasn't able to get his computer.

Jessica was mostly on track this sprint. she spent a decent amount of time creating the sponsor video so it would look professional. Of course because of the holidays she did feel she was not as efficient as usual. 

Aron is happy with the current progress of the project. Over this past sprint work done on the project was less than previous sprints due to other class work and Thanksgiving break. However, he believes that this project has been a good experience so far for the whole team. The project could have more and better features, but with a group of beginners learning about the entire WatchOS development as well as new frameworks and tools required more time than we initially expected. Also due to the nature of this project, just spending time exploring and testing different capabilities of the WatchOS to determine what works or doesn't work is a big part of the progress.

Karan believes he made decent progress on this sprint. Due to the other classwork, he was not able to give enough time to work on this project than previous sprints. But he is happy that he was able to complete the intended feature for this sprint. He is also happy with the progress of the whole team. 

## Problems Encountered:

Mitchell's problems he encountered were as mentioned earlier, he had to stay at home without his computer and was unable to work on some of the things he wanted to. Also we ran into some problems with sending the videos for them to be edited, but that was fixed by using google drive. I also ran into the issue that has been pretty constant throughout the project which was that there is really not much documentation from various users of people doing a similar thing. Most of the information is either in the official Apple documentation or just not there at all. 

Jessica had some problems when editing the sponsor video. Since she was using Adobe Premiere, it didn't handle .mov files very well. so when she imported the videos, some of them would be choppy and the FPS would be off. she eventually found out via online forums that .mov files recorded from iphone specifically weren't support well in premiere. she fixed the problem by converting the videos to .mp4 before importing them into the program. 

Right at the start of this sprint or towards the end of last sprint there was a bug with the Face Touch ML model not working properly at all. After spending few hours unsuccessfully looking for any information on the issue Aron considered dropping machine learning implementation, but he decided to redo the entire Activity Classifier ML process from scratch one more time. Getting the data took considerable amount of time because for this iteration he included standing face touch data. Next issue Aron ran into was have an easily accessible way to train the ML model due to not having high enough graphics on his personal computer. After finally getting the model trained and implementing it he ran into issue with prediction output resulting in inconsistent results. For some runs the model returned the probability percent properly and other runs it always outputs NaN (not available number), which would force app to not detect any face touches. The reason for this is still unknown, but some thoughts are that it could be issue with the build, Watch OS version incompatibility, and how/where model processes the machine learning. Aron concludes that the issue is definitely not due to the model or its implementation though because when the instance of the run is working properly, the ML model and its implementation is able to detect and counts face touches from sitting and standing positions properly, with a slight lag for the probability to settle down sometimes.

Karan’s problem was he could not able to install the application on his apple watch. Without that he could not test the new feature that he worked on for this sprint. Thanks to Aron, he sent a video about deleting old caches in Xcode. After following the instruction from the video Karan was able to install and test a new feature in his apple watch. Also, making a video of himself talking was not easy. After trying again and again, he was able to record a video that was required by the sponsor.

## Projected Progress:

Mitchell plans to mostly work on the presentation and demo for the final presentations. He is also going to make sure the sound analyzer is working correctly and make sure it is able to stop correctly, as there might be a bug in a certain scenario. On top of that, just making sure the program has no bugs in general is something I plan on making sure gets done.

Jessica will mostly focus on editing the lightning talks video and doing some cosmetic changes the the app. though she is sure through testing and later changes, something else will probably come up that will need to be addressed. 

Aron's projected progress for end of project is to primarily work on documentation, reports, presentation and demo. He also intends on trying work a bit more to store user settings data and monthly face count. Since the semester is ending soon he likely won't have much time to work on any major features of the app.

Karan’s projected progress for the next sprint is mostly working on the documentation, clean up the codes, prepare for the final presentation, and testing the application features to make sure it is bug-free. He also intends to work on adding a feature if he gets enough time. Since it will be the last weeks of the semester and he expected to be busy.

## Burndown Chart Update:

![sprint 5 burndown chart](https://github.com/sunuwara/AppleWatchGestureTracker/blob/develop/Images/burndown_sprint5.PNG)

## Teamwork Reflections:

Mitchell believes that we work well as a team when there is something to get done. When we had to do the video for the sponsor, we all got our parts done and sent in to Jessica who edited it very well. There was no pulling teeth or asking anyone twice. Communication was tough over Thanksgiving break, but we got all the important work done in due time.

Jessica had a great communication experience with her team, as usual. she was able to get her team's pieces of the video in a reasonable time so she could edit them. 

Overall, Aron thinks that the team does well working together. Due to having Thanksgiving break there was less communication this sprint and we kind of weren't on top of tracking everything but the team did well to come back from the break ready to work. Aron thinks that the teamwork was specially good with planning and assigning roles quickly to complete the video for the sponsor.

Karan believes that the team did decent progress for this sprint. Even though everyone was busy with other classwork and the thanksgiving holiday, the team did well completing the intended task for this sprint. So he is happy with the current progress of the team.

## Conclusion:

Sprint 5 went well for the team. The sponsor video was made and edited to they could see what each team member did during the project. the team also enjoyed a very nice holiday. 