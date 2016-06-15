# Project Inception and Planing

Our app is one side of a system that finds job for students. This application differs from others in that the student won't be able to see the jobs, just build a profile with ability to add Resume, Career portfolio, recommendation and all the relevant data.
The companies will have a big Data Base with profiles of students that search for job with all the data they need to find the most suitable employee for them.
Features:
* Activation button for relevance (looking for a job right now or not)
* Who watch my profile? Push notification of companies that watch my profile.
* Expose watch, number of companies that watched your resume/ Career portfolio
* Messages system: a message from a company that interested in you and job interview reservation.

### Developing
Link to initial statement of work: [SOW](https://github.com/moria0525/MadeinJLM-students/blob/master/docs/idea.pdf)

### Product features
This is initial features of the application:
* Sign-up
* Sign-in
* Activation
* Adding resume
* Adding recommendation
* Adding career portfolio

### Risks management
|       | Risk                  | Severity   |Probability | Response                                                           |
|-------|-----------------------|-------------|----|--------------------------------------------------------------------|
|   1   |Lack of Knowledge      | 3 |2| Make a pre-work to check the technical knowledge|
|   2   |Lack of time and waste | 3 |2| Working with a schedule and monitoring the work time|
|   3   |Customer requirements unclear | 3 | 2 | Setting a meeting with the customer in the beginning of the project and during work sessions |
|   4   |Developing the wrong software functions|2|3|Mission analysis, Organisation surveys                     |

Legend: 
* Severity from 1 (low) to 3 (high).
* Probability from 1 (low) to 3 (high).

### Development Environment
In this project we will use html, css, javascript, angular.js, node.js for server. This project is developed in parallel to another team that is developing the application for companies. In a joint work with them, we will decide how to develop and and what to use, what exact role every team will have.

### Product distribution
The project will be distributed in [azure](https://azure.microsoft.com).

### Code Sharing
The project will entirely be posted in github, [in this site](https://github.com/moria0525/MadeinJLM-students)

### Tools
<a href="http://www.uml.org/">
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/nodejs.png" width="100px" height="50px" />
<a href="http://www.w3schools.com/">
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/html5-css3-js-logo.png" width="100px" height="50px" />
<a href="https://nodejs.org/en/">
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/AngularJS.jpg" width="130px" height="50px" />

### Environment

Brackets <br>

<a href="http://www.brackets.io/">
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/brackets-editor-logo.jpg" width="50px" height="50px" 
<br/>

WebStorm <br>
<a href="https://www.jetbrains.com/webstorm/">
<img src="https://github.com/moria0525/MadeinJLM-students/blob/master/WI.jpg" width="50px" height="50px" />
<br/>





to copy to dev man

### Risks management
|       | Action                  | Description   |Page | 
|-------|-----------------------|-------------|----|
|   1   |Sign up      | Sign up to the site, with your name, password and a unique e-mail. Of course you'll have to confirm your password |/login|
|   2   |Sign in      | Sign in to your account with e-mail and password, in order to view and edit profile  |/login|
|   3   |Forgot password      |Reset your password by getting an e-mail to you registered e-mail |/reset-password|
|   4   |Change password      | Change your password to a new one, using your mail and your current password. Of course you'll have to confirm it |/change-password|
|   5   |Change status      | Change your status by clicking the button. The options are: looking for a job (green) and not looking for a job (red). When switching to "not looking", a pop-up menu will be open and the user will submit his reason for the change |/profile|
|   6   |Edit profile-item      | By clicking the wanted field/picture, the user can edit that field's content or change his profile picture. Also, upload or delete a CV file.  |/profile|