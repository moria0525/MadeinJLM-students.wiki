# SDS - Software Design Specification

## 1. Main Product Features & Capabilities

### Introduction Document Goals

According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.

This Document will describe the system architecture.

The goal of design page are:

* Preparation for the realization of our software.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Save coding cumbersome
* Realizing preparation clearly code
* Focus on the developments we should think about in advance, before we start coding.

In this document you will find several diagrams: Deployment diagram, CRC Cards, Class diagram and sequence diagrams.

### Capabilities:

|       | Main ability      | Description    | Risks                                                           |
|-------|-------------------|----------------|-----------------------------------------------------------------|
|1|Distribution|Using distributing platforms such as Microsoft Azure. This is the platform that we will use during the development, it can be a different one than what the organization will want in the future. |High|
|2|Sign-up|New users can sign up to the service using their e-mail. They will provide e-mail address, their name and a password they choose. In addition, the user will have to agree to terms of service. |High|
|3|Sign-in|User can sign in to their profile using their e-mail and the password they have chosen during the sign up session|High|
|4|Activation e-mail|While signing up to the system, an activation e-mail is being sent to the provided e-mail address, for confirming and activating the account.|High|
|5|Erase profile (admin)|An admin can erase the profile according to the organisation policy, or if there is a proof that the user has broke terms of use.|High|
|6|Upload files|User can upload files such as CV, recommendations etc. We must make sure that there are several types of files that can be uploaded, in addition to a virus check. There's also a size limit for uploading. | High |
|7|Change password|User can change the password if he wants.|Medium|
|8|Watch profile|User can Watch his profile|Medium|
|9|Edit profile (user)|User can edit his profile, add fields|Medium|
|10|Forgot password|User can get his password back if he forgot it.|Medium|
|11|Connection to madeinJLM-Company|Syncoronization with the server side.|Medium|
|12|Activation button|The activation button tells the companies if the user is currently looking for a job| Low |
|13|Erase fields|User can erase fields.| Low |
|14|Erase profile (user)|User can erase himself from the system.|Low|
|15|Delete files|User can delete files that he uploaded.|Low|
|16|Statistics|The system will provide statistics such as how much viewers for a profile, how much user found a job using the system.|Low|



### Related Documentation
* [SDS Review summary](https://github.com/moria0525/MadeinJLM-students/wiki/SDS-Review-Summary)
* [Team-Client conversation](https://github.com/moria0525/MadeinJLM-students/wiki/SRS#record-of-communication-with-client)

## 2. UML Modeling

* Deployment Diagram: Description of visualize the topology of the hardware and devices of system where the software components are deployed.

<img src="https://github.com/moria0525/MadeinJLM-students/blob/e7273530fa638417b261b988190ed7e3523fbbf8/UML-s/deployment%20diagram.png?raw=true">

* CRC Cards: show the class responsibilities and other classs connection.

<img src="https://github.com/moria0525/MadeinJLM-students/blob/e7273530fa638417b261b988190ed7e3523fbbf8/UML-s/CRC.png?raw=true">

* Class Diagrams: represent the object oriented view and classs asssociations of a system.

<img src="https://github.com/moria0525/MadeinJLM-students/blob/e7273530fa638417b261b988190ed7e3523fbbf8/UML-s/SDSUML.jpg?raw=true">

### Behaviour 
#####Sequence Diagrams : visualize the sequence of calls in sign in/sign up in our system.
* Sequence Diagram for Sign-in:

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/UML-s/SignInSequence.jpg?raw=true">

* Sequence Diagram for Sign-up:

<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/UML-s/SignUp%20Sequence.jpg?raw=true">

## 3. Persistence

* All the data will be saved on mysql DataBase.
* Data store structure:
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/UML-s/data-store-structure.jpg?raw=true">

## 4. Non-functional Requirements
* Verification will be by e-mail and password.
* The password Encrypted using MD5.
* The organization was based server Linux with WHM and Cpanel.
* The database should be quick.
* a simple interface that can be understood quickly.
* The system will work with MySQL database.
* The system will require the user when registering to agree the terms of use of the organization.
* The Registration to be free.



## 5. Risk Management
       | Risk                  | Severity   |Probability | Response                                                           |
|-------|-----------------------|-------------|----|--------------------------------------------------------------------|
|   1   |Lack of Knowledge      | 3 |2| Make a pre-work to check the technical knowledge|
|   2   |Lack of time and waste | 3 |2| Working with a schedule and monitoring the work time|
|   3   |Customer requirements unclear | 3 | 2 | Setting a meeting with the customer in the beginning of the project and during work sessions |
|   4   |Developing the wrong software functions|2|3|Mission analysis, Organisation surveys                     |
|   5   |Customer decided that is no longer interested in the project|2|1|Trying to explain the customer that the requirements are need to be on a long-term and that this software should service them for any years|
|   6   |Employment Law's|3|2|Understanding the law and to compose a "Terms of service" document that the users will sign during signing up |
|   7   |Exposure of personal information|3|3|Taking the necessary precautions during developing the software|
|   8   |Lack of development tools |3|2|Before the the iterations begins, make sure that the desired tools exists and is updated to the latest versions|
|   9   |Bad team communication|3|2|Getting to know each other before work begins|
|  10   |Bad communication with the other project team|3|3|Setting meeting along with the other team, together with the client and without|
Legend: 
* Severity from 1 (low) to 3 (high).
* Probability from 1 (low) to 3 (high).

## [6. User Manual](https://github.com/moria0525/MadeinJLM-students/wiki/User-Manual)

## 7. Initial Test Plan
This is an initial test plan. This plan will be change through the development process.

* Accessing from different browsers.
* Opening accounts from different positions.
* Editing the profile in different sorts of data.
* Uploading all types of files that are allowed.
* Erasing files, fields and the profile itself.
* Check the admin's ability.


</br>