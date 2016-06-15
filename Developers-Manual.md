#Developers Manual Page

###Code access
You can find and download in the code [page](https://github.com/moria0525/MadeinJLM-students)

###Summary of API options
|       | Action                  | Description   |Page | 
|-------|-----------------------|-------------|----|
|   1   |Sign up      | Sign up to the site, with your name, password and a unique e-mail. Of course you'll have to confirm your password |/login|
|   2   |Sign in      | Sign in to your account with e-mail and password, in order to view and edit profile  |/login|
|   3   |Forgot password      |Reset your password by getting an e-mail to you registered e-mail |/reset-password|
|   4   |Change password      | Change your password to a new one, using your mail and your current password. Of course you'll have to confirm it |/change-password|
|   5   |Change status      | Change your status by clicking the button. The options are: looking for a job (green) and not looking for a job (red). When switching to "not looking", a pop-up menu will be open and the user will submit his reason for the change |/profile|
|   6   |Edit profile-item      | By clicking the wanted field/picture, the user can edit that field's content or change his profile picture. Also, upload or delete a CV file.  |/profile|

###Project code
The code is managed on 'github', and written the following languages:
* HTML
* JS-Angular
* CSS
* PHP
* htaccess

###client side- angular
route, directive, services, controller

###server side- angular
route in htaccess, classes, API

###License
This code is open-source, under the copy-rights "Azrieli - Jerusalem Collage of Engineering".

###Directory structure and files in the project
The project is divided in to several folders, every folder had it's files:
* api-files
* core - all php files such as classes etc. 
* css
* img
* js
* uploads
* view - all the html files for angular
plus: .htaccess, index.html, api.php, index.html



```

├── api-files                     
   ├── Admin
       └──index.php 
   ├── General
       └──index.php
   ├── Student
       └──index.php
    └──index.html
├── core                  
   ├── class
       ├── Admin.php
       ├── API.php
       ├── Collection.php
       ├── Cookie.php
       ├── DB.php
       ├── DB_Action.php
       ├── DB_Table.php
       ├── Hash.php
       ├── LinkedCollection.php
       ├── Log.php
       ├── sendMail.php
       ├── Session.php
       ├── Student.php
       ├── User.php
       └── UserBase.php
    ├──config.php
    └── functions.php
├── css                     
    ├── directive.css
    ├── responsive.css
    └── style.css
├── img                      
    ├── 0919_jerusalem10[1].jpg
    ├── camera.png
    └── logo.png
├── js 
    ├── admin.js
    ├── angular.min.js
    ├── angular-animate.js
    ├── angular-animate.min.js
    ├── angular-bind-html-compile.min.js
    ├── angular-pageslide-directive.js
    ├── angular-route.min.js
    ├── angular-sanitize.min.js
    ├── LinkedCollection.php
    ├── app.js
    ├── app-directive.js
    ├── fuse.js
    ├── massautocomplete.js
    ├── ng-file-upload.js
    ├── ng-file-upload-shim.js
    ├── ng-img-crop.js
    ├── profile.js
    ├── student.js
    └── ui-bootstrap-tpls-1.2.4.js           
├── uploads                     
   ├── cv
   ├── profiles
       ├──default
   ├── Student
       ├──index.php
    └──index.html                   
├── view                  
   ├── directive
       ├── changeProfileImage.html
       ├── changeStatus.html
       ├── editSkill.html
       ├── profile-item.html
       ├── profile-picture.html
       └── upload-file.html
    ├──include
       ├── footer.html
       ├── header-not-connected.html
       ├── header-profile.html
       └── nav.html
    ├── activated.html
    ├── admin.html
    ├── admin-change-password.html
    ├── admin-login.html
    ├── admin-new-password.html
    ├── admin-reset-password.html
    ├── change-password.html
    ├── companies.html
    ├── home.html
    ├── login.html
    ├── new-password.html
    ├── not-us.html
    ├── profile.html
    ├── reset-password.html
    └──termOfUse.html 
├── .htacces
├── admin.html
├── api.php 
└── index.html                      

```



###Compilation & Running
There is no need in compiling and running, just entering the url. Also a recommendation is written in checking section on how to work.

###Checking
It is highly recommended to work with local host, such as XAMPP, to check yours changes before you commit it.
* #git clone 'our project'
* Import the Data Base to your local host.

###Bugs
* For bugs support please contact the [team](https://github.com/moria0525/MadeinJLM-students/wiki/Team)







