Continuous integration (CI) is a software engineering practice in which isolated changes are immediately tested and reported on when they are added to a larger code base. The goal of CI is to provide rapid feedback so that if a defect is introduced into the code base, it can be identified and corrected as soon as possible. Continuous integration software tools can be used to automate the testing and build a document trail.
Continuous delivery and Integration go hand in hand. It is a software development discipline where you build software in such a way that the software can be released to production at any time.

There are a plethora of CI tools available currently and after careful review, the selection had to be made between Jenkins and Travis CI. Following are some of the reasons why we had chosen Travis CI over Jenkins:

Travis is easier to setup compared to Jenkins. The server is hosted for the end user and thus it is maintenance free.
Travis is also one of the most popular CI tools.
It was identified that Travis can be easily configured on GitHub and that too with the addition of a simple configuration file.
Even though Jenkins provides ample integrations, it was identified that Travis CI fits better for a simple architecture like the Science Gateway project that we have developed. 

Initially we successfully integrated Github directly with AWS code deploy using webhooks. Later we introduced Travis and S3 , so that we can integrate proper Devops process (CI → CD). We are also using AWS RDS for storing our data. We tried installing SQL within EC2 but we faced challenges in setting up  the port. And for running the web application we have packed the tomcat server within our war file. This approach helped us in running our web apps server on the HTTPS port 8443.
We enabled webhook(Travis) in Github for doing build and generating a war file. We added a travis.yml file to our Milestone-4 code. This .yml file contains the script that travis will use to generate the .war file and zips it which is then pushed to AWS Code deploy and s3-bucket(repository→airavata-courses/TeamZenith). We also added a appspec.yml which contains the information regarding installation of application on ec2 server.
Our current deployment process is :	
<br><center>Github → Travis → S3 → AWS Code Deploy</center></br>
<br><b><u>
Team’s discussions:-
</b></u></br><br>
https://github.com/airavata-courses/TeamZenith/issues/49 </br>
<br>
https://github.com/airavata-courses/TeamZenith/issues/42 </br>
<br>
https://github.com/airavata-courses/TeamZenith/issues/43 </br>

