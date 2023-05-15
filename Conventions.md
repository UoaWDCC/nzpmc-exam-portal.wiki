# Commits
- Label all commits with the commit type:
    - `feat` - new features
    - `fix`- bug fixes
    - `test` - creating/modifying tests
    - `style` - stylistic changes
    - `doc` - documentation
    - `refactor` - refactoring codebase
    - `chore` - small change which is not a refactor nor does it impact the codebase (e.g., redeploying)
- E.g. `feat: add login button to homepage`

# Branches
Branch name should be all lowercase and follow the format [ticket ID]_[ticket title] e.g. `014_user-login`. Ticket IDs are derived from the project board and should have 3 significant numbers (i.e. it would not be `1_do-something` but `001_do-something`).

# Pull Requests
PR title should be the same as the ticket title, with the ticket ID at the start. E.g., `014 User Login`.

A template can be found in the `.github` folder in the repo.

# Tickets
Templates of the **dev** (frontend/backend), **admin**, and **design** tickets can be found in the `.github` folder in the repo.

### Lifecycle (status)
- **Backlog:** Ticket is unassigned and in backlog
- **To Do:** Ticket is assigned to a sprint team but has not been started yet
- **In Progress:** Ticket is being worked on
- **To Review:** Ticket is completed by assignee and PR is raised
- **Completed:** Ticket is marked as done (PR merged to master after approvals to PR procured)

### Structure
Each ticket has up to four parts as laid out in the templates:

1. User story 
1. Acceptance Criteria
1. Definition of done
1. Notes

Not all tickets will require all five parts, especially admin and design tickets. Additionally, each ticket has a name and up to ten labels:

1. `Assignees`
1. `Labels` (unused)
1. `Milestone`
1. `Status`
1. `Linked pull requests`
1. `Repository` (nzpmc-exam-portal)
1. `Category` (frontend/backend/admin/design)
1. `Type` (dev tickets only - follows [commit conventions](https://github.com/UoaWDCC/nzpmc-exam-portal/wiki/Conventions#commits))
1. `Story points`
1. `Sprint`

You can find examples on our [Project Board](https://github.com/orgs/UoaWDCC/projects/23/views/1).

# Sprints
See the [[Sprints]] page for information about this project's development methodology, including meeting structure, standups, dev sessions etc.