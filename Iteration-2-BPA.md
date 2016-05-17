##Iteration goals:
BPA - Basic Profile and Activation. <br> 
The main goal of this iteration is to develop the profile, and build the basis for the data base for all the options the user will use: skills, colleges, degrees etc. The profile page will be improved and designed as the user logs-in his user, and Things should be more nice and good-looking. The main work the user will see is the profile page. But from behind - a lot of work for founding the basis of the data base, which the company team will also use.

###Use cases:
Among the work "behind the scene" as was mentioned, those use cases will be handled:
* Activation.
* Profile semi-uses-cases. <br>

You can see the full list of our use-cases in our [SRS](https://github.com/moria0525/MadeinJLM-students/blob/master/docs/se-srs-madeinJLMstudents-V1.1.pdf) page 3.

###Retro prespective - goals and results:
* All goals achieved.
* We had a problem of time - due to Yom haatzma'ut and Yom Hazikaron, and due to Yoad's reserve duty in the middle of Iteration.
* By all team work, the gaps were filled and the job is done for this iteration.

##Roles:
Master SCRUM
Team

#Issue Management:
[Issue Board](https://huboard.com/moria0525/MadeinJLM-students/)

[Iteration 2 Issues](https://github.com/moria0525/MadeinJLM-students/milestones/Iteration2)

Issues before Iteration 2 : 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20before%20itration2.png">

Issues during Iteration 2: 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20during%20itration%202.PNG">

Issues after Iteration 2: 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20after%20Itration%202.JPG">

##Tests:
Was taken during the iteration while writing and coding.

##Points Summary:
* Data build - programming languages - 3 points.
* Data build - skills - 3 points.
* Data build - degrees - 3 points.
* Data build - colleges - 3 points.
* Uploading files class - 13 points.
* Profile editing - 8 points.
* Change activation status - 5 points.
* Saving data in class Student - 5 points.
* Activation mail - 2 points.
* General DB handling - 8 points.
* Upload profile picture - 8 points. <br>
Points summary: total 62 points.

##Refactoring
Change Activation-Status button functionality was only to change the user status in the Data Base from "Looking for a job" to "Not looking for a job" and backwards.
Due to brainstorming our team made with the customer, we decided to exploit the button to learn about the reason why the user wants to un-activate his account. Consequently, when changing the status from Active to Non-Active we added a Pop-Up menu, so the user has to choose the reason why he is Un-Activating his account. The reasons will be saved in DB for future analysis.   
During development, We had problems with "Change activation status". Problems can be divided to "smells" according the refactoring list:

|       | Smell                  | Description               |Refactoring |   
|-------|------------------------|---------------------------|---------------------------------|
|   1   |Large class             | app.js file was too large |Another directive file was added |
|   2   |Uncommunicative Name   | A controller was called "my_controller" at the time, not understanding the purpose later |Changing it to the purpose it fulfils. |
|   3   |Dead code             | Un-needed controller | Erasing |



##Links
[UML modeling](https://github.com/moria0525/MadeinJLM-students/wiki/SDS#2-uml-modeling) <br>
[Wanted behaviour](https://github.com/moria0525/MadeinJLM-students/wiki/SDS#behaviour) <br>

##Client connections:
There are regularly meetings taking place, you can see them [here](https://github.com/moria0525/MadeinJLM-students/wiki/SRS#record-of-communication-with-client)

##Iteration Summary:
- Demonstration: <br>Click the picture<br>
[![Demonstration](https://img.youtube.com/vi/l5naBH8PvWQ/0.jpg)](https://www.youtube.com/watch?v=l5naBH8PvWQ)

##Next Iteration:
[[Iteration 3 PES]]