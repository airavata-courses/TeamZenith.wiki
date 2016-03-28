# Team Zenith Information Management System for Milestone 4

Our design includes three tables:
* TZ_USER_DATA
* TZ_USER_JOB_INFO
* TZ_JOB_DATA

The description is as follows:
* TZ_USER_DATA: This table holds the user specific information and is primarily identified by the UserId.
* TZ_JOB_DATA: This table is primarily identified by the JobDataId and holds information specific to a certain JobId. All the user input job parameters are stored in this table.
* TZ_USER_JOB_INFO: This table holds the mapping between the UserId and JobId. Every data access from the user table to the job table has to pass via this table. The database diagram for this information metadata system is as follows:

![Database diagram](https://github.com/airavata-courses/TeamZenith/blob/Milestone-4/GatewayApp/TZ-page-001.jpg)
