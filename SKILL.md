---
name: work-management-playbook
description: >-
  Build a free Work Management module on Semantius. Use for requests to build
  a Work Management, project management, task management or project tracking
  system, in any wording. Typical entities: Project, Project Member, Project
  Section, Status Workflow, Task, Task Status, Team, Team Member, Project
  Template, Recurring Task, Template Task, Task Dependency, Request Form,
  Project Status Update, Work Request. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# Work Management Playbook

Build a Work Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new. The user's request, in domain-name-only form:

> "Build my Work Management module with Semantius."

Features. The core feature is always included. Common features
are included in the common setup. Also available features are
included only when the user chooses them in the questionnaire.
Every entity, list and platform label belongs to exactly one
feature, adjusted only by naming rules and by deduplication
against the user's instance. A conditional entity belongs to its
feature and is created only when the named modeling answer is
chosen.

**Core:**

- Projects and tasks. Entities: Project, Project Member, Project Section,
  Status Workflow, Task, Task Status, Team, Team Member. Conditional entities:
  Task Assignment (only when modeling question 1 answer b is chosen), Task
  Placement (only when modeling question 2 answer b is chosen). Lists: Project
  Status, Project Type, Task Priority, Task Type. Platform labels: Tag.

**Common:**

- Templates and recurring work. Entities: Project Template, Recurring Task,
  Template Task.
- Schedule and dependencies. Entities: Task Dependency.
- Work requests. Entities: Request Form. Conditional entities: Work Request
  (only when modeling question 3 answer a is chosen).
- Project status updates. Entities: Project Status Update.

**Also available:**

- Portfolios. Entities: Portfolio. Conditional entities: Portfolio Project
  (only when modeling question 4 answer b is chosen).
- Approvals. Entities: Approval, Approval Decision.
- Time tracking. Entities: Time Entry. Conditional entities: Timesheet (only
  when modeling question 5 answer b is chosen). Lists: Time Category.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point.

- Goals. Entities: Goal, Goal Period, Key Result.
- Client projects. Entities: Customer.
- Workload planning. Entities: Holiday, Resource Allocation, Time Off,
  Work Schedule.
- Project budgets. Entities: Hourly Rate, Project Budget, Project Expense.
- Risks and issues. Entities: Project Issue, Project Risk.
- Sprints. Entities: Sprint.

Similar products: Asana, ClickUp, monday.com, Smartsheet, Wrike,
Teamwork.com.

**Notes (modeling facts the build applies):**

- A Project names the Team it belongs to, which holds what a separate
  Workspace would; its Project Members say who takes part.
- Where logged time is the official time record of non-exempt employees in
  the United States, the Fair Labor Standards Act requires the employer to
  keep the hours worked each workday and the total each workweek for each of
  them, and to preserve these records. Each Time Entry therefore holds the
  person, the date and the hours, so that both totals can be read from it.
- Where logged time is the wage record of overtime-eligible employees in the
  United States, the time records that wage calculations are based on are
  kept for at least two years. Time Entries used this way must not be
  deleted before then.
- A subtask is a full Task that links to its parent Task, with the same
  fields at every level.
- The project of a Task is optional: a Task can stand on its own and stays
  when its project is removed.
- Each Task Status belongs to a Status Workflow, a named set of statuses,
  and each Project picks one Status Workflow. One Status Workflow is the
  default and also serves a Task without a project.
- A milestone is a Task with the milestone Task Type; its due date is the
  milestone date.
- Each Template Task belongs to one Project Template and is deleted with it.
- A Request Form stands apart from projects and can name the Project its
  requests go to.
- All request forms ask for the same information, kept in fields on the
  record a submitted form creates.
- Each Project Status Update belongs to one Project and is deleted with it.
- Portfolio is the only grouping above projects, and a Portfolio can have a
  parent Portfolio.
- Each Approval has one Approval Decision per approver, with the approver,
  decision, date and comment; a single approver is one Approval Decision.
- Each Approval belongs to one Task and is deleted with it.
- The person who asks for an Approval names its approvers each time.
- All approvers of an Approval decide in one round; the Approval holds the
  due date and the outcome.
- The task of a Time Entry is optional: time can also be logged on a Project
  or on general work, and the entry stays when its task is removed.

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

3. **Questionnaire or common answers.** The features above and the
   modeling questions below decide the scope. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features and modeling
   questions below. A feature or modeling choice the request already
   answers, in either direction, is taken as answered and is not asked
   again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common answers now."

   If the user chooses the common answers, or gives no preference, include
   the core feature and the common features (Templates and recurring work,
   Schedule and dependencies, Work requests, Project status updates), apply
   any feature choices already named in the request, and use the default
   modeling answers for included features. Also available features
   (Portfolios, Approvals, Time tracking) are included only when the request
   or questionnaire chooses them.

   If the user chooses the questionnaire, ask one bundled optional-features
   question listing every optional feature with the entities it holds, the
   common features marked as common. The core feature is always included and
   is not listed. Take the answer in one reply: "all", "none", "common", or
   the features the user wants. With one optional feature, ask in the
   singular. An included feature brings all its entities, lists and platform
   labels. Its conditional entities are created only when the named modeling
   answer is chosen. A feature that is not included brings none of them.

   Then ask the modeling questions below one per message, in list order: the
   question, the line under it when there is one, and the texts of its
   lettered answers in the same message, never their Builds lines, then wait
   for the answer before the next. Skip a modeling question when its feature
   was not included. Never ask for reply codes.

   **Modeling question 1: Can several people be responsible for the same
   task?**

   Choose yes if people share a task instead of splitting it up.

   - **a.** No, one person

     Builds: Task names its one responsible person; no Task Assignment is
     added.

   - **b.** Yes, several people

     Builds: Adds Task Assignment, one per person on the Task, with that
     person's planned hours.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 2: Can the same task be part of several projects?**

   Choose yes if two projects need to follow the very same task.

   - **a.** No, one project at most

     Builds: Task links directly to its Project and Project Section; no Task
     Placement is added.

   - **b.** Yes, several projects

     Builds: Adds Task Placement, which links one Task to one Project and
     holds its section and position there; a Task can have several.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 3: Does someone review each request before work on it
   is planned?**

   Choose no if every request is simply done.

   - **a.** Yes, it is reviewed first

     Builds: Adds Work Request with its own status and decision; it comes
     from a Request Form, and an accepted one links to the Task or Project
     it led to.

   - **b.** No, it becomes a task right away

     Builds: No Work Request; a submitted Request Form creates a Task, which
     keeps the form and the requester.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 4: Can a project belong to more than one portfolio?**

   Ask only if Portfolios is included.

   A portfolio is a group of projects you follow together, for example
   everything one department runs.

   - **a.** No, one portfolio

     Builds: Project links directly to one Portfolio; no Portfolio Project
     is added.

   - **b.** Yes, several portfolios

     Builds: Adds Portfolio Project, which links one Project to one
     Portfolio and keeps its rank and the date it was added.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 5: Do people hand in their hours for approval every
   week?**

   Ask only if Time tracking is included.

   - **a.** No, they only log hours

     Builds: Only Time Entry exists; no Timesheet is added.

   - **b.** Yes, as a weekly timesheet

     Builds: Adds Timesheet, one per person and week, with its own status
     and approver; a Time Entry stands on its own and links to the Timesheet
     when it is submitted.

   **a** is the common answer and applies if you don't answer.

   After the questionnaire or common answers, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Work Management" with slug `work-management`, exactly
   that name and slug, so the next run's check finds it. The
   decided entity list, adjusted by the modeling answers, is the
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
