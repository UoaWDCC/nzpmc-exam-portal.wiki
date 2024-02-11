A series of small checks for those new to this repository.

Also, see last client meeting for onboarding: https://docs.google.com/document/d/1CQkgcqoYMhv646GBb0ZmY1X29VszEMV2Mp0iD4LdpZc/edit#heading=h.9kvlbpedblmp

# Set Up
Follow the `README.md` file instructions in both the `service` and `client` directories. This relies on Firebase credentials being properly issued. Note that there may be a limit to the number of private keys that can be generated. Use a service such as https://privnote.com/ to create a self-destructing note to pass a private key for use with other members.

Note that the file `resolvers-types.ts` will be automatically regenerated upon running the backend. 
<kbd>ctrl</kbd> + <kbd>c</kbd> can be used to safely terminate processes.

# Conventions and Learning
Review the Coding [[Conventions]] as given in this wiki. Additionally, ensure you're comfortable with the content provided on the [[Learning]] page.

# Induction
## Task 1: Perform authenticated query on backend
- Navigate to the Firebase project and add a user login under authentication. Copy your userId. Remember your email and user ID.
- Add a user document to Firebase by running `yarn run add-user -- [userId]` in the root directory. Alternatively, set the `.env` variable `USER_ID` in the backend folder with your userId. Then, you may just run `yarn run add-user` in the root directory. This removes the need to constantly fetch your user ID.
- Now run `yarn run service-dev -- [userId]` in the root directory. This should log you in programmatically and spin up the server. This should provide you with a JWT (JSON Web Token) authorization header. Again, the alternative command is `yarn run service-dev`.
- Navigate to `/graphql` on the server.
- Add the JWT as a new Authorization header in the headers tab.
- Attempt to query the server (see below).

E.g.
```
query Query {
  currentTime
}
```

<img width="1088" alt="image" src="https://user-images.githubusercontent.com/60201391/231908321-ebc5f4e4-aa7c-482d-af7b-67160c3196b8.png">

## Task 2: Run frontend
- With the backend running, run the frontend (you will need to open a new terminal). This is done via the `yarn run client` command in the root directory. In addition, ensure that a user document is already created (see Task 1).
- Return to the frontend and log in with the email and password you used to create the account.
- Ensure you can navigate to the following site, and that the info box is blue not red. A red box most likely means the backend is not running properly on your device.
<img width="1126" alt="image" src="https://user-images.githubusercontent.com/60201391/231909174-92645813-7f2c-487d-9691-03f368e6a7c5.png">

## Task 3: Ticket 000 Update documentation with name
- Create a new branch from `main` of the form `000_add-name-[name]`. E.g., `000_add-name-john-chen`. You can do this by typing `git checkout -b [branchName]`
- Update your name on the outer `README.md` and commit this change using the prescribed conventions. E.g., `git add .`, `git commit -m 'doc: add name to readme'`. Then, push these changes with `git push -u origin 000_add-name-[name]`.
- Raise a pull request when you're satisfied with your change. Fill in the template as appropriate. Add yourself as the assignee and add the Tech Lead as a reviewer. Add another member of the team as a reviewer (try to pick someone different to other PR's raised).
- Paste the link to the PR to the `pull-requests` channel on Discord and tag the reviewers.
- If you've been marked/tagged as a reviewer, review this PR. Make sure to look at all files within this review to ensure everything that pertains to the change is expected. Ensure you mark it as approved, or request changes if need be.
- Once your PR is approved, merge it into main. Branch protection exists so that two approvals are required before a merge can be made.

# Next steps
1. Review the [[Repository Structure]] as given in this wiki.
1. Check out all the links to resources and tools you'll be using on the [[Links]] page.
1. Review the [[Milestones]] as given in this wiki to understand the long-term progress of this project.


