# Ticket Lifecycle
- **Backlog:** Ticket has not been started yet and is unassigned
- **To Do:** Ticket has not been started yet and is assigned to both an individual and to be worked on this sprint
- **In Progress:** Ticket is being worked on
- **To Review:** Ticket is completed by assignee and PR is raised.
- **Completed:** Ticket is marked as done (PR merged to master after approvals to PR procured)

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
