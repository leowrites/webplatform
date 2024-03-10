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

#### Q3(a). Planned changes
- **Project Management**
  - This planned change is inspired by the lecture on project management tools (e.g. Kanban) and the issue of poorly defined tasks discussed in question (2).
  - To address this issue in the future, we decided to use GitHub issues in future deliverables. In fact, this is something that most members had attempted for deliverable 3.
  - We don't think the choice of project management tool matters too much.
  - So, we decided to go with GitHub issues because it is convenient for the issues to be found on the same platform where our code is maintained, and avoids requiring other platforms or software.
  - As the entire group becomes more familiar with this tool, we hope that everyone in future deliverables can be more aware about different and small tasks they can work on.

#### Q3(b). Integration & Next steps
- First, the 2 backend teams from D2 that worked on different entities merged their work together. The merged backend continues being deployed on AWS, and the backend work is merged into the main branch.
- The frontend team also merged their work into main. Since the backend chose to use RESTful APIs for D2, it's fairly simple for the frontend to communicate with the backend via HTTP requests.
- Overall, we thought that D2 was very helpful separate the components that need to be developed and ensure there is minimal coupling in the code we write. 

## Product - Review

#### Q4. How was your product demo?
 * How did you prepare your demo?
 * What did you manage to demo to your partner?
 * Did your partner accept the features? And were there change requests?
 * What were your learnings through this process? This can be either from a process and/or product perspective.
 * *This section will be marked very leniently so keep it brief and just make sure the points are addressed*
