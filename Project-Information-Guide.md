The following document provides a breakdown of useful information about the development details of the project such as the structure of the files, development process, tools and more. 


**PROJECT FILE STRUCTURE**
--------------------------

**READ.md** Contains information that would be beneficial to all users prior to usage. Information includes how to set up the required version of Python, running the project, etc.

**main.py** Contains the code that initiates the program, taking in user input and calling the parser. Only code dealing with user input should be included in here such as accepting commands from the user only to call _commands.py._

**textParser.py** Contains all the code needed to parse the data file. Data is parsed into course objects in here.

**course.py** Contains the custom data structure for the course object. The way courses will be pulled and structured from the parser will use this format. The main use for this file is to contain the objects structure and to be imported in other files.

**commands.py** Contains the code that structures the commands issued by the user All code related to manipulating or displaying the data from the parser goes here. This includes searching, sorting and exporting as well. The code written here will likely be called form main.py. No commands should be written in any other files.

**data.txt** This file represents a default example of the data to be imported and parsed. If the user does not provide their own file, _data.txt_ will be used instead.

**test_data.txt** The file is a separate data file used derived from _data.txt_ used during testing to fulfill specific scenarios.

**data.html** This file contains all the HTML text pulled from WebAdvisor containing the Winter semester course data. Needed to access availability and capacity.

**tests.py** Contains all the unit tests for the project. Only code regarding testing should be included in here.

**requirements.txt** This file is intended to be a list of requirements the user needs before using the project.

**scraper.py** The main script built to pull/scrape data needed off of WebAdvisor.

**navigate.py** Works in conjunction with _scraper.py_ to navigate through the pages on WebAdvisor and access the page where the data will be retrieved from. 

**htmlparser.py** This file accepts _data.txt_ and parses the HTML contents in order to access availability and capacity for each course. The values are summed up for all sections of a course and allocated into the main data structure containing all course data. 





**RUNNING THE PROJECT/USER INPUT**
----------------------------------
Once you have successfully cloned the repository and pulled from master should be set to run the project. Call **python ./main.py data.txt** (or which ever version of python you are using, and whichever data file you'd like you use) to run the code. 

The program will then proceed to parse all the data and upon success will present the user with a welcome message including how to use the application. If you ever require additional help or understanding for how to use the commands, type 'help' for a detailed description of the format and allowed parameters for each command. 

The HTML parser is run on setup when _main.py_ is run just like the text parser where it will run whichever HTML file is currently available in the file directory. To call the scraper and HTML parser for fresh data, the user must enter the command "scrape". This will launch _scraper.py_ and a new browser window will open navigating through the scrape process. Upon completion the program will output "HTML parsing complete." 

All interaction with the application thus far is through text in the terminal.


**DEVELOPMENT PROCESS**
-------------------

Sprints begin **Tuesday at 8:30am and end the following Tuesday at 8:00am**. All work is to be completed and submitted by then.

After each class meeting at 8:30, the team will follow up with a **Sprint Retrospective** for the previous week. These meetings will take place during an assigned time slot by Greg on either the same Tuesday or Thursday of that week. In these Retrospective meetings the Team Leader will present a walkthrough of how the previous sprint went, including details on the development (code, documentation & testing), participation and demoing the software. 

Also following the weekly class meetings at 8:30am on Tuesday, the team will meet for **Sprint Planning** for the new week. These take place on **Tuesdays at 4:00pm weekly**. In these sessions the team will brainstorm issues and tasks to be handled for the new sprint. Tasks may also be assigned to team members during this time to ensure an even distribution of tasks for each member. 


**DEVELOPMENT TOOLS USED**
-------------------------
- Python 3.7+
- Gitlab
- Microsoft Teams
- Gephi 

_(Any additional tools should be listed here)_


**SOURCE CONTROL**
--------------

We will be using the Issues->Boards for tracking all our tasks throughout each sprint. When starting a new task, be sure to assign it to yourself if not already done. Move your task from "To Do" to "Doing". 

If your task requires coding, create a branch for that issue. Multiple issues should not be included on the same branch if possible. Be sure to make frequent commits to the issue branch to prevent any loss of code. 

When an issue is completed, if the issue is large enough, create a new merge request on Gitlab that requires one team member's approval. This is to ensure that all code pushed to master is complete without potential errors. Be sure to let the team know if you are waiting on a merge request approval. Fill out any documentation and testing needed for your particular task. Once another team member has approved your code you can proceed with merging to master. 
To avoid merge conflicts, try to always have the most up to date version of master at all time 

Make meaningful commits with meaningful titles. If possible, include the issue numbers of the issues you are working on in your commit messages. 

**Note:** For each new sprint, our master branch becomes a new branch named after that sprint. (I.e. on sprint 3 our master branch is sprint3) 

**COMMUNICATION**
-------------

We are on Microsoft Teams. There we use the chat feature as our main method of communication and for planning and holding team meetings.