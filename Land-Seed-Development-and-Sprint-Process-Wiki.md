Welcome to the Project-Test wiki! 

# Land Seed Development and Sprint Process Wiki

## Document Revision Table

Version | Date | Comment | Author
-- | -- | -- | --
1.0 | 04/11/2025 | First Draft | Nicole O. Asite
1.1| 07/11/2025  | Updates added after feedback  |  Nicole O. Asite
  |   |   |  

## How We Do Agile

The team will run two-week sprints, starting on Mondays and ending on Fridays of the second week.
Before each sprint, we’ll confirm user stories ready for development, and after each one, we’ll hold a retrospective to review progress and improvements.
A demo will be held every three weeks to showcase completed work and gather feedback.
Quality will be maintained through pair testing and UAT/QA testing during or after each sprint.

## The Team


NAME | EMAIL | STATUS | ROLES | ASSIGNED PROJECT
-- | -- | -- | -- | --
Don Stevenson | don.stevenson@landseed.ca | ONBOARDED | OVERALL TECHNICAL LEAD | LANDMATCH
Meshwa Patel | meshwa.patel@landseed.ca | ONBOARDED | FRONTEND TEAM MEMBER | SOIL AI
Jin Yan | jin.yan@landseed.ca | ONBOARDED | BACKEND TEAM MEMBER | SOIL AI
Keerthana Vijaya Kumar | keerthana.kumar@landseed.ca | ONBOARDED | FRONTEND TEAM MEMBER | LANDMATCH
Isabella Serna Ramirez | isabella.ramirez@landseed.ca | ONBOARDED | FRONTEND TEAM MEMBER | SOIL AI
Maxime Mizero | maximemizero@landseed.ca | ONBOARDED | BACKEND TEAM MEMBER | LANDMATCH
Osaretin Igbinoba | osaretin.igbinoba@landseed.ca | ONBOARDED | FRONTEND TEAM MEMBER | SOIL AI
Johnny Gebre | johnny.gebre@landseed.ca | ONBOARDED | TECHNICAL LEAD | SOIL AI
Joseph Song | joseph.song@landseed.ca | ONBOARDED | BACKEND TEAM MEMBER | SOIL AI
Sami Ferradji | sami.ferradji@landseed.ca | ONBOARDED | PROJECT COORDINATOR | SOIL AI
Gagandeep | gagandeep.kaur@landseed.ca | ONBOARDED |   | LANDMATCH
Faramarz Afzali | faramarz.afzali@landseed.ca | ONBOARDED |   | LANDMATCH
Wallace Zhao | wallace.zhao@landseed.ca | ONBOARDED |   | LANDMATCH
Nicole Asite | nicole@landseed.ca | ONBOARDED | PROJECT COORDINATOR |  



## How We Communicate & Track Work

We’ll use GitHub to organize and track all tasks and progress. Each sprint will have its own Kanban board, and all upcoming work will be kept in the backlog.

**Sprint Boards:** Each sprint will have its own Kanban board to visualize progress.

**Backlog:** This holds all upcoming tasks and features and serves as our source of truth for future sprints.

