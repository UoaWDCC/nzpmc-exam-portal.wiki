A series of small checks for those new to this repository.

# Set Up
Follow the `README.md` files in both directories. This relies on Firebase credentials being properly issued. Note that there may be a limit to the number of private keys that is able to be generated. Use a service such as https://privnote.com/ to create a self-destructing note to pass a private key for use with other members.

Note that the file `resolvers-types.ts` will be automatically regenerated upon running the backend. You can safely discard these changes in git.  
<kbd>ctrl</kbd> + <kbd>c</kbd> can be used to safely terminate processes.

### Yarn vue3_migration changes (created 04/05/23)
Note that once migration to Vue 3 has been completed and vue3_migration has been merged into master, as part of the accompanying changes, npm will be replaced with Yarn for development. As part of setup, `yarn install` will only have to be run in the root directory, rather than in both the `server` and `client` directories. Then, `yarn run dev` should be run in each directory to start up the backend and frontend for development.

As part of this change, Yarn workspaces has also been set up with three workspaces: `@nzpmc-exam-portal/server`, `@nzpmc-exam-portal/client`, and `@nzpmc-exam-portal/common` in each corresponding directory (i.e., the `server`, `client`, and `common` directories).

The `@nzpmc-exam-portal/common` workspace has been set up to contain modules/files that may be used in both the `server` and `client` (by including the workspace as a dependency in the `package.json` files in both the `server` and `client`). To use modules/files from the workspace, it can be imported with the reference: `@nzpmc-exam-portal/common/<path to file>`.

TODO: update READMEs with this information once vue3_migration has been merged into master

# Conventions
Review the Coding [[Conventions]] as given in this wiki.

# Induction
## Task 1: Perform authenticated query on backend
- Navigate to the firebase project and add a user login under authentication. Copy your userId.
- Execute `npm run login -- [userId]`. This should provide you with a JWT (JSON Web Token) authorization header.
- Alternatively, set the `.env` variable `USER_ID` with your userId. Then, run `npm run login`. This removes the need to constantly fetch your user ID.
- Run the server and navigate to `/graphql`.
- Add the JWT as a new Authorization header in the headers tab.
- Attempt to query the server (see below).

E.g.
```
query Query {
  currentTime
}
```

<img width="1088" alt="image" src="https://user-images.githubusercontent.com/60201391/231908321-ebc5f4e4-aa7c-482d-af7b-67160c3196b8.png">

- You should get an admin role error when trying to run
```
query Query {
  users {
    users {
      displayName
    }
  }
}

```

<img width="1128" alt="image" src="https://user-images.githubusercontent.com/60201391/231909602-d7748a78-6f0f-41af-9ea1-352263163888.png">


## Task 2: Perform authenticated query with admin claim on backend
- Execute `npm run admin -- [userId]` or `npm run admin`. Make sure this is done after you log in.
- Run `npm run login` again to generate a new (admin) JWT and add as header. Ensure the new header is ticked.
- You should now be able to perform the following query.
- Note that `npm run user` can be used to remove admin privileges.

E.g.
```
query Query {
  users {
    users {
      displayName
    }
  }
}

```

<img width="1128" alt="image" src="https://user-images.githubusercontent.com/60201391/231906633-a402a32f-3ea5-4bda-9919-f0726f565642.png">

## Task 3: Run frontend
- With the backend running, run the frontend (you will need to open a new terminal).
- If you have not yet created an account, you will need to do so in Firebase. In Firebase, navigate to <kbd>Authentication</kbd> > <kbd>Users</kbd> and click <kbd>Add user</kbd>. Enter your email and a password in the pop-up that follows. If your email is already in the database, you may need to first delete the existing account (via <kbd>...</kbd> dropdown) before creating a new one.
- Return to the frontend and log in with the email and password you used to create the account.
- Ensure you can navigate to the following site, and that the info box is blue not red. A red box most likely means the backend is not running properly on your device.
<img width="1126" alt="image" src="https://user-images.githubusercontent.com/60201391/231909174-92645813-7f2c-487d-9691-03f368e6a7c5.png">

## Task 4: Ticket 000 Update documentation with name
- Create a new branch from `master` of the form `000_add-name-[name]`. E.g., `000_add-name-john-chen`. You can do this by typing `git checkout -b [branchName]`
- Update your name on the outer `README.md` and commit this change using the prescribed conventions. E.g., `git add .`, `git commit -m 'doc: add name to readme'`. Then, push these changes with `git push -u origin 000_add-name-[name]`.
- Raise a pull request when you're satisfied with your change. Fill in the template as appropriate. Add yourself as the assignee and add the Tech Lead as a reviewer. Add another member of the team as a reviewer (try to pick someone different to other PR's raised).
- Paste the link to the PR to the `pull-requests` channel on Discord and tag the reviewers.
- If you've been marked/tagged as a reviewer, review this PR. Make sure to look at all files within this review to ensure everything that pertains to the change is expected. Ensure you mark it as approved, or request changes if need be.
- Once your PR is approved, merge it into master. Branch protection exists so that two approvals are required before a merge can be made.

# System Architecture
Review the System [[Architecture]] as given in this wiki.

# Resources
Review the recommended [[Resources]] as given in this wiki if assistance is needed in learning the tech stack.

# Milestones
Review the [[Milestones]] as given in this wiki to get an understanding of the progress in this project.


