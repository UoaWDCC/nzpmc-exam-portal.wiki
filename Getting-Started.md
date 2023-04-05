A series of small checks for those new to this repository.

# Set Up
Follow the `README.md` files in both directories. This relies on Firebase credentials are properly issued. Note that there may be a limit to the number of private keys that is able to be generated. Use a service such as https://privnote.com/ to create a self destructing note to pass a private key for use with other members.

# Conventions
Review the Coding [[Conventions]] as given in this wiki.

# Ticket 000
## Update documentation with name
- Create a new branch from `master` of the form `000_add-name-[name]`. E.g., `000_add-name-john-chen`.
- Update your name on the outer `README.md` and commit this change using the prescribed conventions. E.g., `git add .`, `git commit -m 'doc: add name to readme'`. Then, push these changes with `git push -u origin 001_add-name-[name]`.
- Raise a pull request when you're satisfied with your change. Fill in the template as appropriate. Add yourself as the assignee and add the Tech Lead as a reviewer. Add another member of the team as a reviewer (try to pick someone different to other PR's raised).
- Paste the link to the PR to the `#pull-requests` channel on slack and tag the reviewers.
- If you've been marked/tagged as a reviewer, review this PR. Make sure to look at all files within this review to ensure everything that pertains to the change is expected. Ensure you mark it as approved, or request changes if need be.
- Once your PR is approved, merge it into master. Branch protection exists so that two approvals are required before a merge can be made.

# System Architecture
Review the System [[Architecture]] as given in this wiki.

# Resources
Review the recommended [[Resources]] as given in this wiki if assistance is needed in learning the tech stack.

# Milestones
Review the [[Milestones]] as given in this wiki to get an understanding of the progress in this project.


