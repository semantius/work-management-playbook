---
name: work-management-playbook
description: >-
  Build a free Work Management module on Semantius. Use for requests to build
  a Work Management, project management, task management or project tracking
  system, in any wording. Typical entities: Task, Tag, Project, Team, Team
  Member, Project Phase, Workflow, Workflow Stage, Recurring Task, Milestone,
  Project Template, Template Task, Checklist Item, Work Request, Department,
  Task Dependency. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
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

- Tasks. Entities: Task, Tag. Enums: Task Type.
- Projects. Entities: Project. Enums: Project Type.
- Teams. Entities: Team, Team Member.

**Common:**

- Project phases. Entities: Project Phase.
- Team-specific workflows. Entities: Workflow, Workflow Stage.
- Recurring tasks. Entities: Recurring Task.
- Milestones. Entities: Milestone.
- Project templates. Entities: Project Template, Template Task.
- Task checklists. Entities: Checklist Item.
- Work requests. Entities: Work Request, Department. Enums: Request Type.
- Task dependencies. Entities: Task Dependency.

**Also available:**

- Request forms with own questions. Entities: Form Question, Request Answer,
  Request Form, Department, Work Request. Enums: Request Type.
- Approvals. Entities: Approval.
- Portfolios. Entities: Portfolio.
- Project members and roles. Entities: Project Member. Enums: Project Role.
- Client projects. Entities: Client.
- Time tracking. Entities: Time Entry. Enums: Time Category.
- Sprints. Entities: Sprint.
- Goals. Entities: Goal.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point. Reuse the ones
the module already has.

- Task templates. Entities: Task Template.
- Tasks in several projects. Entities: Task Project Link.
- Issue log. Entities: Project Issue.
- Project budgets. Entities: Project Budget, Project Expense.
- Risk register. Entities: Project Risk.
- Several people on one task. Entities: Task Assignment.
- Workload and capacity planning. Entities: Resource Allocation, Work
  Schedule.
- Time off in planning. Entities: Time Off.
- Key results. Entities: Goal, Key Result.
- Meetings with agendas. Entities: Agenda Item, Meeting.
- Approvals in several steps. Entities: Approval, Approval Step.
- Hourly rates. Entities: Hourly Rate, Job Role, Time Entry.
- Proofing of designs and documents. Entities: Proof, Proof Review, Proof
  Version.
- Timesheet approval. Entities: Time Entry, Timesheet.
- Decision log. Entities: Project Decision.
- Lessons learned. Entities: Lesson Learned.
- Plan baselines. Entities: Baseline Task, Project Baseline.
- Planning for open roles. Entities: Job Role, Open Role.
- Project change requests. Entities: Project Change Request.
- Project scoring. Entities: Project Score, Scoring Criterion.
- Skills of people. Entities: Person Skill, Skill.
- Equipment booking. Entities: Equipment, Equipment Booking.
- Weighted goal contributions. Entities: Goal, Goal Contribution.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Customer Relationship Management (Client)
- Human Resources Management (Department, Skill)
- Accounting and Billing (Client, Department)
- IT Service Management (Client, Department)
- Software Development Management
- Document and Knowledge Management
- Team Communication

Similar products: Asana, ClickUp, monday.com, Smartsheet, Wrike,
Teamwork.com, Microsoft Planner.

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
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now."

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Project phases, Team-specific
   workflows, Recurring tasks, Milestones, Project templates, Task
   checklists, Work requests, Task dependencies), and apply any feature
   choices already named in the request. Also available features (Request
   forms with own questions, Approvals, Portfolios, Project members and
   roles, Client projects, Time tracking, Sprints, Goals) are included only
   when the request or questionnaire chooses them.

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
