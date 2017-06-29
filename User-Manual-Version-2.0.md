## Up & Go
Welcome!<br>
This user manual will be your guide of how to use Up & Go scheduling program in order to create the best weekly and academic schedule suited for your needs.<br> 
Being a student in the Technion is hard enough and current scheduling program available for students' use are too simple or over-complicated for most students and requires their valuable time.<br>
Up & Go is a free, easy to use, automatic scheduler designed by a team of Technion's students in order make the weekly planning a bit more easier.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/emptysched.png)
## Installation 
The program doesn't require any installation, simply click on the next link and you're already there - [Up&Go](https://upandgo-168508.appspot.com/)
## Sign In
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/signin.png)<br>
In the upper right-hand of the window you will find a sign in button.<br>
If you choose not to sign-in, you will be able to use our program as usual - pick courses and build a schedule, however you will not be able to save any information. Once you close the window all of your data will not be saved.<br>
Signing in will grant you the option to save your schedule for further use every time you'll come back to the site.<br>
The authentication system is via your google account. Up & Go will not use any of your personal data, it's used just for the sake of storing the schedule that you've build.
## Semester selection
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/semesterpick.png)<br>
Next to the sign-in button you can pick the semester for which you want to build the schedule.<br>
**Note**- once you switch semester a small warning will pop that will alert you that any unsaved information will be lost.<br>
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/userManual%20v2/final%20version/semsterWarn.PNG)
## Course selection
### Picking a course
First step is to select your courses from the list of courses.<br> You can choose a course by double-click on it -**Or**-
 by pressing the little green 'insert' button next to the course name.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/coursePick.png)<br>
The course will be removed from the list and will be shown in the chosen courses' list above.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/courseSelection.png)<br>
### Searching and Finding a Course
There are several ways to find a course:
1. You can filter the courses' list by faculty by pressing the bar under the list and pick the desired faculty. The list will now present only courses from this faculty.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/facultyOpen.png)
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/facultyMain.png)
2. You can use the search bar above the list by typing either full or partial course number / course name.
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/searchmain.png)<br>
* The search term is not strict, you can type just part of the number/name.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/searchname.PNG)
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/searchnum.PNG)
### Chosen courses
After selecting your courses they will be added to the chosen course list above the general list of courses.<br>
Removing a single courses from the list is possible by double- clicking the course -**Or**- by pressing the little red 'remove' button next to the course name.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/removeCourse.png)<br>
You can clear the list from all of the courses by clicking on the blue 'remove all' button under the list.<br> 
From this inventory the schedule will be constructed.<br> 
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/userManual%20v2/final%20version/chosencourses.png)
## Exam schedule
Selecting course from the courses' list will create a display of its exams dates in a convenient bar under the schedule table.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/examsgeneral.png)<br>
A yellow square indicates the exams dates and each green square between the dates represents a day without exam (for example, in the image above you can see that there is an exam in 234247 on 7.7 and 4 days after it there is an exam in 234267).<br>
In a case of 2 or more exams that takes place on the same day, the program will present a red square.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/examCollision.PNG)<br>
## Generate schedule
After completing the chosen courses' list, the next step is to generate schedule.<br>
Pressing to 'build schedule' will present in the main window of the program one of the schedule that the algorithm has succeeded to assemble.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/buildSched.png)<br>
* It is possible to navigate between the schedules by pressing the navigation buttons 'next'/'prev' or clear the displayed schedule.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/schednav.png)<br>
### Adding constraints
At this version, there are 4 constraints from which the user is free to choose from in order the customize the schedule to fit his/her needs.<br>
By Clicking the 'Define constraints' button a new window will appear showing the various options.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/defineconstraints.png)<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/constraintswindow.PNG)<br>
#### Free days
By ticking the box the program will try to maximize the number of free days in the schedule.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/freeDays.PNG)<br>
#### Dead time
By ticking the box the program will try to minimize the ammount of dead time between courses during the day.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/minwindows.PNG)<br>
#### Start and finish times
These features allow you to set the start and finish times of your classes. All you got to do is to tick the relevant box and set the desired time to start your day or the time to finish it.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/startfinish.PNG)<br>

**_IMPORTANT - THE PROGRAM DOESN'T GUARANTEE FULL COMPLIANCE WITH THE GIVEN CONSTRAINTS, IT WORKS BY BEST-EFFORT METHOD SO IF IT IS NOT POSSIBLE TO GENERATE SCHEDULE THAT IMPLEMENTS ALL OF THE LIMITATIONS, IT WILL DISPLAY THE NEXT POSSIBLE SCHEDULE THAT CONTAINS MAXIMUM AMOUNT OF CONSTRAINTS_**

### Saving schedule
After building the schedule, you can save it so you can come back to it every time you'll open the program.<br>
To do so, all you need to do is to press the 'save schedule' button near the build button.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/dep_branch/images/userManual%20v2/saveSched.png)<br>
 
## Technical support
If you encounter any problem during your work with the system, please contact us in the 'Issues' section on this repository.

**_THANKS! WE HOPE THAT YOU WILL HAVE A GOOD TIME USING OUR PRODUCT_**
