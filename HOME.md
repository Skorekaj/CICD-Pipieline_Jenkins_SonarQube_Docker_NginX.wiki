## Ci/Cd Pipeline Project - Automatic Code Publishing.

![](https://github.com/Skorekaj/Project-CICD_Jenkins_Sonar_Qube_Docker_NginX/blob/main/Screenshot%202024-06-24%20at%2016.02.50.png?raw=true)

### Description:
In this project i'm creating an on-prem Ci/Cd Pipeline for automatic testing and publishing of code to a web server. I'm making use of GitHub, Jenkins, Sonarqube and NginX all deployed using docker images. 

### How it works:
Developers create and work on the web app using GitHub and when they publish/commit the code, a GitHub webHook notifies the on-premise Jenkins docker instance that a commit have taken place.
Jenkins pulls the repository down and passes it to the SonarQube docker instance, which automatically checks the code for vulnerabilities and code smells. If it passes, Jenkins will publish the code to the docker NginX webserver instance which makes the changes accessible on the web server.  

### Details:
Further details can be found in the ReadMe file in the code section: https://github.com/Skorekaj/Project-CICD_Jenkins_Sonar_Qube_Docker_NginX

http://tiny/?eG19O