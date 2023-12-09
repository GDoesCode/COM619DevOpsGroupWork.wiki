# Project Workflow

### Project Kanban Boards

Within our project we utilised two Kanban boards. One Kanban board which was our main primary Kanban board which included all the tasks that we were working on and we can view the status of each task within the Kanban swim lane to see the progress off the ticket. We were also able to add and view comments on each task to see if there was any issues or blockers that were halting the progress off the ticket.

### [Main Kanban Project Task Board](https://github.com/users/GDoesCode/projects/1)

Alongside our Main Kanban Project Task Board, we utilised a simple Kanban board that just had 3 sections To Do, In Progress and Done, we utilised this requirements board just to keep up with the progress off each project requirement that was stated in the assessment brief in this project, nearing the deadline of this project, project manager Danny Agha started implementing priority on each project requirement to make sure the team was building the 
best and near completion off the application closer to the deadline.

### [Requirements Task Board](https://github.com/users/GDoesCode/projects/2/views/1)

## Collaboration work

At NodeNinjas alongside using GitHub to visualise the flow of our projects through Kanban boards, we also utilised GitHub for collaboration on the project and the application code itself. 

Within the Mapping Application Repository we had a branch called "Application" which was the default main branch that housed our running and working Mapping Application. We then created and utilised individual branches for any developmental or operational tasks that were being undertaken for the application within this project. 

![Branch Images](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/accd0a81-ba82-4e8c-9760-e4957ad8757c)

For example in this image above you have the Application Branch which is the default branch, and you have the various branches that the team works on such as Danny's Test branch which was used to build his tests case when testing the application. 

When a developed feature or functionality has been successfully developed, completed and working, the team would do a pull request from that branch and merge it into the Application branch so that the default branch that holds our application will have that new developed functionality added to it from the merged branch. 

Pull requests were utilised to optimise seamless collaboration when developing and testing new functionality, our testers were able to create pull requests on the developers branch to merge their changes with their testing branches so that their testing branches are up to date with the application's new functionality ready for them to test it.

For any pull requests that were not causing any change to our main default Application branch we decided to no place rules or restrictions, thus allowing us easily and no hassle involved to update our branches with any changes for seamless and effective collaboration when developing and testing the application.

However we did enforce pull requests to be reviewed before merging if they involved merging into the Application branch forcing changes to that branch, this was to make sure that any changes to our Application default branch were reviewed properly so that we are incrementally improving the application instead of breaking it.

![Reviewing Pull Requests into Application Branch](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/9dffafe6-981d-403c-9f6c-d6212c87ce05)
This image shows the rules that we set in place where where pull requests going to the matching branch which is the Application branch must be approved before they can be merged.

It was the team's responsibility to look at fixing any merge conflicts that arose whilst attempting to pull request from any branch.

For communication whilst collaborating online we utilised Microsoft Teams to communicate day to day through text communication and on Mondays we utilised Teams to organise Scrum sessions in video/voice calls.

## Working in Sprints

Within NodeNinjas we worked in 3 sprints to produce a final deliverable. Managing the sprints was the teams Project Manager / Product Owner, Danny Agha. along with Scrum Master, Josh Clarke.

Every Monday and Thursday we conducted our scrum meetings either over Microsoft Teams or face to face at the University to discuss progress and potential blockers on tickets in the task boards. We often had sidebars to present new functionality to the rest of the team. The tasks discussed and worked on within each sprint was as follow:

### Sprint 1
The first task for the team was to get a basic application working locally, then handing it over to our deployment member to tweak it and get it up and running within Azure. Luckily, developer Muhammad already had a basic working application he'd created as part of another project. 

This included: 
* Logged in user functionality, where a user can log in to edit or add a new point of interest.
* Users can search for and edit points of interests using the map feature embedded on the site. 

After being handed to Josh, he was in constant communication with Muhammad and Danny to discuss errors and possible bug's that occurred.
A working application was run up on Azure, which then allowed Josh to begin working on the next steps: Launching the application through Docker and adding OpenSSL to use a self signed certificate, enabling the application to run using HTTPS.
Deployment was done through Docker and creating a HTTPS environment was completed during this sprint with only a couple of minor bugs that Muhammad was able to find and resolve quickly.

#### Sprint 1 Additions:
 - Basic working map application produced
 - Logged in user functionality within the application
 - Application deployed on Docker within Microsoft Azure
 - Application deployed using OpenSSL, allowing it to use HTTPS

### Sprint 2
Muhammad continued to work on the application during this sprint. He had converted the original application's database which was SQLite to MySQL along with fixing any bugs that may have occurred as a result of the move to cloud based deployment between minor incremental changes. Also added during this time was the use of sessions so a logged in user would remain logged in if they left the site then came back. 
This extra functionality was then passed to Josh who set up MySQL within the Microsoft Azure environment and was able to work closely with Muhammad and Danny to ensure the latest deployment version would work correctly. 
Any issues that occurred as a result of this new functionality were swiftly handled by Muhammad and Danny who worked together to fix the issues before pushing them up to Josh.

While Muhammad and Josh were working on the application and deployment, Danny started working on Testing by building integration and unit Tests with Selenium to test the features and functionality of the application automatically.

#### Sprint 2 Additions:
 - Session based login system added to the application
 - Original application's database which was SQLite converted to MySQL
 - MySQL Database set up and deployed with the application in Microsoft Azure and Docker
 - Created Unit and Integration Tests using Selenium to test front end features and functionality of the mapping application.

### Sprint 3
Within our final sprint, Muhammad continued to work through bug fixes found during deployment and was able to integrate admin user functionality which allows an admin to edit and delete a point of interest where a normal user would not be able to. This final major functionality addition was implemented into the Microsoft Azure environment and works correctly when deployed.

Muhammad and Danny would collaborate together in making the application responsive and well presented for mobiles and desktop use. They also tested the responsiveness and presentation on mobiles through UAT testing on their personal mobile devices and also inspecting through google chrome's mobile view.

Danny started working on the documentation for the application, Danny applied Apache licence to all source code of the application and applied it to the project repository itself, wrote up a GDPR policy informing our users how the application uses personal data and how the application is compliant with UK GDPR practises and policies, finally Danny started writing up documentation for the project's repository GitHub Wiki.

To wrap up the final sprint review we concluded with a live demonstration of our application and supporting documents to some interested contributors to garner some feedback.

#### Sprint 3 Additions:
 - Admin users and admin user functionality added to the application
 - Apache Licensing added to the application
 - GDPR Policy written and added to the application
 - GitHub Wiki documentation added alongside the application
 - Mobile application functional and responsive
 - Demonstration of live application and supporting documentation.






