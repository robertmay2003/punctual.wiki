# Punctual (name in progress)
Punctual is an alarm app that understands the importance of location. There are multiple ways location can be important for an alarm, such as an alarm alerting you when you have to leave to arrive somewhere on time, or letting you know how long you have to get ready before you leave. Punctual has these features built in, and allows you to customize each alarm.
​
## Audience
Anyone who needs to get places on time can benefit from this app. This includes just about everyone: students, workers, parents, etc. Basic alarm clocks are flawed in their ability to help you wake up for work or get ready for a meeting. Setting an alarm clock will alert you at a specific time, but knowing that specific time is an impossible task. You might know when you need to be somewhere, but you can't know how long it will take you to get there and how long it will take you to get ready in advance. Punctual can help with that. Rather than just alert you at a preset time, Punctual understands how long it will take you to get somewhere, and alerts you when you have to leave or start preparing to in order for you to arrive at your destination on time. More options for map based alarms are built in and easy to access. For alarms to help you get places, Punctual is  
​
## Experience
A user opens the app when need an alarm to remind them to be somewhere, and they select the best alarm type for their situation and set up the location and times.

# Technical
## Models
A class will most likely be needed for each type of alarm. The alarms should also be saved to your phone. Separate classes might be needed for the displays of each type of alarm when they go off, but they will probably not be necessary. Other than subclasses for view controllers and table views, I think the alarm classes are the only ones required, although more may come up during development.
​
## Views
A user opens the app and they see a list of their current alarms (However, if the user opens an app while an alarms is going off, it will continue to do so until they hit the snooze button or dismiss the alarm). They can choose to delete, edit, or create new alarms. Deleting an alarm will prompt a confirmation, and editing an alarm will take the user to a page similar to alarm creation, where they are able to change the information they originally entered. If a user chooses to create an alarm, they will see a table view with the built in alarm types. Selecting one will reveal a description of the alarm and what it is best for to help the user make the right choice, as well as a button that will take the user to the alarm creation screen. Each built in alarm will have a special creation screen which allows the user to enter information that can modify the specific alarm type. Some of these features that would be changed are:
- location: Of course, the location is important for a location based alarm
- time: The time that you must arrive at the location
- mode of transport: How you will be getting there (for getting time it takes to arrive)
- margin: The amount of time before the alarm would normally go off that you would like the app to alert you
- repetition: whether the alarm should happen once or happen daily
- notification repeats: As the iOS built in alarm clock alarm is not available for other apps to use, the best way to alert users is by sending a notification. The user has the option to control how many times the notification is repeated.
- custom message: Message that comes with alarm
- max time: the maximum time an alarm can wait for the location to trigger the alarm

Each built in type will have its own creation screen, and that means its own set of these modifications. Some might need more, and some of these attributes don't apply to every alarm. These attributes are just a summary of the attributes you might be expected to set or change.

The list of alarms will be a table view, which will need a new view for the cells as well. A view will be required for the alarm screen (where alarms that are going off are viewed) as well. The next view will be the selection for alarm type, which will appear like a table view with similar cells, but each cell will be different, and a table view would be inefficient in this case. The last 3 views are for alarm creation and editing. They will all be similar, but they will have important differences. They will also appear with a cell like order, but they will not need a table view. However, they will probably need a scroll view to assure that everything appears on the page.

The completed list of views is:
- Activated alarm view
- Alarm table view
  - Alarm table view cell
- Alarm type selection
- Edit/create alarm (time from location)
- Edit/create alarm (distance from location)
- Edit/create alarm (set time)

![First page of sketches](https://drive.google.com/open?id=0B8QNntBLnAJwUHVISmdiU21vQVZseDFJYXg0bC12Y0VKRnI4)
![Second page of sketches](https://drive.google.com/open?id=0B8QNntBLnAJwNk1YTUg0ejVmNjREcmQ3cTV1QWxoNGU1UEdR)

​
## Controllers
As usual, one controller will be needed for each view. However, the edit/create alarm view controllers may inherit from a edit/create alarm class that has everything that the 3 classes have in common.
​
## Other
I will need to use the Google Maps SDK for iOS to embed maps in the app. I will also need to use the Google Maps API to measure the time it would take to get from one location to another. The app will heavily rely on google maps, but needs only a small amount of features from the API and SDK, so I will likely make a helper/service class/struct that takes care of both.
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Build alarm creation
- Build alarm display
- Build functionality for at least one alarm type
- Store alarms on device
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Finish alarm functionality if not already complete
- Add text and instructions where needed
- Improve alarm display
- Implement notifications
- Look into implementing music playing from app when it is in the background
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Add color and font
- Add icons (and maybe custom sounds)
- Take small formatting advice from user tests
- Improve alarm display