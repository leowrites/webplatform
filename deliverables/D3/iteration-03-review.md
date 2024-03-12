# 19: morLAB

## Iteration 1 - Review & Retrospect
- When: March 10, 2022
- Where: online (over Discord)

## Process - Reflection

#### Q1. What worked well
- **Division of Technical Scope**
  - The technical scope that each member takes on is well-defined and allows us to distribute the workload of deliverables evenly.
  - In general, we categorize our work into 3 categories: backend, frontend, and cloud integration.
  - Every member takes on a (potentially a combination of) technical scope that fits their background and interests. Here is a breakground of work is distributed.
    - Frontend: Jason, Pierre, Juan
    - Backend: Leo, Pierre, Max, Justin
    - Cloud Integration: Leo (AWS S3, AWS Batch), Max (AWS Batch)
  - In retrospect, we found that having a clear understanding of each other's strengths and weaknesses early on is helpful when deciding what each member can work on.
- **Meeting Minutes**
  - We have some meetings internally (where we discuss development progress) and with partners (where we demo our work and gather feedback to scope additional requirements).
  - In general, we rotate around the team to perform note-taking for these meetings.
  - Note taking has been very helpful as we may forget parts of the discussion but always have the notes to refer to later down the line.
  - This is also a helpful practice for someone who cannot make the meeting to be able to catch up as independently as possible.
- **Regular Communication**
  - In general, members working on the same software stack (i.e. one of backend, frontend, and cloud integration) communicate frequently about our progress, or areas where we need help for.
  - The emphasis on transparent and regular communication (either via meetings or text) fosters a collaborative environment that is essential to maintain a cohesive team dynamic.

#### Q2. What did not work well
- **Poorly Defined Tasks**
  - As mentioned above, at a high-level, every member knows what they can contribute towards (e.g. frontend, backend, or cloud integration).
  - However, we had a harder time at breaking down high-level components into smaller and well-defined tasks.
  - As a result, some team members were lost for a couple days not knowing what they can contribute towards.
  - The planned changes are discussed in question (3a).
- **Lack of Communication between Subteams**
  - For D2 (reasonably) and D3, there was not much communication between different subteams.
  - For D3, this can lead to some uncertainty about what has been completed and how different components interact with each other (e.g. frontend developers might be less certain about how to integrate backend's work without documentations or having some sort of meeting).
  - The planned changes are discussed in question (3a).

#### Q3(a). Planned changes
- **Project Management**
  - This planned change is inspired by the lecture on project management tools (e.g. Kanban) and the issue of poorly defined tasks discussed in question (2).
  - To address this issue in the future, we decided to use GitHub issues in future deliverables. In fact, this is something that most members had attempted for deliverable 3.
  - We don't think the choice of project management tool matters too much.
  - So, we decided to go with GitHub issues because it is convenient for the issues to be found on the same platform where our code is maintained, and avoids requiring other platforms or software.
  - As the entire group becomes more familiar with this tool, we hope that everyone in future deliverables can be more aware about different and small tasks they can work on.
- **Improved Communication**
  - We plan to dedicate Discord for status updates between different subteams to address the issue of lack of communication.
  - By having standups, the hope is that areas of confusions can be addressed early on so that everyone can remain productive.
  - At the same time, we believe the use of tickets (from the product management point above) can also help everyone on the team have a better understanding of how the team is progressing from a big picture perspective.
- **Pair Programming**
  - This was inspired by the lecture on pair programming and also us working together as D2 was getting merged.
  - For members that have pair programmed, we thought that it was a fun experience to work together and makes the development process less isolated.
  - At the same time, this ensures that at least 2 team members are familiar with some parts of the code, ensuring we have multiple individuals to get help from regarding a snippet of code.
  - While some of us have already done pair programming for D2 and D3, we hope to do more of this in future deliverables.

#### Q3(b). Integration & Next steps
- First, the 2 backend teams from D2 that worked on different entities merged their work together. The merged backend continues being deployed on AWS, and the backend work is merged into the main branch.
- The frontend team also merged their work into main. Since the backend chose to use RESTful APIs for D2, it's fairly simple for the frontend to communicate with the backend via HTTP requests.
- Overall, we thought that D2 was very helpful separate the components that need to be developed and ensure there is minimal coupling in the code we write. 

## Product - Review

#### Q4. How was your product demo?
- We prepared our demo by trying to walk through different features that the clients requested we have ready for D3. This includes the following user stories and features.
  - **Read-only jobs**: Users can only see jobs that they have read access to.
  - **Simulation Job Submission**: The frontend can submit jobs via a call to the backend which routes the job to AWS Batch.
  - **Dashboard Access**: The backend queries job status from AWS batch and returns other information (along with job status) to the frontend for rendering. 
  - **Well-structured MySQL Database System**: As requested, the storage of persistent information is done using MySQL. The storage of semi-structure data (e.g. files required to run simulation, and complete simulation results) is stored on S3.
  - **Mobile responsive UI and a modern minimal flat UX design**: The frontend is designed to be minimal and UX-friendly where possible.
- We were able to demo all the features mentioned above.
- Our partner accepted the demonstrated features positively. One point of improvement that they pointed out was the importance of documentation for both backend and frontend work. Currently, we have some documentation for backend (generated with Swagger) but we will work to make this documentation more complete for future deliverables, ensuring the transparency and maintainability of the software we build.
- For this deliverable,
  - We learned the importance of testing our software. Some of the bugs that were not caught in D2 (due to lack of tests) ended up being caught in D3. This makes us a lot more confident about the work that we are submitting and demo'ing to the clients.
  - We learned that to have a successful and smooth demo, it is important for the team to think carefully about the "flow" of how different components are presented and to rehearse before hand. 
