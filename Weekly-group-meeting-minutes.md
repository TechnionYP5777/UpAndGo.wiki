# **weekly meeting: monday @13:30 place: TBD (==to be determined)**

# 20/03/17 - Tanya
Project status overview and brainstorming on future tasks.

## Status:
Here we will write what each on of you did. Empty this time

## AIs for next week: (AI == action items)
* **Omri** :Prepare the wiqi  page. When doing so, keep in mind that its written for a potential client: it should first convince him to use your project and then provide a user manual. Look at what other teams did. (https://github.com/TechnionYP5777/SmartCity-Market/wiki) - **DONE**
* **Nikita**: Maven should be fully functional
* **Dan**: Break down all of the above ideas to smaller tasks. Divide all to 3 priorities: 
   critical, must, nice to have. - **DONE**
* **Dan**: Try to give time estimations to each task (in hours). For big/new tasks you may want to break it down to "study, implementation, testing" - **DONE**
* **koby** :Continuous Integration (CI)  should be up and running. Look here for reference: https://github.com/TechnionYP5777/SmartCity-Market/wiki/Continues-Integration-with-Travis:-Intro-&-Configuration - **DONE**
* **koby** :Code coverage should be up and running. Look here for reference: https://github.com/TechnionYP5777/SmartCity-Market/wiki/Integrating-Codecov-with-a-GitHub-project-%28Coverage-tool%29 - **DONE**
* **Nikita**: Go over the current code and document properly according to course guidelines. - **DONE**
* **Yaniv**: Generate a list of current labels, with explanation on each one (do this in a wiqi page) - **DONE**
* **Tanya**: get "ok" from Yossi regarding switching to web
  
  
  
  
# 27/03/17 - Nikita
Continuation of project status overview and brainstorming on future tasks.

## Status:
* Nikita - Documented all of existing code as required by course guidelines. Tried to set up maven. Encountered some issues with DB. Currently its not possible to run from maven, need to run from eclipce. Once the project moves to web, the issue will be resolved
* Dan - break down of tasks including prioritize and time estimations
* Kobi - made Travis work. Runs after each commit. Same for Code coverage. ~3 min after a commit an indication will appear next to it (pass/fail). Code coverage doesn't "ignore" specified code sections. Will continue looking into this for next week.
* Omri - prepared the wiki page + user guide. Installation instructions are still missing. Will be done till next time
* Yaniv - started working on extracting the data from UG instead from a rep file. Will contact UG to ask for R-access to their DB

## AIs for next week: (AI == action items)
* **Koby** : Code coverage - check if tests cover GUI.  - **DONE** (thanks to Yarden)
* **Koby** : Issue #202 add support for hardcoded constraints  - **DONE** 
* **Koby** : Write presentation of the project plan for the semester (take a look at Misc. section below). - won't do all of it this week since we need to decide about error management and etc. I think it should be done incrementally each week until the presentation time.
* **Yaniv** : Write mail to UG's administration and as read-only permissions to get information about courses from server (their DB). - **DONE**
* **Omri** : Add the requested pages to Wiki (take a look at Misc. section below) and study Google API for authentication.
* **Dan** : Install logging library.
* **Yaniv** : remove label "implementation" and "study" and "feature". add label "server". - **DONE**
* **Nikita** : learn about gwt and summarize it in Wiki.
* Update the list of labels you're going to use this semester as agreed on

## Misc.:
* Take a look at the page "Important dates" for dates of the forthcoming events.
* About Ionic: we most likely won't use it, as there is an alternative within gwt.
* About new issues: every issue should have one of the following labels: blocking, critical, must, nice to have. And at least one of the following: model, controller, view (GUI), testing, general (instead of infrastructure, not code related).
* About project plan presentation:  
About 8 slides. 1st slide - project background and general description. Remaining slides are about what we are going to do during the semester (i.e. new features).  
We have to be prepared for Yosi's questions about testing, error handling, logging, etc... We have to make up some exceptions or errors to simulate the writing to the system log (i.e. zero division, save empty schedule, etc...).  
We have to show milestones and what we are going to do between them.
* About logging (raw translation of Yosi's quote): "There are some approaches: the standard one is to find existing logging library and use it. There are some of them that are standard and convenient. You can as well implement something smaller of our own. There is my (Yosi's) implementation that you can steal: classes "monitor" and "fault" in Spartanization project".
* About coding standards:  
A. Code coverage: Define which new technology they use, list of packages to be covered and expected level.  
B. Testing: How to write tests, run them, etc. What's the expected code coverage and for which packages? Some packages may be excempt. Also describe a simple test procedure, e.g., mvn test.   
C. Install Me: Include which "mvn build"s should be done, instalation procedure, operation, web instructions, eclipse instructions, whatever is necessary.   

