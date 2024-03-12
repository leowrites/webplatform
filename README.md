# PanSim by morLAB

## Partner Intro
The Medical Operations Research Lab (morLAB) is a part of the Department of Mechanical & Industrial Engineering at the University of Toronto. morLAB focuses on developing operational research and artificial intelligence tools.

morLAB is directed by Professor Dionne M. Aleman. The project leaders of the PanSim project are:
* Faraz Khoshbakhtian (faraz.khoshbakhtian@mail.utoronto.ca)
* Nojan Norouzi (me@nojan.me)

## Project Description
Currently, morLAB would like to provide morPOP as a tool for epidemiologists, public policy-makers, and healthcare engineers to utilize. However, the current interface requires users to posses access to capable hardware and a high knowledge floor of software to set up their machine to run morPOP. ​The objective of this project is to create PanSim, a full-stack Django application which will operate as a UI for utilizing morPOP via an API engine.

## Key Features
PanSim's MVP includes a wide array of features
 * Dashboard for viewing recently run and creating new simulations
 * User roles (access to run simulations, access to only view past simulations)
 * Secure Authentication
 * Notification system for notifying users when their jobs' progress state change
 * A well-structured MySQL database system for storing completed jobs and user information.
 * Mobile responsive UI and a modern minimal flat UX design

## Instructions
As an end-user, to utilize PanSim:
1. Create an account with proper authorization from the principal organization
2. If given read-access, a completed simulation can be selected from the list of completed jobs. Afterwards, a dashboard will display the data associated with the completed simulation via various visualizations.
3. If given access to complete simulations, the user can create jobs through the sidebar. The sidebar includes various parameters for simulation properties. Once ran, a progress bar will indicate the progression before the simulation's completion. Completed simulations are viewed through the same method as read-only users.
 
 ## Development requirements
 * What are the technical requirements for a developer to set up on their machine or server (e.g. OS, libraries, etc.)?
 * Briefly describe instructions for setting up and running the application. You should address this part like how one would expect a README doc of real-world deployed application would be.
 * You can see this [example](https://github.com/alichtman/shallow-backup#readme) to get started.

 1. morPOP: openmpi is a required dependency:
 * Linux: `sudo apt install openmpi-bin openmpi-common libopenmpi-dev`
 * Mac: `brew install openmpi`
 2. Running the Django Server:
 First, navigate to the directory where `manage.py` is located. This is usually the main project directory. 
    Then, you can start the Django server with the following command:

    ```bash
    python manage.py runserver
    ```

    By default, the server runs on `http://127.0.0.1:8000/`. You can access the application by opening this URL in your web browser.
 
 ## Deployment and Github Workflow
Given that morPOP is proprietary and maintaining close-source, including the future development of PanSim, all development will occur within morLAB's private repositories.

The Github workflow centers around fulfilling tickets created within our Linear team. Tickets will be completed in separate branches, to be later merged into main via a descriptive pull request after another group member has thoroughly reviewed the code.

The development team will also be closely monitored and led by the partner's two project leads. Who have expressed strong capability and interest in aiding and guiding the development of PanSim.

This workflow structure has been chosen to allow accountability between teammates for work commitment while also allowing progress to be transparent to the partner's project leads.

 ## Coding Standards and Guidelines
 <!-- Keep this section brief, a maximum of 2-3 lines. You would want to read through this [article](https://www.geeksforgeeks.org/coding-standards-and-guidelines/) to get more context about what this section is for before attempting to answer.
  * These are 2 optional resources that you might want to go through: [article with High level explanation](https://blog.codacy.com/coding-standards-what-are-they-and-why-do-you-need-them/) and [this article with Detailed Explanation](https://google.github.io/styleguide/)
​ -->
The following coding conventions will be employed by the development team:
1. Limited use of global variables
2. Naming conventions consistent to the language being coded in (camelCase for JavaScript, snake_case for Python)
3. Mandatory comment distinguishing a synopsis of functionality for each module

 ## Licenses 
Copyright (c) 2024 PanSim

All rights reserved.

This software and associated documentation files (the "Software") are the property of PanSim and are protected by copyright laws. No part of the Software may be used, copied, modified, distributed, or disclosed in any form without the prior written consent of PanSim.

**Reasoning for Licensing**
- Both the simulation software (created by PanSim) and the web application software (created by students) are intended to be close-source.
- PanSim has invested significant time and efforts into researching cutting-edge pandemic simulations techniques. By restricting unauthorized use, copying, modification, distribution, or disclosure of the software, PanSim can continue to innovate and research while maintaining a competitive edge in the market.
