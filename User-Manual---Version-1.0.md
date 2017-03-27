## Up & Go
Welcome!<br>
This user manual will be your guide of how to use Up & Go scheduling program in order to create the best weekly and academic schedule suited for your needs.<br> 
Being a student in the Technion is hard enough and current scheduling program available for students' use are too simple or over-complicated for most students and requires their valuable time.<br>
Up & Go is a free, easy to use, automatic scheduler designed by a team of Technion's students in order make the weekly planning a bit more easier.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/main.png)
## Installation 
[See installation instructions page](https://github.com/TechnionYP5777/UpAndGo/wiki/Installation-instructions)

## Course selection
### Picking a course
First step is to select your courses from the list of courses.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/courseList.png)<br>
In order to choose a course you can double click the course -or- select it and push 'Insert' button.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/insertCourse.png)<br>
### Searching and Finding a Course
There are several ways to find a course:
1. You can filter the courses' list by faculty by pressing the bar under the list and pick the desired faculty. The list will now present only courses from this faculty.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/faculty2.png)
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/faculty1.png)<br>
2. You can use the search bar above the list by typing either the course number -or- the course name and pressing enter.
* The search term is not strict, you can type just part of the number/name.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/searchBar.png)<br>

### Chosen courses
After selecting your courses they will be added to the chosen course list above the general list of courses. From this inventory the schedule will be constructed.<br> 
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/chosenCourses.png)<br> 
Removing courses from the list is possible by selecting the course and pressing the 'remove' button.<br> 
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/removeCourse.png)<br>
You can save the courses in the list for further use by pressing the 'save' button at the bottom of the window.<br>
![](https://github.com/TechnionYP5777/UpAndGo/blob/master/images/saveChosen.png)<br>

## Generate schedule
After completing the chosen courses' list, the next step is to generate schedule.<br>
Pressing to 'build schedule' will present in the main window of the program one of the schedule that the algorithm has succeeded to assemble.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/schedule.png)<br>
* You can also see the number of all possible schedules (in the image, the program was able to build 38 different schedules).<br>
* It is possible to navigate between the schedules by pressing the navigation buttons 'next'\'prev' or clear the displayed schedule. 
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/scheduleNav.png)
  
### Adding constraints
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/cons1.png)<br>
At this version, there are 4 constraints from which the user is free to choose from in order the customize the schedule to fit his/her needs.<br>
#### Free days
By ticking the box the program will try to maximize the number of free days in the schedule.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/free%20days.png)<br>
#### Dead time
By ticking the box the program will try to minimize the ammount of dead time between courses during the day.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/windoe.png)<br>
#### Start and finish times
These features allow you to set the start and finish times of your classes. All you got to do is to tick the relevant box and set the desired time to start your day or the time to finish it.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/startfinish.png)<br>

**_IMPORTANT - THE PROGRAM DOESN'T GUARANTEE FULL COMPLIANCE WITH THE GIVEN CONSTRAINTS, IT WORKS BY BEST-EFFORT METHOD SO IF IT IS NOT POSSIBLE TO GENERATE SCHEDULE THAT IMPLEMENTS ALL OF THE LIMITATIONS, IT WILL DISPLAY THE NEXT POSSIBLE SCHEDULE THAT CONTAINS MAXIMUM AMOUNT OF CONSTRAINTS_**

### Saving schedule
After building the schedule, you can save it so you can come back to it every time you'll open the program.<br>
To do so, all you need to do is to press the 'save schedule' button near the build button.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/saveschedule.png)<br>
* Another option is a pop-up window that will appear when you'll exit the program, and it will ask you if you want to save the current schedule. Press 'Yes' to confirm the save.<br>
![](https://raw.githubusercontent.com/TechnionYP5777/UpAndGo/master/images/exitwindow.png)<br>
 
## Technical support
If you encounter any problem during your work with the system, please contact us in the 'Issues' section on this repository. 