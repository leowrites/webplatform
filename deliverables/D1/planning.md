# morLAB

## Product Details
 
#### Q1: What is the product?

A full-stack Django application that serves as a front-end UI for an API engine that runs morPOP simulations on the backend and stores the data in a database system.</br>

Goals:
* User friendly UI for the customers to submit simulation jobs, review previous jobs, and share results with peers.
* Out-of-box analytics for simulation jobs.
* Seggregation of the Django app from the container(s) that run the simulation model.
* Secure authentication and access management for users.
* The capability to run the application both on cloud platforms and on-premise.</br>

Milestones:
* Application architectural design, database ER diagram, and UX prototype.
* Full implementation of the application for on-premise.
* Full implementation of the application on AWS cloud.</br>

Requirements:
* Seggregation of the container(s) that run the simulation model from the django application.
* Secure authentication.
* Users should be able to grant access (share) to their simulations to other users.
* CSV export option.
* PDF export option.
* Modern minimal flat UX design.
* Real-time feedback (e.g., streaming simulation logs from both std out and std err) form UI while jobs are being executed. 
* Notification system for users to let them know about the status of their jobs (completed, in-progress, failed).
* Well-structured database schema with appropriate normalization practices.
* MySQL database system.
* UI must be mobile responsive.</br>

Prototypes:

<img src="mockup.png" width="1000">

<img src="covasim.png" width="1000">

#### Q2: Who are your target users?

TODO

#### Q3: Why would your users choose your product? What are they using today to solve their problem/need?

TODO

#### Q4: What are the user stories that make up the Minumum Viable Product (MVP)?

* Read-Only User Stories
	* Access to Completed Simulations:
		* As a read-only user, I want to log in to the system so that I can access a list of previously completed simulation runs.
		* Upon logging in, I need the ability to open and review any simulation runs that I have permission to access.

* Admin User Stories
	* Dashboard Access:
		* As an admin, I want to log into a comprehensive dashboard to view metrics such as the number of completed and ongoing simulations, receive new messages, and browse through a list of previous simulations for in-depth review.
	* Metadata Creation, Reading, Updating, and Deletion (CRUD):
		* As an admin, I need to create, read, update, or delete parameter configurations that define unique scenarios for our simulation models (e.g., different vaccination strategies, social distancing policies).
		* I want the flexibility to input and modify parameter sets using the user interface and the capability to upload files for batch updates.
		* Access to a library of template metadata files is essential for efficient parameter setting.
	* Simulation Job Submission:
		* As an admin, I want to select a parameter configuration set, specify the required resources and the number of simulations, and submit the job for processing.
	* Simulation Job Monitoring:
		* For effective debugging, I need the ability to monitor ongoing simulation jobs, access detailed information about them, and review their log files.
	* Simulation Job Analytics (Post-Completion):
		* After a simulation job is completed, I want to be redirected to a specialized dashboard where I can engage with a suite of statistical analysis tools.
		* These tools should enable me to review the results on a macro scale, break down the data by autonomous health authorities, and provide micro-level individual analytics.
	* Comparison of Simulation Jobs:
		* I want the ability to select sets of completed simulation jobs, choose specific metrics of interest, and evaluate whether the differences between these jobs are statistically significant.

#### Q5: Have you decided on how you will build it? Share what you know now or tell us the options you are considering.

TODO

----
## Intellectual Property Confidentiality Agreement 

You will only reference the work you did in your resume, interviews, etc. You agree to not share the code or software in any capacity with anyone unless your partner has agreed to it.

**Your partner cannot ask you to sign any legal agreements or documents pertaining to non-disclosure, confidentiality, IP ownership, etc.**

----

## Teamwork Details

#### Q6: Have you met with your team?

1. One of our members grew up in Czech Republic.
2. One of our members was an All-State swimmer in Illinois. 
3. One of members flew their two cats from Canada back to China.

