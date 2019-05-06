# Welcome to the yukti-backup-scheduler wiki!

### Technology Stack
***

* Spring boot 2
* Quartz Scheduler
* Spring Cloud Microservices
* Netflix Eureka OSS
* JAVA 8


### UI Backup Scheduler Fields
***

### Schedule backup

**Hourly Policy**

* Every 1h - 23h drop-down
* Starting date picker
* At 1 - 12 spinner 0 - 59 spinner AM- PM spinner

**Daily**
* Every 1 - 365 days input 
* Starting date picker
* At 1 - 12 spinner 0 - 59 spinner AM- PM spinner


**Weekly**
* Every Mon-Sun drop-down with checkbox
* Starting date picker
* At 1 - 12 spinner 0 - 59 spinner AM- PM spinner

**Monthly**
* Days 1-31 (multiple values with comma separated) input box
* Every Jan - Dec drop down with check-boxes selected all
* Starting date picker
* At 1 - 12 spinner 0 - 59 spinner AM- PM spinner

**On Demand**

### Python Rest API
***

* GET a list of backup jobs
* GET policies list
* POST Trigger backup
* GET App config list
* POST Create a cron job for a backup job
* PUT Update backup history 


### Backup Scheduler Microservices
***

