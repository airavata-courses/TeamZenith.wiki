## **Microservices**

The monolithic application was divided into two parts:
* TeamZenithGatewayUI: This service contains all UI specific components and it is independently deployable. It also supports user management along with Oauth2 token Management. The communication is handled by making  HTTPS POST request to REST services handled by AJAX.
* GatewayAPI: This service act as an endpoint for functionalities like OAuth token generation, user authentication,  Job related services and Database services.
<br>We designed it this way so that all the main services(GatewayAPI) can be accessed by any client irrespective of the UI.
<br />
<br />

### Architecture:

![](https://github.com/airavata-courses/TeamZenith/blob/master/download.png)
<br />
<br />
A separate VM is being used for running our database using AWS RDS so that impact to database will not have any impact on Gateway service API’s.</br><br>
We have not used any third party tools for the communication purposes, one of the reasons is that we didn't find a compelling requirement as of now to implement this since we have only two services in our project. In future we would really like to use this in our project.</br><br>
Services are independent to each other so if one service fails the other services won't be impacted. Since our GatewayAPI is independent so this can be deployed on multiple instances, so if it fails on one instance the service will still be available on other nodes. The project has a modular design  and therefore addition of a new service would not involve any architecture changes. For adding a new service you just need to add the appropriate REST API to the controller and make the corresponding UI changes.</br><br>
We have not implemented the load balancer but since we have used Apache Tomcat, we can always use its functionality to do load balancing whenever required. https://tomcat.apache.org/tomcat-5.5-doc/balancer-howto.html
We can have additional services for database and Oauth2 authentication. This would ensure database and user authentication can be used as separate entities.</br><br>
Increasing the number of services will make it necessary to implement a third party tool like Zookeeper, RabbitMQ and an inter-service communication mechanism. Also all the additional services would have to be independently deployable.
We have not extended CI - CD from Milestone-5 to Milestone-6. We intend to implement this into Milestone-6.</br>
