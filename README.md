# PanSim by morLAB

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
Our application is made up of a frontend and a backend. Here are some of the features that have been completed by D3.
- Frontend
  - a login page
  - displays jobs that are readable by a user (i.e. jobs where the user is a reader or owner of the job)
  - allows users to create new jobs via configuration files uploads
  - connects to the backend
- Backend
  - provides a set of RESTful APIs for the frontend to implement the features discussed above
  - integrates with AWS
    - job configuration files are stored in S3
    - jobs are ran on Batch

In terms of MVP features (discussed in D1), we have completed the following
 * Dashboard for viewing recently ran/created jobs
 * User roles (e.g. as owner, reader) of a job
 * Secure Authentication
 * A well-structured MySQL database system for storing completed jobs and user information.
 * Mobile responsive UI and a modern minimal flat UX design

For the last 2 deliverables, we will work on 
- Notification system for notifying users when their jobs' progress state change (e.g. from running to completed)
  - This will be done by tailing logs of a AWS Batch job from AWS CloudWatch.
- Bug fixes and polishing the frontend

## Accessing the Deployed Application
The web application (frontend) is deployed on [https://morpop-pansim.vercel.app/](https://morpop-pansim.vercel.app/). 

**Additional Notes**
- While irrelevant to testing, the backend is deployed on AWS ECS.
- Documentation for the backend is found at [https://django.dev.pansim.ca/swagger/](https://django.dev.pansim.ca/swagger/)
- In future deliverables, we also plan to deploy the frontend on AWS.

## Testing Instructions
This video demonstrates all the features of the application: [https://youtu.be/m-rHh8NPSRI](https://youtu.be/m-rHh8NPSRI)

## How the Application was Built
**Backend**
- The backend was built using Django Rest Framework, a framework for developing RESTful APIs.
- The segregation of Django apps is motivated by the ER diagram presented in D1.
- Since we are using Django, merging changes from D2 had minimal friction, only requiring changing some import paths (e.g. to have job's foreign keys point to actual job configurations instead of dummy job configurations).
- In addition, cloud integration is added for this deliverable.
  - The required files for a job are written to S3 buckets.
  - Jobs are ran on AWS Batch and access required files stored in the S3 bucket.
 
**Cloud Architecture**

Here is a diagram summarizing the cloud architecture.
![cloud-architecture](deliverables/D3/cloud-architecture.png)

Here are several points that are not obvious from the diagram above.
- The backend containers (see backend deployment below) are ran on EC2 instances.
- Route 53 serves both as a DNS service but also as a load balancer since we use it in combination with ELB (elastic load balancer) which is not shown in the diagram above. Traffic is routed to ELB first before being forwarded to EC2.
- As a result, there can be multiple EC2 instances that are running the backend containers (see backend deployment below) for horizontal scalability.
- Currently, Cloudwatch has no application use but in future deliverables, Cloudwatch logs will be tailed and streamed to the frontend. Cloudwatch can also be used for observability and track metrics for auto-scaling our application (i.e. adding or shutting off EC2 instances as needed) to further improve the scalability of the backend.

**Frontend**
- The frontend relies on Figma designs presented in D2. However, some pages have changed due to limitations of backend (e.g. it is not realistic to have a progress bar displaying the percentage completion of job since there is no way for the backend to track this.)
- The frontend is built with ReactJS due to familiarity with this technology for the 3 members (Jason, Pierre, Juan) working on frontend. ChakraUI component library is used to style to offer modern style to the UI components, and ensure rapid development.

**Backend Deployment**
- Authenticate into AWS terminal.
- Authenticate into AWS ECR (for container registry).
- Build the docker image using the Dockerfile.
- Tag the docker image with the ECR repository.
- Push the image
- ECS picks up the event to deploy the pushed image.
- ECS orchestrates Docker container to run on EC2 compute instances.

**Frontend Deployment**
- As mentioned earlier, the frontend was deployed on Vercel.
- Vercel is a more managed cloud service (relative to AWS). As a result, less configuration was needed for frontend deployment compared to the backend deployment.

## Coding Standards and Guidelines
The following coding conventions will be employed by the development team:
1. Limited use of global variables
2. Naming conventions consistent to the language being coded in (`camelCase` for JavaScript, `snake_case` for Python)
3. Mandatory comment distinguishing a synopsis of functionality for each module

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

Lastly, note that this workflow is set up by us (the students) in morLAB's private repositories.

## Licenses 
Copyright (c) 2024 PanSim

All rights reserved.

This software and associated documentation files (the "Software") are the property of PanSim and are protected by copyright laws. No part of the Software may be used, copied, modified, distributed, or disclosed in any form without the prior written consent of PanSim.

**Reasoning for Licensing**
- Both the simulation software (created by PanSim) and the web application software (created by students) are intended to be close-source.
- PanSim has invested significant time and efforts into researching cutting-edge pandemic simulations techniques. By restricting unauthorized use, copying, modification, distribution, or disclosure of the software, PanSim can continue to innovate and research while maintaining a competitive edge in the market.
