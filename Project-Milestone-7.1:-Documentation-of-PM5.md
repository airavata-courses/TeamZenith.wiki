Continuous integration (CI) is a software engineering practice in which isolated changes are immediately tested and reported on when they are added to a larger code base. The goal of CI is to provide rapid feedback so that if a defect is introduced into the code base, it can be identified and corrected as soon as possible. Continuous integration software tools can be used to automate the testing and build a document trail.
Continuous delivery and Integration go hand in hand. It is a software development discipline where you build software in such a way that the software can be released to production at any time.

There are a plethora of CI tools available currently and after careful review, the selection had to be made between Jenkins and Travis CI. Following are some of the reasons why we had chosen Travis CI over Jenkins:

* Travis is easier to setup compared to Jenkins. The server is hosted for the end user and thus it is maintenance free.
* Travis is also one of the most popular CI tools.
* It was identified that Travis can be easily configured on GitHub and that too with the addition of a simple configuration file.
* Even though Jenkins provides ample integrations, it was identified that Travis CI fits better for a simple architecture like the Science Gateway project that we have developed. 

Initially Github was successfully integrated directly with AWS code deploy using webhooks. Later Travis and S3 were introduced , so that proper Devops process (CI → CD) can be integrated. AWS RDS is being used for storing our data. An initial attempt was made to install SQL within EC2 but there were challenges in setting up  the port. And for running the web application tomcat server has been packaged within the war file. This approach helped us in running our web apps server on the HTTPS port 8443.
Webhook(Travis) was enabled in Github for doing build and generating a war file. A travis.yml file was added to our Milestone-4 code. This .yml file contains the script that travis will use to generate the .war file and zips it which is then pushed to AWS Code deploy and s3-bucket(repository→airavata-courses/TeamZenith). An appspec.yml was also added which contains the information regarding installation of application on ec2 server.
The current deployment process is :	
> <br><center>Github → Travis → S3 → AWS Code Deploy</center></br>
<br><b><u>
Team’s discussions:-
</b></u></br><br>
https://github.com/airavata-courses/TeamZenith/issues/49 </br>
<br>
https://github.com/airavata-courses/TeamZenith/issues/42 </br>
<br>
https://github.com/airavata-courses/TeamZenith/issues/43 </br>