**Team Check-ins:**
At the start of each work period, post a quick stand-up update to the [sw-lm-dailystandups](https://landseedhc.slack.com/archives/C09N6PSAU3B) channel on Slack covering:

* What you finished last period:
* What do you plan to work on this period:
* Any blockers slowing you down:

**Task Tagging & Classification:**
To keep tasks clear and trackable, we’ll use the following structure:

Work Type: Development | Analysis | Other

Work Scope: User Story | System | Infrastructure | Other

Status: Not Started | In Progress | In Review | Done

Estimated Hours: Each task should include a rough estimate of hours to complete and a due date

## Sprint Planning

**Prepare for Planning:**
Before the sprint planning session, the product owner reviews and prioritizes the product backlog, and the team prepares by reviewing upcoming stories, capacity, and dependencies. This preparation helps ensure that the session stays focused and productive.

**Set the Sprint Goal:**
During the session, the product owner and the team agree on a clear, achievable Sprint Goal that defines the main outcome for the sprint. This goal provides direction and helps the team stay aligned with the broader project objectives.

**Select Stories for the Sprint:**
Once the goal is set, the team selects stories from the Product Backlog based on priority and available capacity. Each story is reviewed to confirm understanding, acceptance criteria, and effort estimates. The selected stories then form the Sprint Backlog — the list of work committed for that sprint.

**Plan the Work:**
Next, the team breaks each story into smaller, actionable tasks. Tasks are either assigned or self-selected, and any dependencies are identified early to avoid delays later in the sprint. The team also reviews workload and time estimates to maintain a balanced distribution of effort.

**Confirm and Commit:**
After reviewing the plan, the team confirms that the Sprint Backlog is realistic and that everyone is comfortable committing to the Sprint Goal. Once this commitment is made, the Sprint Backlog and goal are documented in GitHub, and the sprint officially begins

**Document and Track:**
Finally, the Sprint Goal and Sprint Backlog are documented in GitHub, and the sprint officially begins. Progress is tracked through the Kanban board, ensuring visibility and accountability throughout the sprint.

## Using the Project Board

Our Sprint Board is the central place to track all work during a sprint. It helps the team stay organized, see progress, and know what’s next.

**Creating and Assigning Issues:**
All issue cards are created before sprint planning to capture tasks, user stories, or bugs. Once the team commits to the sprint, each card is assigned to the relevant team member(s).

**Updating Issue Details:**
Team members should update each card with the start date, target completion date, and estimated hours for completing the task. This ensures visibility into progress and helps with workload planning.

**Filtering Issues:**

The board includes filters to help team members focus on what matters most:

**Current Sprint:** Filter by the label `current sprint` to see all issues planned for the ongoing sprint.

**Assigned to Me:** Filter by `assignee` and select your name to see only the issues assigned to you.

**Updating Status:**
Statuses are updated by dragging cards across the board as work progresses. For example, a card moves from `Not Started` to `In Progress`, then `In Review`, and finally to `Done`. This visual flow makes it easy to see overall progress at a glance.

Using the Sprint Board consistently helps the team stay aligned, reduces confusion, and ensures that every task is visible and tracked throughout the sprint.

## How to Contribute

**We use a feature branch workflow** — always branch from develop, make your changes, then open a draft PR back to develop. Once approved, mark it ready for review and use squash and merge to keep a clean history.

**Use semantic commits like:**
feat(auth): add password reset

**Common types:** feat, fix, docs, refactor, test, chore.



**Pull Requests:** For each Pull Request, make sure:

✅ Tests pass
✅ No lint errors
✅ Code reviewed
✅ Docs updated

**Best Practices:**

Use TypeScript and follow linting rules.

Keep functions simple and readable.

Don’t commit .env files or secrets.

Test new features and handle errors.

If you hit an issue, check logs, note the error, and report with steps to reproduce.
For help, reach out to the LandSeed Dev Team (Don, Samy, Andrés).

**Note:** A more detailed contribution guide can be found in each of our repositories' readme.md file.

## Our Approach to Testing

We’ll integrate testing throughout the sprint to keep quality high and reduce rework:

**Pair Testing:** As part of our internal process, developers work together to test features during development. One person executes the tests while the other reviews and documents the results. This joint testing approach helps identify bugs early, confirm that new functionality meets requirements, and ensure a smoother transition to the staging environment.

**Smoke Testing:** After Pair Testing, developers will perform smoke testing on the `staging` branch before any code is pushed to `production`.This quick round of checks helps confirm that core functionality works as expected and ensures no major issues are introduced before deployment.

**UAT/QA Testing:** User Acceptance and Quality Assurance testing will happen during and right after each sprint to validate functionality and user experience.

## User Story Acceptance and Demo

Before the start of each sprint, we’ll hold a User Story Acceptance session with the Product Owner and key stakeholders. During this session, we’ll review all proposed stories to confirm which ones are clear, properly defined, and ready for development. The goal is to make sure everyone understands the story’s purpose, acceptance criteria, and dependencies before it’s added to the sprint. This helps the team start each sprint with confidence and prevents delays caused by unclear requirements.

We’ll also host a Demo session every three weeks (once a month) to showcase the work completed during recent sprints. This gives the team a chance to demonstrate progress, gather feedback, and ensure that what’s being built aligns with user needs and stakeholder expectations. It’s also an opportunity to celebrate progress, identify adjustments early, and keep everyone engaged and informed about the project’s direction.

