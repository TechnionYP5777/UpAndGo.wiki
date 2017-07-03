## Overview
In this page I will write my input on the usage of the application as a new user.

## Installation Experiences
~~1. Installing GClouds - Done~~

~~2. Installing Cloud Tools for Eclipse - Done (These two first steps took 30 minutes)~~

~~3. Installing GWT Eclipse Plugin - Done (End of first hour)~~
 
Apparently I was trying to install version 1 instead of version 2 - the order in which it appears in the wiki should probably be version 2 above version 1, to prevent this kind of confusion…
The good news - the new version doesn’t require installation! So no harm done :+1: 

## Experimenting with the application
First off, trying to use as anonymous user.
* The UI is very fluent, good job!
* When changing semester before making any changes, the warning message pops up. This is probably intended, but a nice enhancement would be checking if there are unsaved changes and only then issuing the warning if it is needed.
* Searching courses - it seems like there is some kind of string comparison algorithm because it also suggests courses that are not exact match (e.g. searching for 234113 returns 134113, 234112 etc.).
* There’s a bug where changing semester doesn’t clear selected courses box - opened an issue on github.
* Reported a bug with test dates of courses that remained between semesters, probably relates to the previous bug.
* Generating schedules is intuitive, easy and looking good :)
* When pressing “Build Schedule” the is no indication that the schedule is being calculated and when it is done.
* A minor visual bug - most buttons stay in “pressed” state after pressing them (appear a bit darker and with a black frame around it), which make you think the website is stuck. I don't think there's need to open an issue about it considering it is very minor.
* As mentioned [here](https://github.com/TechnionYP5777/UpAndGo/issues/351), the user is not aware that the constraints algorithm works as "best effort" and it would be expected that a relevant warning would pop up when there are no matching schedules. On a second thought, because you probably want to keep showing the results even if some constraints are not satisfied, maybe you could list the unfulfilled requests of each schedule in a drop down or something.
* The constraints screen is a bit overloaded - A minor change that could make it more compact is replacing the checkboxes of manual lessons with another default entry in the drop-down menu, called "no constraint" or something similar. A more general solution, in my opinion, is clearing this whole menu, and letting the user press on a plus sign to add a constraint, where they will be asked to choose the constraint type and then the constraint itself. Kind of like adding and removing items in a list.
* As an anonymous user, the "save schedule" appears as usual but when clicked an error appears (which is understandable since you save schedules on a user basis). I think a better approach would be either eliminating the button completely when not logged in, or even better making it greyed out and unclickable with a hint on mouse hover which says the user must be logged in to save a schedule.
* Same for exporting schedules.
* Another enhancement for exporting schedules - exporting to a file which can be downloaded and then uploaded to the site again on a later time, for users who don't want to use their Google account.

Now trying as a logged on user:
* Reported a bug about wrong hints showing up - [here](https://github.com/TechnionYP5777/UpAndGo/issues/356)
* Reported an issue with schedules - [here](https://github.com/TechnionYP5777/UpAndGo/issues/357)
* Saving a schedule works as expected.

Overall, I think this is a very good project :+1: 