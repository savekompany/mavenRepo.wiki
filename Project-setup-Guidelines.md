## Sample project setup

This project has been designed to introduce you to j2ee, maven, springs, git, version management. 

### Technology stack (Prerequisite)

**Following softwares and tools are mandatory for the application.** Please get these softwares installed, set environmental variables before start working on project.

+ Eclipse kepler/JUNO
+ Tomcat 7
+ Maven
+ Git plugin for eclipse
+ m2e (maven to eclipse) plugin for eclipse
+ gitBash (git) (https://git-scm.com/downloads)

####Steps to checkout the project from git hub

+ Go to eclipse -> right click on project explorer and click on import project
+ Select projects from git and click on next. select URI.
+ On next page enter following URL in URI field
        https://github.com/savekompany/mavenRepo
+ Enter username and password (i will share it over email.) and click next.
+ On next page you will get a branch named MASTER. Select Master and click next.
+ On next page it will ask you for a local git repository location. Enter the location or keep the default one and click next. (The location which you entered will serve as your system git repository)
+ Select "Import existing project" and click next
+ Select the project and click finish.

_**Congratulations. You have successfully imported the project.**_

This is basic template which will give you an idea about maven, springs, git hub, and version management. Please go ahead and modify the code.

### How to build the project
+ Open command prompt and Go to the git directory location where you have checked out the project
Issue following commands.
     
     "mvn -e clean package"
+ check the log on your cmd screen. It will generate a war file in TARGET directory.
+ Deploy the war file on tomcat and use this URL to check the  output
      http://localhost:8080/powerDistribution

### How to PULL, commit and push the code

Either you can do this through Eclipse ot Git Bash

**From Eclipse**
+ Right click on project -> Team -> Synchronize workspace. Synchronize window will open.
+  On Synchronize window you can see all the incoming and outgoing changes.
+ Click on "PULL" icon to pull the incoming changes made by other developer. (Always perform this step before start working on development or Change request).
+ Click Commit to commit your changes in local repository. Do not forget to click push which will push your changes to remote repository. Enter the user id and password, if required. (will be shared over email.)

**From git bash**
+ Open git bash which you have downloaded installed on your system as mentioned in prerequisite section.
+ Navigate to your project git directory where you have checked out the project. Use the following commands.
        
      + git pull origin master  (used to pull other developer's change) 
      + git commit -m "specify your commit message here"     (used to commit your changes to local repo)
      + git push origin master      (used to push the changes)


**Note:- Please use this as a reference for all future project setup **



_**Regards**_
_**Amrit**_
