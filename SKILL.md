---
name: work-management-playbook
description: >-
  Build a free Work Management module on Semantius. Use for requests to build
  a Work Management, project management, task management or project tracking
  system, in any wording. Typical entities: Tasks, Projects, Team Members,
  Teams, Milestones, Project Phases, Status Updates, Project Templates,
  Template Tasks, Recurring Tasks, Work Requests, Project Members. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
---

# Work Management Playbook

Build a Work Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Tasks. Entities: Tasks. Enums: Task Priority, Task Type.
- Projects. Entities: Projects. Enums: Project Type.

**Common:**

- Teams. Entities: Team Members, Teams.
- Milestones. Entities: Milestones, Projects.
- Project phases. Entities: Project Phases, Projects.
- Project status updates. Entities: Status Updates, Projects.
- Project templates. Entities: Project Templates, Template Tasks, Projects.
- Recurring tasks. Entities: Recurring Tasks.
- Work requests. Entities: Work Requests. Enums: Request Type.
- Project members. Entities: Project Members, Projects. Enums: Project Role.

**Also available:**

- Approvals. Entities: Approvals.
- Task dependencies. Entities: Task Dependencies. Enums: Dependency Type.
- Checklists. Entities: Checklist Items.
- Tags. Entities: Tags.
- Time tracking. Entities: Time Entries. Enums: Time Category.
- Departments. Entities: Departments.
- Goals. Entities: Goals, Projects.
- Portfolios. Entities: Portfolios, Projects.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Client projects. Entities: Clients, Projects.
- Project budgets. Entities: Budget Items, Project Expenses, Projects.
- Project risks. Entities: Projects, Risks.
- Task assignments. Entities: Task Assignments.
- Workload planning. Entities: Projects, Resource Allocations, Work
  Schedules.
- Workspaces. Entities: Workspaces.
- Custom workflows. Entities: Workflow Stages, Workflows.
- Project issues. Entities: Issues, Projects.
- Time off. Entities: Time Off.
- Task templates. Entities: Task Templates.
- Sprints. Entities: Sprints.
- Timesheets. Entities: Time Entries, Timesheets.
- Change requests. Entities: Change Requests, Projects.
- Company holidays. Entities: Holidays.
- Hourly rates. Entities: Hourly Rates, Job Roles, Time Entries.
- Key results. Entities: Goals, Key Results.
- Meetings. Entities: Agenda Items, Meetings.
- Project decisions. Entities: Project Decisions, Projects.
- Request forms. Entities: Form Answers, Form Questions, Request Forms,
  Work Requests.
- Goal check-ins. Entities: Goal Check-ins, Goals.
- Proofing. Entities: Proof Reviews, Proof Versions, Proofs.
- Approval processes. Entities: Approval Processes, Approval Steps,
  Approvals.
- Checklist templates. Entities: Checklist Items, Checklist Template
  Items, Checklist Templates.
- Deliverables. Entities: Deliverables, Projects.
- Job roles. Entities: Job Roles, Projects, Resource Allocations.
- Project proposals. Entities: Project Proposals.
- Project baselines. Entities: Baseline Tasks, Project Baselines,
  Projects.
- Lessons learned. Entities: Lessons Learned, Projects.
- Project scoring. Entities: Project Scores, Projects, Scoring Criteria.
- Employee skills. Entities: Employee Skills, Skills.
- Employees. Entities: Employees.
- Meeting attendees. Entities: Meeting Attendees, Meetings.
- Multiple scorecards. Entities: Project Scores, Projects, Scorecards,
  Scoring Criteria.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Clients, Departments, Employees)
- Human Resources (Departments, Employees, Holidays)
- Customer Relationship Management (Clients, Employees)
- IT Service Management (Clients, Departments, Employees, Holidays)
- Software Development
- Knowledge Management
- Team Messaging

Similar products: Asana, ClickUp, monday.com, Smartsheet, Wrike, Adobe
Workfront.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Creation of recurring tasks (Recurring Tasks, Tasks): Create the next
  task of a routine by itself when its date comes.
- Calendar sync (Milestones, Tasks): Show tasks and milestones with their
  dates in Google Calendar or Outlook.
- Tasks from chat (Tasks): Create a task from a message in Slack or
  Microsoft Teams.
- Tasks from email (Tasks): Turn an email sent or forwarded to the system
  into a task.
- Comments placed on images and videos (Approvals): Let reviewers place
  comments on a spot in an image, document or video they are asked to
  approve.
- Automatic meeting notes (Meetings, Tasks): Join a video call, record it,
  and write the notes and transcript of the meeting.
- Send hours and expenses to accounting or payroll (Project Expenses, Time
  Entries): Send approved hours and project expenses to the accounting or
  payroll system.
- Public request form (Work Requests): Take in work requests through a web
  form that people without an account can fill in.
- Sync with software development tools (Tasks): Exchange tasks and their
  state with a development tool such as Jira or GitHub.
- Time off from HR (Resource Allocations): Take approved absences from the
  HR system so that nobody is planned while away.
- Projects from won deals (Clients, Projects): Create a project when a
  deal is won in the sales system.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `work-management` ("Work Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Client projects, Project budgets, Project risks, Task assignments,
   Workload planning and 28 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Teams, Milestones, Project phases,
   Project status updates, Project templates, Recurring tasks, Work
   requests, Project members), and apply any feature choices already named
   in the request. Also available features (Approvals, Task dependencies,
   Checklists, Tags, Time tracking, Departments, Goals, Portfolios) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Work Management" with slug `work-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `work-management-automations-requirements.md`
   with the implementation notes whose entities are all in the module now,
   in the folder you work in, or hand it to the user as a file when there is
   none. Leave out every note with an entity that was not built. For each
   one: what has to happen, the entities it works with, how the work is done
   by hand until then, and what is to be decided (the tool, the connection,
   how often). Set nothing up and ask nothing. When no note is left, write
   no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
