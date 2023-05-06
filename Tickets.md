A template can be found in the `.github` folder in the repo.

# Lifecycle (Status)
- **Backlog:** Ticket is unassigned and in backlog
- **To Do:** Ticket is assigned to a sprint team but has not been started yet
- **In Progress:** Ticket is being worked on
- **To Review:** Ticket is completed by assignee and PR is raised
- **Completed:** Ticket is marked as done (PR merged to master after approvals to PR procured)


# Structure

There are dev (frontend/backend), admin, and design tickets.

Each ticket has up to five parts:

1. User story
1. Acceptance Criteria
1. Tests & Documentation
1. Definition of done
1. Notes

Not all tickets will require all five parts, especially admin and design tickets.  
Additionally, each ticket has a name and up to ten labels.

## User Story

As a **[user description]**,  
I want to be able to **[do specific actions]**,  
So that **[something useful happens]**.

E.g.  
As an **administrator with access to manage users**,  
I want to be able to **change a user's access level to read or write for articles**,  
So that **only people with write permissions are able to post new articles**.

Where required, we will use this user-centric format to concisely and accurately convey what is required.

## Acceptance Criteria

This is a checkbox of sub-tasks to provide more detail/guidance if a ticket is particularly long or complicated.  
Specific - unique to each ticket.

E.g.
- Admins can change a user's access level to read or write (not both).
- Read-level users can view all articles on the dashboard.
- Write-level users have the same read access as read-level users.
- Only write-level users can create or edit articles.

## Tests & Documentation

This is a list of the tests that must be written & passed and documentation that must be added to the GitHub wiki in order for the ticket to be marked as complete.

You may write more if you feel it would help!

## The Definition of Done

This is a checkbox of sub-tasks that must be done for each ticket for it to be marked as complete.  
General - duplicated across all tickets of a particular category.

### Dev
- Acceptance criteria met.
- Required tests written.
- Required documentation added to GitHub wiki.
- PR raised and reviewed by 2 team members.
- PR merged into master/feature branch.

### Admin
- TODO

### Design
- TODO

## Notes

Includes:
- Context
- Links
- Screenshots/gifs
- Notes
- Etc

## Labels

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