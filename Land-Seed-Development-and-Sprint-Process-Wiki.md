Welcome to the Project-Test wiki! 

# Land Seed Development and Sprint Process Wiki

## Document Revision Table

Version | Date | Comment | Author
-- | -- | -- | --
1.0 | 04/11/2025 | First Draft | Nicole O. Asite
  |   |   |  
  |   |   |  

## How We Do Agile

The team will run two-week sprints, starting on Mondays and ending on Fridays of the second week.
Before each sprint, we’ll confirm user stories ready for development, and after each one, we’ll hold a retrospective to review progress and improvements.
A demo will be held every three weeks to showcase completed work and gather feedback.
Quality will be maintained through pair testing and UAT/QA testing during or after each sprint.

## The Team

List of Team Members


## How We Communicate & Track Work

We’ll use GitHub to organize and track all tasks and progress. Each sprint will have its own Kanban board, and all upcoming work will be kept in the backlog.

#### Sprint Boards: Each sprint will have its own Kanban board to visualize progress.

#### Backlog: This holds all upcoming tasks and features — our source of truth for future sprints.

#### Team Check-ins:
At the start of each work period, post a quick stand-up update covering:

* What you finished last period:
* What do you plan to work on this period:
* Any blockers slowing you down:

#### Task Tagging & Classification:
To keep tasks clear and trackable, we’ll use the following structure:

Work Type: Development | Analysis | Other

Work Scope: User Story | System | Infrastructure | Other

Status: Not Started | In Progress | For Review | Done

Estimated Hours: Each task should include a rough estimate of hours to complete and a due date


## Using the Project Board


## How to Contribute

#### We use a feature branch workflow — always branch from develop, make your changes, then open a draft PR back to develop. Once approved, mark it ready for review and use squash and merge to keep a clean history.

#### Use semantic commits like:
feat(auth): add password reset
Common types: feat, fix, docs, refactor, test, chore.

#### Before committing, run:

npm run format
npm run lint-console
npm test
npm start


#### Pull Requests:
✅ Tests pass
✅ No lint errors
✅ Code reviewed
✅ Docs updated

#### Best Practices:

Use TypeScript and follow linting rules.

Keep functions simple and readable.

Don’t commit .env files or secrets.

Test new features and handle errors.

If you hit an issue, check logs, note the error, and report with steps to reproduce.
For help, reach out to the LandSeed Dev Team (Don, Samy, Andrés).

## Our Approach to Testing

We’ll integrate testing throughout the sprint to keep quality high and reduce rework:

#### Pair Testing: Developers and analysts will test new features together as they’re being built.

#### UAT/QA Testing: User Acceptance and Quality Assurance testing will happen during and right after each sprint to validate functionality and user experience.

## User Story Acceptance and Demo

Before the start of each sprint, we’ll hold a User Story Acceptance session with the Product Owner and key stakeholders. During this session, we’ll review all proposed stories to confirm which ones are clear, properly defined, and ready for development. The goal is to make sure everyone understands the story’s purpose, acceptance criteria, and dependencies before it’s added to the sprint. This helps the team start each sprint with confidence and prevents delays caused by unclear requirements.

We’ll also host a Demo session every three weeks (once a month) to showcase the work completed during recent sprints. This gives the team a chance to demonstrate progress, gather feedback, and ensure that what’s being built aligns with user needs and stakeholder expectations. It’s also an opportunity to celebrate progress, identify adjustments early, and keep everyone engaged and informed about the project’s direction.

