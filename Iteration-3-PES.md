##Iteration goals:
PES - Profile Editing and Statistics. <br>
The main goal of this iteration is to develop the profile fields - adding and editing, and to give the feeling of a real acting application, that holds data-base and connected. Plus, we will deal with the statistics for how many viewers, why a students is de-activating etc. <br>
List of goals:
* Editing profile
* Profile fields
* Saving data in DB
* Statistics - how many watched my profile
* Start working on skills

###Use cases:
Among the work "behind the scene" as was mentioned, those use cases will be handled:
* Reports.
* Complete all profile semi-use-cases. <br>

You can see the full list of our use-cases in our [SRS](https://github.com/moria0525/MadeinJLM-students/blob/master/docs/se-srs-madeinJLMstudents-V1.1.pdf) page 3.

###Retro prespective - goals and results:
* After new re-evaluation, all goals achieved.
* One of our team member was out for military service, and had an absence of one week. All the rest of the teams continued working.
* Some issues were postponed to 4th iteration: dealing with skills, recommendation in profile, due to the complexity of work.
* Career portfolio was cancelled, due to not necessity. Every thing the user would like to add as portfolio, there will be an option to add links, and to add a link to linked and github, so there will not be a need to hold big storage.
* Adding languages to student was postponed to next iteration, due to complexity and to several familiar issues with skills adding, that will take place in next iteration - the most complex feature in profile editing.

##Roles:
Master SCRUM
Team

#Issue Management:
[Issue Board](https://huboard.com/moria0525/MadeinJLM-students/)

[Iteration 3 Issues](https://github.com/moria0525/MadeinJLM-students/milestones/Iteration3)

Issues before Iteration 3 : 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20after%20Itration%202.JPG">

Issues during Iteration 3: 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20during%20itration%203.PNG">

Issues after Iteration 3: 

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/docs/issues%20after%20Itration%203.JPG">


##Tests - Unit tests:
Tests were taken, by checking the submission of the data wanted in database and the behaviour of the browser. <br>
There are no unit tests in php by TDD, therefore we are checking ourselves by editing the profile locally, on local host using XAMPP, each of us in his computer, if the data is being saved in the DB.

##Points Summary:
* Statistics - 13 points.
* Editing data in student table - 3 points.
* Delete or add "Career portfolio" to Student - 3 points.
* Delete or add recommendation to Student - 5 points.
* Delete or add languages to Student - 5 points.
* Delete or add skills to Student (a) - 5 points.
* Profile development - 8 points. <br>
Points summary: total 42 points.

##Code Review
* Think-Smart: [Code Comment](https://github.com/moria0525/MadeinJLM-students/commit/b7bd563d149d69a3d4ff55cc0cd327552387813c)
* moria0525: [Code Comment](https://github.com/moria0525/MadeinJLM-students/commit/41002130a0babdedd6585662ace9d14c812bc961)
* Dor-H: [Code Comment](https://github.com/moria0525/MadeinJLM-students/commit/59080ee0c60fe83cc45a138582fd011672f74372)
* alonshmilo: [Code Comment](https://github.com/moria0525/MadeinJLM-students/commit/c5a7bca7801c014e44e80920b25573f6e0b11660) <br>
[Code Comment 2](https://github.com/moria0525/MadeinJLM-students/commit/c795cee09a12410885dbad96d63a28cfb9613856#commitcomment-17786936)
* sh00ki: [Code Comment 1](https://github.com/moria0525/MadeinJLM-students/commit/20d404a6b174e9f65526f133b046bf293f239132) <br>
[Code Comment 2](https://github.com/moria0525/MadeinJLM-students/commit/f96caabf34668f71ae3dfb1754f1578908c0bffa)


##Refactoring

While developing, we had to clarify the fields for the user. Things were initially written in an unclear language and there were fields that were un-clear of their purpose. So we changed the language into a correct one, and erase the un-needed fields, so that the user won't have the dilemma what those fields are, and maybe won't have the will to fill in the profile because it's too large.  
During development, We had problems with Admin code. Every time we tried to add code for admin user, it ruined the views. So we added things one by one, and in the end things worked. But there were dead code that we handled.   

|       | Smell                  | Description               |Refactoring |   
|-------|------------------------|---------------------------|---------------------------------|
|   1   |Duplicated Code             | There are duplicated code in the repo |Another look for finding and deleting duplicated codes |
|   2   |Uncommunicative Name   | Names in the html page were changed so that users will know what is the meaning |Names were changed |
|   3   |Dead code             | Un-needed code for admin | Erasing |


##Links
[UML modeling](https://github.com/moria0525/MadeinJLM-students/wiki/SDS#2-uml-modeling) <br>
[Wanted behaviour](https://github.com/moria0525/MadeinJLM-students/wiki/SDS#behaviour) <br>

##Client connections:
There are regularly meetings taking place, you can see them [here](https://github.com/moria0525/MadeinJLM-students/wiki/SRS#record-of-communication-with-client)

##Iteration Summary:
- Profile is working.
- You can add your details and write anything you want in "summary".

##Next Iteration:
[[Iteration 4 SMF]]