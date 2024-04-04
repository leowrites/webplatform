# PanSim by morLAB

## Developer Documentation
If you are a developer working on PanSim (e.g. a future CSC301 student), please take a look at 
- [setup.md](https://github.com/csc301-2024-s/19-morLAB/blob/main/setup.md) for environment set up.
- [development.md](https://github.com/csc301-2024-s/19-morLAB/blob/main/development.md) for high-level details about how to develop the backend and frontend.
- [deployment.md](https://github.com/csc301-2024-s/19-morLAB/blob/main/deployment.md) for deploying the backend and frontend.

## Partner Intro
The Medical Operations Research Lab (morLAB) is a part of the Department of Mechanical & Industrial Engineering at the University of Toronto. morLAB focuses on developing operational research and artificial intelligence tools.

morLAB is directed by Professor Dionne M. Aleman. The project leaders of the PanSim project are:
* Faraz Khoshbakhtian (faraz.khoshbakhtian@mail.utoronto.ca)
* Nojan Norouzi (me@nojan.me)

## Project Description
Currently, morLAB would like to provide morPOP as a tool for epidemiologists, public policy-makers, and healthcare engineers to utilize. Most of the end users are non-technical. However, the current interface involves running the C++ simulation program in the console.

This poses 2 challenges.
1. Users may not have access to capable hardware to exploit the parallelized C++ program.
2. Users may not have technical knowledge to set up required packages (e.g. install MPI) on their machine to run pandemic simulation.

This makes morLAB's current interface extremely inaccessible to its end users. The objective of this project is to create PanSim, a full-stack Django application which will operate as a UI for utilizing morPOP. By providing a user-friendly UI while offering additional functionalities (e.g. authentication, authorization of jobs), the goal is to make morLAB more accessible to non-technical users.

## Key Features
Our application is made up of a frontend and a backend. Here are some of the features that have been completed by D4.
- Frontend
  - a login page
  - displays jobs that are readable by a user (i.e. jobs where the user is a reader or owner of the job)
  - allows users to create new jobs via configuration files uploads
  - connects to the backend
- Backend
  - provides a set of RESTful APIs for the frontend to implement the features discussed above
  - integrates with AWS
    - job configuration files are stored in AWS S3
    - jobs are ran on AWS Batch

In terms of MVP features (discussed in D1), we have completed the following
 * Dashboard for viewing recently ran/created jobs
 * User roles (e.g. as owner, reader) of a job
 * Secure Authentication
 * A well-structured MySQL database system for storing completed jobs and user information.
 * Mobile responsive UI and a modern minimal flat UX design

In D4, we mainly worked on non-functional requirements. There are several focuses.
- Frontend
  - Bug fixes
  - Polishing the frontend
    - adjusting button colors based on client's preferences
    - removing input fields for configurations that can be specified through configuration files (i.e. maintaining a single source of truth)
- Backend
  - Adjusting the Batch script to make job submissions more flexible (e.g. allowing users to specify a root file which contains information about where parameter files are found)
  - Modifying the script that writes simulation results to the database to avoid storing unnecessary data (after consulting the clients' opinion), thus optimizing database query performance and reducing storage costs.
- Infrastructure
  - Continuous deployment has been added in this deliverable to ensure the velocity of future development.

### Reflection of Key Features Completed
Overall, looking at the user stories suggested (see [our response to question 4 of D1](https://github.com/csc301-2024-s/19-morLAB/blob/main/deliverables/D1/planning.md#q4-what-are-the-user-stories-that-make-up-the-minumum-viable-product-mvp)), we have completed 6 out of 7 user stories. The one user story we did not complete is related to performing statistical analysis to compare the simulation results of 2 or more jobs. 

Overall, we believe that this is extremely great progress for various reasons.

1. **Robustness of Software**: The 6 user stories have been completed in an extremely robust fashion.
   - Specifically, non-functional requirements have been considered very carefully by the development team (as mentioned above when discussing changes made in D4).
   - For instance,
     - The frontend bug fixes and polishing makes the application more user friendly.
     - The backend adjustments to Batch script (though not visible to end users) make the application more user friendly as users have more freedom in creating their job configuration files.
     - The backend adjustments to scripts that write results to database are crucial for the backend to be highly performant and is also an important consideration from a financial standpoint.
   - Overall, this reflects the philosophy of our development team to ship robust features with high velocity.
2. **Expertise Limitation**: Our team's expertise lies in software development, not statistics nor pandemics.
   - As a team, we believe that it is crucial to recognize the boundaries of our team's expertise to deliver a high-quality product within the allotted time frame of 2 months.
   - It would not have been a good use of time to research about statistics or pandemics as it would have prevented us from completing other user stories that are at the core of the product we want to build.
3. **Role of Our Team within morPOP**: It has been well-defined since the beginning of the project that our team is responsible for building a wrapper around the C++ code to provide user-friendly interfaces and visualization for results.
   - Given the lack of ability to perform such statistical analysis with the client's existing C++ softare along with our lack of expertise (i.e. the previous point), we do not have the necessary skills or resources to tackle this user story.

## Accessing the Deployed Application
As mentioned, we split our application into 2 components, a frontend and a backend.

### Frontend
The web application (frontend) is deployed on Vercel at [https://morpop-pansim.vercel.app/](https://morpop-pansim.vercel.app/). 

### Backend Documentation
The backend is deployed on AWS ECS but this is not extremely relevant for testing purposes. With this said, the backend documentation is found at at [https://django.dev.pansim.ca/swagger/](https://django.dev.pansim.ca/swagger/)

## Testing Instructions / Demo
Here are various videos demonstrate core features of the application:
- D5 Demo: [https://youtu.be/UVQQ78EziWE](https://youtu.be/UVQQ78EziWE)
  - This demo mainly focuses of project introduction and application demo.
- D4 Demo: [https://youtu.be/HzpAXr3QQCg](https://youtu.be/HzpAXr3QQCg)
  - This demo mainly focuses on project introduction, application demo, tech stack discussion, and key learnings from CSC301.

The user credentials used for testing (this applies to both demos) is as follows:
- username: rajesh
- password: test123test

## Technical Discussions
This section mainly discusses how various components of our software is built, and explaining how we chose our technology stack. Note that this is also where we discuss the key learnings from each component of the software.

### Backend
- The backend was built using Django Rest Framework (DRF), a framework for developing RESTful APIs.
- **Reflection**: In retrospect, we chose to use DRF for various reasons.
  - Vanilla Django allows for separation of concerns by separating a Django project into various Django apps. This benefit of Django carries over to DRF. This has allowed us to separate the entities we are concerned with based on the ER diagram we created in deliverable 1.
  - It allows for minimal friction when merging changes in D2, only requiring changing some import paths (e.g. to have job's foreign key point to actual job configurations instead of dummy job configurations).
  - RESTful APIs are also a common way to ensure applications are stateless for scalability purposes.
  - ORMs are a great way to abstract away the details of working with a database. Without an ORM, we would not be able to explore new features at the same velocity we did.
- **Learnings**: Django and DRF are extremely powerful and offer features (e.g. cloud integration, and authentication) that simplifed backend development tremendously.
  - Cloud integration with S3 is extremely simple and we minimally interact with AWS boto3 SDK and instead, simply define some settings in our project directory to connect to our S3 buckets. Note that we still have to use AWS boto3 SDK to submit jobs to AWS Batch.
  - Django also supports JWT authentication (by installing a few Django apps) which makes authentication extremely simple to implement.
- **Maintainability**: Django projects are easy to maintain for various reasons.
  - The separation of concerns described above is the main reason why Django projects are maintainable.
  - At the same time, we have unit tests and integration tests for all our Django apps and this ensures correctness can be accurately defined (through the tests) and verified (by running the tests) as changes are made.

### Cloud Architecture

Here is a diagram summarizing the cloud architecture.
![cloud-architecture](deliverables/D3/cloud-architecture.png)

- **Technical Details**: Here are several points that are not obvious from the diagram above.
  - The backend containers (see backend deployment below) are ran on EC2 instances.
  - Route 53 serves both as a DNS service but also as a load balancer since we use it in combination with ELB (elastic load balancer) which is not shown in the diagram above. Traffic is routed to ELB first before being forwarded to EC2 instances.
  - As a result, there can be multiple EC2 instances that are running the backend containers (see backend deployment below) for horizontal scalability.
  - Currently, a job simulation result now stores a AWS Cloudwatch log stream name. In the future, this will enable us to tail the Cloudwatch logs to stream these results back to the users.
  - AWS Cloudwatch can also be used for observability and track metrics for auto-scaling our application (i.e. adding or shutting off EC2 instances as needed) to further improve the scalability of the backend.
- **Reflection**: The choice of using AWS was mainly decided by our clients.
  - Overall, this was a good choice (although other major cloud providers like Azure or GCP likely have equivalent functionalities to features we need). Such features include:
    - Container registry: We use ECR as registry of our backend containers.
    - Compute resources: We use EC2 instances to run the containers registered through ECR.
    - Storage: We use S3 to store configuration files uploaded by users.
    - Batch Processing: We defined job queues on AWS Batch to run jobs in a FIFO fashion (as requested by our clients).
    - Observability: We use Cloudwatch for purposes of observablility for user's job results and also the application (e.g. autoscaling EC2 instances).
    - Database: Through less relevant to the current state of the product, RDS is a distributed and highly scalable database while offering simple setup and operations. This will make it easier to scale the application in the future compared to hosting the databases ourselves.
- **Learnings**: It is important to research and read documentation of AWS services (and really any cloud provider's service) before starting development to avoid wasting time.
  - The abundance of services to pick from and the reliability of the services offered by AWS offer high potential to build apps that scale.
  - However, the abundance of services makes it hard to pick what services to use while ensuring we are meeting our non-functional requirements.
  - For instance, we initially tried to use AWS Lambda as the batch processing component. However, the 15 minutes limit of an invocation of Lambda make it undesirable for our clients' use case which requires hours for a large simulation job to run. This resulted in wasted development time.
- **Maintainability**: The cloud infrastructure we've created is extremely maintainable.
  - Throughout development, we have ensured to use best practices like environment variables, and Terraform secrets manager to ensure sensitive information (e.g. passwords) or information that is prone to change based on development environment (e.g. bucket names where we store files) are securely stored and managed.
  - As mentioned, we are using Terraform, thus ensuring that changes are provisioned and rollbacks can be easily made in case any changes break the infrastructure.

### Frontend
- The frontend was designed using Figma in D2. However, some pages have been changed due to limitations of backend (e.g. it is not realistic to have a progress bar displaying the percentage completion of job since there is no way for the backend to track this), or removed due to the incomplete user story (i.e. the statistical comparison of jobs user story discussed above). The frontend is built using ReactJS and ChakraUI component library.
- **Reflections**: Both ReactJS and ChakraUI are good choices.
  - All 3 members (Jason, Pierre, Juan) who worked on the frontend are familiar with the technology.
  - The ChakraUI component library provides a wide variety of pre-styled components that cover a wide range of UI needs. The customizability of these components and simple integration into a React application allow us to offer modern style to UI components while ensuring rapid development.
- **Learnings**: It is important to consider familiarty with a technology when picking a technology stack.
  - We initially considered to use newer technology (e.g. Svelte as the frontend framework) that our team was less familiar with.
  - In retrospect, it would have been a bad choice to go with technology that the entire team is less familiar with as it would undoubtedly slow down development velocity.
  - At the end of the day, end users don't care about what technology we use and instead, care that they have a reliable product that is simple to use.

Overall, our choice of technology stack was good mostly for reasons we envisioned. But throughout the project, we also learned more about the advantages of the technology stack we picked.

## Non-Technical Skills Key Learning

**Scoping**: One of the soft skills that we gained the most from this experience thus far is how to scope by extracting important details from clients. While the majority of the members on this team have professional experience through internships, the opportunity to scope is quite rare. In the case of internships, many of us find ourselves with a project whose requirements are already well-defined by our mentors and/or managers. This served as a great opportunity to own a project (from its inception) end-to-end by starting with requirements gathering. We are certain that our persistence to navigate through a new experience filled with uncertainties and setbacks during this opportunity has made us better software engineers from a non-technical standpoint.

**Task Tracking**: Task tracking through software like Jira or GitHub Issues is crucial. A lot of the requirements that our clients communicate with us are through texts (through multiple large paragraphs) or virtual meetings (that span an hour). It is unfortunate that we realized the value of task tracking software a bit too late (by D3). Prior to D4, we relied on verbal agreements but this resulted in some confusion amongst ourselves in terms of what to do due to the complex requirements we are working with. When using GitHub Issues in D4, a lot of us felt clearer about what we could do to contribute towards the project.

**Product Management**: The project also highlights the importance of having a dedicated project manager and leader to oversee and coordinate various aspects of the development process. This role was never filled in our team. As a result, we severely lacked a reliable intermediary to communicate between the two parties, namely the clients and developers. In terms of productivity, a project manager would have been helpful to avoid all 6 members on the team being in 1 hour meetings with clients recurring on a weekly basis. These meetings distract developers from their main responsibility, namely developing software. Moreover, having a single decision maker (instead of having to reach a consensus as a team) would have been helpful to ensure better alignment with timelines and foster a more productive work environment. 

## DevOps and Automated Testing
Ths section discusses the CI/CD pipeline that we created in greater detail.

### Continuous Integration and Automated Testing
- Continuous integration (CI) pipelines are set up using GitHub actions to automatically trigger test runs whenver changes are pushed.
- These tests are a comprehensive suite made up of unit tests and integration tests, ensuring that new features or changes do not introduce regressions and that the overall functionality of the backend remains intact.
  - The backend tests are found in `<Django app name>/tests.py` where all endpoints of each Django app is thoroughly tested. This gives us confidence that the software we develop is correct.
  - Due to constraints of time, the frontend does not have tests.

### Continuous Deployment
**Backend Deployment**

Most (except the last 2 steps) steps are defined in a GitHub workflow for continuous deployment purposes. The last 2 steps are made possible through configuration of AWS done through Terraform to ensure our cloud infrastructure is provisioned and automated.
- Authenticate into AWS terminal.
- Authenticate into AWS ECR (for container registry).
- Build the docker image using the Dockerfile.
- Tag the docker image with the ECR repository.
- Push the image.
- ECS picks up the event to deploy the pushed image.
- ECS orchestrates Docker container to run on EC2 compute instances.

**Frontend Deployment**
- As mentioned earlier, the frontend was deployed on Vercel.
- Specifically, this was done using Vercel CLI. 
- With this said, Vercel has also been configured to automatically deploy as changes are made in the repository (hosted by our partner).

## Git/GitHub workflow
1. Create an issue for a task that needs to be completed.
2. Create a new remote branch for the issue.
3. Create a new branch locally to work on the issue.
4. Regularly merge changes from `main` to sync local branch with latest changes from the `main` branch on the remote to avoid merge conflicts.
5. Before commiting, perform a pre-commit.
   - This will apply Python linters for the backend code and JavaScript linters for the frontend code.
   - It will also run unit tests.
   - This helps maintain code quality and verify correctness.
6. Commit changes.
7. Push changes to the remote branch created in step 2.
8. Create a pull request.
9. Code review occurs (if reviewer(s) are requested) and necessary changes are made.
10. Squash and merge is recommended to maintain clean Git logs in main branch.
11. A workflow run (set up with GitHub Actions) will run tests, ensuring correctness of our application.
12. If the previous step is successful, another workflow run will perform deployment to AWS.

## Licenses 
Copyright (c) 2024 PanSim

All rights reserved.

This software and associated documentation files (the "Software") are the property of PanSim and are protected by copyright laws. No part of the Software may be used, copied, modified, distributed, or disclosed in any form without the prior written consent of PanSim.

**Reasoning for Licensing**
- Both the simulation software (created by PanSim) and the web application software (created by students) are intended to be close-source.
- PanSim has invested significant time and efforts into researching cutting-edge pandemic simulations techniques. By restricting unauthorized use, copying, modification, distribution, or disclosure of the software, PanSim can continue to innovate and research while maintaining a competitive edge in the market.
