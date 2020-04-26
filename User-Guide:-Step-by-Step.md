# ASK LOCK
## Set up for localhost
1. Install Chocolatey (https://chocolatey.org/install) and open command line
    - if already installed, ensure your version is up to date. 
    - $choco upgrade chocolatey

2. Install Meteor
    - $choco install meteor
    - ensure proper installation
    - $meteor --version
        - which should return Meteor 1.7.0.5
        
3. Unpack Source code from https://github.com/ASK-LOCK/ASKLOCK/releases/tag/1.0
4. Navigate to /app folder and type in "cmd" in the file directory bar
5. Install libraries in your local directory
    - $meteor npm install
6. Run application
    - $meteor npm run start
7. Open browser (chrome preferred) to view use application (http://localhost:3000) 
---------------------------
1. Go to Local Host
2. Upon loading the home page you are greeted with the ASK LOCK logo. Click on the lock to start the login or registration process. Continue to step 3 to continue the registration process. If you have already registered, continue to step 4.
![home page](https://github.com/ASK-LOCK/ask-lock.github.io/blob/master/HomePage.png)
3. To register, enter a valid email and a password then hit submit, after registering you will be redirected to the Add Account page to begin using our service.
![Register page](https://github.com/ASK-LOCK/ask-lock.github.io/blob/master/Register.PNG)
4. The Add Account page is simple, simply type in the name of the account you are using. Example FaceBook, Twitter, Discord.. etc. Then type in your username for that account along with your password. Hit submit when you are done.
![Add account](https://github.com/ASK-LOCK/ask-lock.github.io/blob/master/Add%20Account.PNG)
5. To view, delete, or edit your account click on the ... button in the navbar. Click on edit to edit any field and click delete to delete the entire record of that account.
![List Account](https://github.com/ASK-LOCK/ask-lock.github.io/blob/master/Capture.PNG)
6. To log out, click on the icon at the top right then click sign out.