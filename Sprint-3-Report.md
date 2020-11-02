Prepared by: Jessica Ricksgers, Mitchell Piazza, Karan Tamang, Aron Sunuwar

## Intended Progress:

During this sprint, Mitchell projected to get the sound analysis working when the user raises their hand up to their face so it can detect something basic like a cough or a sneeze. He wanted to get the basic machine learning algorithm implemented inside the code and work on making a very great training model later. He also wanted to work on getting the watch to continue to track the movement when the screen is off but the application is still running.

Jessica's plan for this sprint was to continue working on push notifications for the app, and have them both location based and user editable. 

Aron's goal for this sprint was to research ways to improve the current face touch detection and implement it to the app. The initial idea was to look at Apple's Core ML framework to implement machine learning on the motion data and to detect face touch using the machine learning model. Aron also intended on getting the watch to continue tracking while the screen goes off as well as setting up the database and integrating it to the app.

In this sprint, Karan intended to monitor the user's geographic region. He wanted to get the basic function such as if the user is out of the home. Using the home address, he wants to create geofence so that watch will know if the user's current location is within the created geofence region. He also wanted to implement if the user is nearby public/risky places.

## Progress Reflection:

Mitchell believes he made great progress. He took a lot of time to get the machine learning algorithm implemented into the code and it works great. Once a face touch is recognized, a streamed audio starts and it will compare the audio to the machine learning program and see if it can detect a cough. This is exactly what he wanted to get done, training the model and implementing it into the code. He also started to work on the tracking when the screen is off but took a break and Aron picked up the task and did a great job. He thinks that his progress this sprint was great considering it was mostly just speculation to see if this could even be done. He is happy with the progress made during this sprint.

Jessica believes the team is getting some great progress on the project. she finished a skeleton for the notification system so she can collaborate with Karan next sprint to incorporate location based notifications. 

Aron thinks that the project is going well so far. Each team member has been learning a lot on topics such as machine learning, location tracking, notifications and about Apple development. Personally, Aron believes that he achieved a lot with enabling background tracking through HealthKit workout sessions and adding it to project settings, and also implementing machine learning model using Core ML and Create ML. He is disappointed that the machine learning model doesn’t seem to improve the face touch detection as much as he hoped, but he believes that with more datasets the model could be better. Overall, despite the challenges faced during this sprint Aron believes that the team made good progress.

Karan believes he made decent progress on this sprint. Countering different issues, he is able to get few features for this sprint. He planned to implement the user's proximity to the geographic region, but unfortunately, this feature does not work with the watch app. It will be in a todo list and will implement if we make an ios companion app. In the alternative, he uses the user's home address to calculate the distance from the user's current location. The home address is entered manually because we don't have a database created yet.

## Problems Encountered:

Mitchell encountered a problem where all of the audio files he was using to train the machine learning algorithm weren't being accepted by createML. Even though the example Apple used had used the same files that Mitchell was, it still wasn't working. He had to get around this by trying various methods of importing the audio files. First he tried to just download them from a website and that didn't work. Then he tried to convert them to a different file extension but to no avail. Finally what ended up working was taking a YouTube video of a sound effect such as a cough and converting it to an mp3 file and using that to train the data. this took a lot of trial and error as the createML process for sound is quite new. He also encountered problems implementing it into the code but after trial and error he eventually got it.

Jessica didn't encounter any major problems, she just needs to lean on her team to test her progress since she doesn't have a apple watch. She also had to switch gears with notifications since we cannot track movements 24/7. so she will be focusing on location next sprint.

In the beginning of this sprint the greatest challenge for Aron was the busy schedule with midterms, projects and assignments. After his schedule finally cleared up he was able to start working on researching Core ML and Create ML for machine learning models, while he was conducting his research Aron realized that he had to get the background motion tracking working for when the screen sleeps. Aron picked up this issue from Mitchell and was able to get it done, but due to the lack of relevant recent resources on Apple documents completing this problem took longer than expected. The next problem that Aron encountered was when he wanted to create an activity classification machine learning model using Create ML, his current graphics didn’t meet the requirements in order to train the data set and output the ML model. Thankfully he was able to use a family member’s MacBook and get the ML model. The last problem that Aron encountered was that the information on integrating activity classification machine learning model using Core Motion data is very limited (only one reference found) and outdated. Eventually the machine learning was implemented into the app, however the accuracy is still not the best but this could be due not enough dataset used to train the model. 

Karan was very busy this sprint with midterms and other projects. After getting done with the midterm he started to focus on researching the geographic region. He found the apple document about 'monitoring the user's proximity to geographic regions'. He started working on it after finding the document that he was looking for. After working hours, there was a problem using frameworks. Later in the StackOverflow, he found out the user's proximity to geographic regions only works with ios. Apple document which I was using did not mention that it will only work with ios. I would not have to spend hours if it would have said it don't work with watchOS. 

## Projected Progress:

Mitchell's project progress is going to be to refine the machine learning algorithm for detecting sound and make it detect more noises. This is going to require much more data that he is going to have to get creative with obtaining. His current plan is to find more resources online or ask some of his team members for some audio of them scratching their head or coughing. Another thing Mitchell is going to do is instead of just telling the user that they coughed, he wants to implement some sort of counter to say how many times they coughed into their hand or into their arm.

Jessica plans to finish and polish the notifications for next sprint. this will include allowing notifications to be pushed based on location, allowing the user to create their own reminders, and incorporating the logo she created.  

For the next sprint Aron plans on implementing the database because he wasn’t able to get to it this sprint and it looks like the other features do require a database. After that Aron will work on fine tuning the machine learning model for face touch detection.

Karan's projected progress is going to add more location-based features. Once the database is created, he will use the stored home address. He also planned to work on nearby places and risky areas and Jessica will use that to implement notification to remind the user to wear masks and etc.

## Burndown Chart Update:

![Burndown Chart Sprint 3](https://github.com/sunuwara/AppleWatchGestureTracker/blob/master/Images/burndownsprint3.PNG)

## Teamwork Reflections:

In Mitchell's opinion, the team is very good at staying in communication and knowing exactly what we need to get done. regardless of all of our busy schedules, he trusts that his team will get the work done that they say they will get done. We are having a great time just finding out what really is possible with the apple watch and everyone on the team understands that if a feature falls through because it isn't possible, then we can move on and not blame the person.  

Jessica thinks the team collaboration is going very well. she also notices that meetings with our sponsor are going much smoother now compared to the first two sprints. 

Aron believes that the teamwork is good so far. All the team members know what they are supposed to be doing and they regularly communicate. With the scope of the project being kind of open ended, the team is doing a great job finding out what works and doesn’t work. Aron thinks that although it is frustrating to work with how limited Apple’s resources on finding the specific details on some features are, he is happy that the sponsor gave a challenging project to work on because the entire team is learning something new each sprint. 

Karan thinks that the team is doing great. Especially, communicating with team members and sharing the progress and issues that each member have. Meetings with sponsor are going well. Overall, the team knows their task and they are working hard regardless of busy schedules.

## Conclusion:

Sprint 3 was very Successful. All issues for the sprint were finished even though it came close to the wire at the end. Mitchell trained a core ML model to detect sneezes and coughs. Aron has been working on implementing machine learning model for more accurate detection. Karan has been implementing location tracking so we can push notifications based on location and potentially track hot spots of cough by the user. Jessica has been creating a notification system to integrate with location detection.  
