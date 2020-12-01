Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Intended Progress:

Mitchell

Jessica

Aron's goal for this sprint was to fix the bug with Face Touch Machine Learning model, where there was an unknown reason for the the model not predicting face touch properly. It was also his goal to see if using machine learning to detect with cause more issues than benefits. Another feature Aron intended to work on was to implement storing simple user data into UserDefaults or workout data on HealthKit.

Karan

## Progress Reflection:

Mitchell

Jessica

Aron is happy with the current progress of the project. Over this past sprint work done on the project was less than previous sprints due to other class work and Thanksgiving break. However, he believes that this project has been a good experience so far for the whole team. The project could have more and better features, but with a group of beginners learning about the entire WatchOS development as well as new frameworks and tools required more time than we initially expected. Also due to the nature of this project, just spending time exploring and testing different capabilities of the WatchOS to determine what works or doesn't work is a big part of the progress.

Karan

## Problems Encountered:

Mitchell

Jessica

Right at the start of this sprint or towards the end of last sprint there was a bug with the Face Touch ML model not working properly at all. So pretty much the entire sprint Aron's focus was around finding a solution to the Face Touch detection with machine learning. After spending few hours unsuccessfully looking for any information on the issue Aron considered dropping machine learning model. However, he decided to redo the entire Activity Classifier ML process from scratch. Getting the data took considerable amount of time specially because he decided to include standing face touch data for this iteration. Next issue Aron ran into was have an easily accessible resource to train the model due to not having high enough graphics on his personal computer. Finally after getting the model and implementing it he ran into the issue of the prediction output resulting in inconsistent results. For some runs the model returns the probability percent properly and sometimes it always outputs NaN - not available number. The reason for this is still unknown but some thoughts are that it could be issue with the build, Apple watch's OS version, and how/where model processes the machine learning. Aron concludes that the issue is definitely not due to the model or its implementation though because when the instance of the run is working properly, the ML model and its implementation detects and counts face touches from sitting and standing positions properly, with a slight lag for the probability to settle down sometimes.

Karan

## Projected Progress:

Mitchell

Jessica 

Aron

Karan

## Burndown Chart Update:



## Teamwork Reflections:

Mitchell

Jessica

Aron

Karan

## Conclusion:

Sprint 5