We will be doing a team lunch in the week of Jan 29th, where we will be able to see each other in person for the first time.
Playing a multiplayer golfing game: 
![image](https://github.com/csc301-2024-s/19-morLAB/assets/75044178/d79db55b-8857-412d-914a-2fc347159024)

#### Q7: What are the roles & responsibilities on the team?

| Name | Role | Description | Motivation |
|--------------|----------------|---|---|
| Justin | Backend/Infrastructure | Working on Django backend, cloud, and DevOps tools  | Having worked in both frontend and backend, Justin prefers backend. The infrastructure aspect is extremely exciting, as he has a lot to learn on the cloud & infrastruct re side.|
| Jason | Frontend | Working on UI/UX | Jason is a preferred frontend engineer, he's extremely experienced in it and can make the most out of his contributions with it.|
| Max | Backend/Infrastructure | Working on Django backend, cloud, and DevOps tools | Max is interested in working on backend and infrastructure because he is interested in learning a new tech stack, as well as his prior experiences using some of the languages that we will be using on the backend side. |
| Juan | Frontend & PL | Working on UI/UX, in charge of creating tickets for everyone, but we will be discussing tickets as a group | Juan is an experienced frontend engineer, and prefers it to backend. He's also interested in taking on a more leadership role within the team that he hasn't done in a formal setting before.|
| Pierre | Frontend & Communication Officer | Working on UI/UX, and acting as main communication liaison with our partners | Pierre is also an experience frontend engineer, and having been a Project Lead on a project before, he has experience communicating with stakeholders and is perfect for the role of communication liaison. |
| Leo | Backend/Infrastructure | Working on Django backend, cloud, and DevOps tools | Leo has worked in both frontend and backend, and is well-versed in both. He's particuarly intrigued by the unique backend that this project entails as one that is unlike any project he's worked on, and is very excited to work on this project's backend. |
 
#### Q8: How will you work as a team?

* When and where? Recurring or ad hoc? In-person or online?
	* Weekly standups online, but we might do in person socials before/after.
* What's the purpose of each meeting?
	* Mostly our meetings will be progress checkins and planning meetings. We will also be splitting our group into frontend and backend teams that will have meetings amongst themselves in order to plan next steps as well - which will then be shared at full-group meetings.
	* Other events could be coding sessions, code reviews, quick weekly sync meeting online, etc.

* You should have 2 meetings with your project partner (if you have one) before D1 is due. Describe them here:
	* Unfortunately, we were only able to have 1 meeting with our project partner before D1 was due. The minutes will be attached in the appropriate folder.

#### Q9: How will you organize your team?

* Our artifacts will include:
	* The Linear page, which will contain the task board as well as milestones.
	* Meeting notes, which will be taken in our Notion page, then exported into a PDF and pushed into the CSC301 repository.
	* Other supporting documents
* Task Tracking and Management
	* Use Linear for task board and task tracking. (give TA access)
	* Use Confluence for high-level milestones (our partner requires this)
   	 Each backend/frontend team will discuss tickets and what to be worked on, and synchronize on a weekly basis
* Task prioritization
	* We will rank tasks with four priorities: low, medium, high and urgent
		* low: contains tasks that are least urgent, and are non-blocking to other tasks.
		* medium: tasks next in-line after all high priority tasks are completed.
		* high: contains tasks that should be completed before any low or medium priority tasks are worked on. For example, a task is of high priority if it may block other tasks, or a task is of high priority if it must be completed before the end of the milestone, or a task is of high priority if it is a core functionality for the MVP.
		* urgent: tasks that must be addressed right away. For example, a hot fix that needs to be patched and deployed ASAP.
* How do tasks get assigned to team members?
	* Give time estimation and difficulty on each task, assign to each team member given their current workload.
	* For example, we can give time estimate for a task such as "10 hours", and a difficulty on the range between [1, 5]
	* This allows us to set expectaions for specific tasks, and how confident we feel towards them. It would allow each person to pick up a fair share of work, but also identify the tasks that are potentially more challenging, and may require more than one person to work on.
* How do you determine the status of work from inception to completion?
	* For milestones, decide what requirements is needed to mark the milestone as "completed"
	* For each requirement, if the requirement is large, break it down into smaller tasks. On GitHub issues(similarly for Linear), you can break a task down into smaller tasks using check lists. You can then link each smaller task to a issue/pull request. You can visualize how many small tasks are completed, and how many more needs to be complete for a big task to finish.
	* We would define few statuses for tracking:
		* Not started: the task is in the backlog and yet to be assigned
		* In progress: the task is currently being worked on
		* Blocked: the task is blocked by a task and no further progress could be made before the blocker is merged
		* Need review: the task owner as declared the task to be complete, and they required a code review and testing. If the reviewer requested a change, then the status is returned to "In progress"
		* Approved: the reviewer approved the code, and it's ready to be merged
		* Merged: the task is complete and merged

#### Q10: What are the rules regarding how your team works?
**Communications**
* What is the expected frequency? What methods/channels will be used?
	* Slack channels are monitored by partners but we are expected to strive to work as independently as possible. There is no expected frequency for communication over Slack.
	* Internally, the team members will use Discord groupchats and direct messaging for everyday communication that do not require the attention of the partners.
	* Communication officer will communicate online with partners on a weekly basis to given an update of the team's progress.
* If you have a partner project, what is your process for communicating with your partner?
	* Slack channels are used to ask quick questions or get clarification from partners.
	* Online meetings are used for the communication office to provide an update to the partner.
 
**Collaboration (Share your responses to Q8 & Q9 from A1)**
* How are people held accountable for attending meetings, completing action items? Is there a moderator or process?
	* We will have a set schedule for meetings both internally and with the partner. We are all expected to be available and to attend and we will ensure that we do not miss meetings in order to remain productive and uphold a professional image
	* We are responsible for updating statuses on each of our own tickets to ensure that we keep track of our progress internally, as well as allowing the partners to stay in the loop regarding our tasks and progress.
* How will you address the issue if one person doesn't contribute or is not responsive?
	* We will internally communicate with the individual to talk about their contributions and/or to bring up any concerns regarding their performance in an effort to rectify the situation. If there are extenuating circumstances leading to a team member's unresponsiveness then they are expected to inform the team.

## Organisation Details

#### Q11. How does your team fit within the overall team organisation of the partner?

* Our partner has a working simulation backend written in C++. Our web application (to be built in Django) is a brand new product that will communicate with the existing backend to generate data. Our web application will use the generated data to generate plots to display for the users.
* We are NOT responsible of modifying the C++ code.
*Our partner gave us access to a repository with a starter Django code and we will working on top of that. For the front-end we decided to use React and not Django templates.

#### Q12. How does your project fit within the overall product from the partner?

* Our product is meant to make the simulation tool more accessible to non-technical users and easier to use (i.e. by interacting with a UI instead of modifying text files and running an executable) by exposing the backend through a web application.
* The web application is to be on-premise and hosted on the cloud (AWS is our partner's recommendation).
* Our product is a first-step to building this product.
