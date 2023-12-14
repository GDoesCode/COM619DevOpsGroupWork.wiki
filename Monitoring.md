For the monitoring of the Mapping Application initially we looked into the use of Grafana and Prometheus through docker, however due to some issues that occurred with using Grafana and Prometheus through docker, we looked for alternative methods to monitor the application, which lead to us using an external application for monitoring.

Through some research of multiple applications an application called SolarWinds seemed the best option due to being user friendly and providing a variety of monitoring options including healthscore, metrics and alerts. The other options for external monitoring including Site24x7, UptimeRobot, StatusCakes had very limited actions regarding monitoring, with some only able to ping the application and determine if it was running or not.

After adding the data of the website to SolarWinds the monitoring application was able to consistently ping the website with five-minute intervals and gather a response and due to us not having the service up at all times it was also able to record errors where the service was down. SolarWinds also provides a health score for the running application, which gave real-time insight to the overall health and performance of the application. Furthermore, based on the availability of the service SolarWinds generates alerts if the availability drops.

For future development we would hope to implement web actions too ensure the functionality of the service.

## Images
Shows the overall health, which shows that the application is up and running, also shows the overall availability and whether the ping request was successful, for this instance 27 were successful and 3 were not.

![Health2](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91725485/1d33bf68-f309-4b48-8057-9268bc8ce38f)

SolarWinds provides graphs of the data including the error rate of the ping requests and the services healthscore.

![error rate graph](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91725485/6225df93-6ddf-4c65-95bf-ecf725f7fccc)
![Health Graph](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91725485/d97ca08e-2ab2-4d2e-b0ae-7490a1f4a88d)

An alert is generated when the service is not running.

![Alert](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91725485/d195f313-c4b1-4264-a285-d9020629d140)