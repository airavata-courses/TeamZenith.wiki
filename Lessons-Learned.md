Lessons learnt:
A monolithic architecture puts all of its functionality into a single process, which it then replicates across multiple servers, a microservices architecture puts its functionality into different processes, which are distributed across as many servers as the system requires. Microservices is a way of breaking large software projects into smaller, independent, and loosely coupled modules. Individual modules are responsible for highly defined and discrete tasks and communicate with other modules through simple, universally accessible APIs.
Monolithic application advantages:
Faster initial development. As there is only a single application, it is easier for developers to contribute in the initial phase of the development cycle.
Consistency in user interface patterns: Since there is only a single application, the user interface would be consistent across all flows of the application.

Drawbacks of Monolithic applications:
As the application grows, the code base also grows which may overload developer environments
Since the entire application is packaged as a single WAR, changing the technology stack can be a huge challenge.
If any single application or function fails, the entire application goes down. 
For scaling a monolithic application, the huge war has to be duplicated across multiple servers, which would consume the same amount across all the servers.
<br>
Microservices advantages:
It improves the fault tolerance of the entire application. Failure of individual services does not impact the entire application as a whole.
It is not dependent on a single technology stack. Each microservice can have its own technology stack.
Each service is independent and thus it is easier for developers to understand and contribute to the application faster.
<br>
Microservices disadvantages:
Microservices operates in distributed systems and distributed programs are always hard to design and implement compared to its counterparts.
Maintaining consistency across the several services is difficult as each service can have its own unique implementations.
A higher operational cost is demanded in terms of hardware as well as workforce.

<br><br>
If we were to implement the same project again from scratch, our project design would have been targeted at making microservices. We would focus on developing small independent modules which can be later on deployed as microservices. For example, the SSH connections could be a separate service on its own. Other candidates for independent services would be: Job monitoring and Job submission services.

