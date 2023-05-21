WDCC follows Scrum methodology (part of Agile). This just means we break down development into small time chunks called sprints to allow continuous deployment and feedback (as opposed to launching everything at once, at the end). We'll work with two-week-long sprints in teams of at least two. Each sprint will consist of backlog refinement, ticket allocation, development, and a retrospective.

There is an in-depth article on Agile in [[Links]] if you want to learn more.


# Overview

Sprint cycle length: 2 weeks  
Sprint team size: 2

### First Week
- `Mon`: Planning Meeting (10am - 12pm, 260-205)
- `Thu`: Discord Standup

### Second Week
- `Mon`: Mid-Sprint Meeting (10am - 12pm, 260-205)
- `Thu`: Discord Standup
- `Sun`: Backlog Refinement (leads)

Development sessions are flexible and managed by each sprint team.


# Planning Meeting

Time: Mondays, 10:05 am - 11:55 am  
Location: 260-205

We'll meet on the first Monday of each sprint to review the previous sprint and plan for the next one. This'll help us maintain a clear sense of direction while having the flexibility to incorporate feedback!

Consists of a sprint review and sprint planning.

## Sprint Review

~ 30 min

### Debrief

The first task of any sprint is to review what work was completed last sprint cycle, and what work still needs to be done.

Don't worry if you haven't completed everything you were allocated last cycle! We expect you to give tasks your best shot, but if you come up against technical issues or you're suddenly swamped with work, that's okay. We'll review what still needs to be done and insert it into the upcoming sprint.

### Retrospective

A sprint retro is about getting feedback. We'll use EasyRetro Boards to do this efficiently!

<img width="960" alt="image" src="https://user-images.githubusercontent.com/121474948/233351691-f5125342-d330-4556-84b1-28d962ca4e45.png">

I encourage you to keep these four categories in the back of your mind as you go about your tasks in each sprint. During the meeting, we'll contribute to the board and discuss the points as they come up, and just before moving on, we'll collate everything into a few action points.

## Sprint Planning

~ 45 min

### Sprint Goal

We'll kick off planning by quickly reviewing the project backlog. Then we'll decide on a sprint goal and select relevant tickets to bring into the sprint.

If you're unfamiliar with the WDCC ticket structure, see the [[Conventions]] page or the section on [Ticket structure (in-depth)](#ticket_structure).

### Storypointing

Storypointing refers to assigning tickets a 'storypoint' score based on the complexity of the user story. They're designed to be relative - it is more useful to measure 'x% of what I can do in a sprint' than 'x hours' since we're all at different levels of understanding.

As a loose guide:
- Aim to have 10 - 20 storypoints per sprint depending on your experience.
- Allocate storypoints with this question: what proportion of the sprint would it take you to do this task, alone?  
(As in mostly by yourself, but still able to ask questions to others.)

1. E.g. you're someone who usually takes on 15 storypoints per sprint.
1. You estimate a task would take you 1/3 of a sprint to do by yourself.
1. => Assign the ticket 5 storypoints.

For each ticket, we'll first reread the user story and DoD in more detail and define any points of unclarity as a team. We'll then play a round of AgilePoker to generate an average storypoint for the ticket, and follow up on any outlying storypoints.

### Ticket Assignment

The final part of a planning meeting will involve creating teams of 2 - 3 and assigning tickets to each team based on preference and storypoint. We'll aim to pair more experienced and less experienced members together and shuffle these teams frequently so everyone gets a chance to learn and contribute in a range of supportive environments.


# Mid-Sprint Meeting

Time: Mondays, 10:05 am - 11:55 am  
Location: 260-205

We'll meet on the second Monday of each sprint to check in on how everyone is going, and adjust sprint goals/ticket details if needed.

Consists of an in-person standup and dev session.

## In-Person Standup

~ 30 min

This standup will follow the same format as the Thursday Discord standups, only one by one as we're in person. Members of the same sprint team will speak consecutively. (So sit together if possible!)

## Dev Session

Very flexible, and optional - stick around if you want!

May consist of an organised teaching session, group development session, or just Q&A/coding help depending on necessity/team preferences.


# Backlog Refinement

~ 30 min (leads)

There is a [ticket-requests](https://discord.com/channels/1085807272694919189/1096034983526813767) channel on the Discord where you can submit ticket ideas/bugs to be considered in the next sprint.

The PM and TL will constantly update the Project Board backlog based on these, and will prepare a list of proposed tickets before each sprint planning meeting to streamline the planning process. Only leads are obligated to do backlog refinement, but anyone is welcome to help if they're keen!


# Discord Standups

~ 10 min

Every Thursday, we'll each post a Discord status message in the [standups](https://discord.com/channels/1085807272694919189/1092009126441275392) channel to help get everyone up to speed on how everyone else is going.
You can post at any time on Thursday, and the message you post will be heavily templated to save you (and others reading) time. Each of these can be a single line response :)

1. Updates since last meeting/standup
1. What you're currently working on
1. Any blockers?
1. Status (on track?)
1. Optional: small announcements or anything else you think would be useful for others to see

If needed, we can adjust sprint goals/ticket details based on what's brought up in these standups.


# Dev Sessions

~ 2-3 h per week

These are flexible and fully up to the discretion of each sprint team. Make sure you plan out mini-milestones with your team at the start of the sprint, and stay in constant communication so everyone's on the same page!


***



<h1 id="ticket_structure">Ticket structure (in-depth)</h1>

### Lifecycle (Status)
- **Backlog:** Ticket is unassigned and in backlog
- **To Do:** Ticket is assigned to a sprint team but has not been started yet
- **In Progress:** Ticket is being worked on
- **To Review:** Ticket is completed by assignee and PR is raised
- **Completed:** Ticket is marked as done (PR merged to master after approvals to PR procured)

There are dev (frontend/backend), admin, and design tickets.

### Structure
Each ticket has up to four parts:

1. User story
1. Acceptance Criteria
1. Definition of done
1. Notes

Not all tickets will require all four parts, especially admin and design tickets.  
Additionally, each ticket has a name and up to ten labels.

### User Story

As a **[user description]**,  
I want to be able to **[do specific actions]**,  
So that **[something useful happens]**.

E.g.  
As an **administrator with access to manage users**,  
I want to be able to **change a user's access level to read or write for articles**,  
So that **only people with write permissions are able to post new articles**.

Where required, we will use this user-centric format to concisely and accurately convey what is required.

### Acceptance Criteria

This is a checkbox of sub-tasks to provide more detail/guidance if a ticket is particularly long or complicated.  
Specific - unique to each ticket.

E.g.
- Admins can change a user's access level to read or write (not both).
- Read-level users can view all articles on the dashboard.
- Write-level users have the same read access as read-level users.
- Only write-level users can create or edit articles.

### Tests & Documentation

This is a list of the tests that must be written & passed and documentation that must be added to the GitHub wiki in order for the ticket to be marked as complete.

You may write more if you feel it would help!

### The Definition of Done

This is a checkbox of sub-tasks that must be done for each ticket for it to be marked as complete.  
General - duplicated across all tickets of a particular category.

**Dev:**
- Acceptance criteria met.
- Required tests written.
- Required documentation added to GitHub wiki.
- PR raised and reviewed by 2 team members.
- PR merged into master/feature branch.

**Admin:**
- TODO

**Design:**
- TODO

### Notes

Includes:
- Context
- Links
- Screenshots/gifs
- Notes
- Etc

### Labels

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
***
