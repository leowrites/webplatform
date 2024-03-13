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
 * Notification system for notifying users when their jobs' progress state change (e.g. from running to completed)
 * Bug fixes and polishing the frontend

## Accessing the Deployed Application
TODO: verify this is where frontend deploys their work

The web application (frontend) is deployed on [https://morpop-pansim.vercel.app/](https://morpop-pansim.vercel.app/). 

**Additional Notes**
- While irrelevant to testing, the backend is deployed on AWS ECS.
- In future deliverables, we also plan to deploy the frontend on AWS.

## Testing Instructions
TODO: add video or GIFs demo'ing the application.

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
