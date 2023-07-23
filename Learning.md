# Git

How do I create, edit, and merge a development branch?

Create new local branch.  
`git branch 000_test-branch`

View local branches.  
`git branch`

Switch HEAD to branch.  
`git checkout 000_test-branch`

Create remote version of branch.  
`git push -u origin 000_test-branch`

Now you can commit and push to the new branch as usual.  
`git add`  
`git commit`  
`git push`

If you need to collaborate on a branch, push your version of the branch as normal, and request they fetch it.  
`git push`  
`git fetch`  
`git checkout 000_test-branch`

When ready to merge, raise a PR on [GitHub](https://github.com/UoaWDCC/nzpmc-exam-portal/branches) and merge to master.  
Do your best to avoid merge conflicts, but if they do arise, message [stuck](https://discord.com/channels/1085807272694919189/1096032910861140028) on Discord for help.

# Writing Mutations for GraphQL

You may need to write mutations in order to perform operations relating to modifying data on firebase. 

The following are of interest if you wish to write mutations:
- `service/src/resolvers/mutationResolvers.ts`
   - It is necessary to add *new* mutations defined in the controllers to this file in order for the mutation to be accessible
- `service/src/controllers`
   - Contains the 'logic' relating to each mutation/query, note that it has already been grouped into files such as `user.ts, userQuiz.ts` so follow the convention or create any new ones if necessary. 
- `/service/src/schemas/*.graphql`
   - Contains the files that will be used by codegen on backend start to generate relevant types. `/service/src/schemas/mutations.graphql` specifically needs to be edited if a new mutation is to be added
## Example
Using the `addUser` mutation as an example

in `service/src/controllers/user.ts`

```
const addUser = async (
    id: string,
    displayName = '',
    email: string,
    photoURL: string,
    firstName: string,
    lastName: string,
    yearLevel: string,
    role: string,
) => {
    const user = new User()

    user.id = id
    user.displayName = displayName
    user.email = email.toLowerCase()
    user.photoURL = photoURL
    user.firstName = firstName
    user.lastName = lastName
    user.yearLevel = yearLevel
    user.role = role

    const newUser = await UserRepository.create(user)

    return await getUser(newUser.id)
}
```

and in `service/src/resolvers/mutationResolvers.ts` we have:

```
const addUserMutation: Resolver<
    Maybe<ResolverTypeWrapper<User>>,
    unknown,
    UserContext,
    RequireFields<MutationAddUserArgs, 'input'>
> = async (_parent, { input }, _context) => {
    const {
        displayName,
        email,
        photoURL,
        firstName,
        lastName,
        yearLevel,
        role,
        quizID,
    } = input

    ...OMMITTED

    const user = await addUser(
        userID,
        firebaseDisplayName,
        email,
        firebasePhotoURL || '',
        firstName,
        lastName,
        yearLevel || '',
        role || '',
    )
    ...OMMITTED
    return user
}
```

**Note**: We need to specify a `RequireFields<MutationAddUserArgs, 'input'>`, which can be found within the `/common/` folder in the base directory, and such is generated when codegen is run on startup TODO explain interaction between schema files and codegen


# Links to external learning resources
- [Agile](https://www.atlassian.com/agile#:~:text=Agile%20is%20an%20iterative%20approach,small%2C%20but%20consumable%2C%20increments.) (guide)
- [Git collaboration](https://www.atlassian.com/git/tutorials/syncing) (guide)
- [GraphQL](https://www.youtube.com/watch?v=ZQL7tL2S0oQ) (video)
- [VueJS](https://www.youtube.com/watch?v=qZXt1Aom3Cs) (video)
- The answers to all coding questions xd: [Stack Overflow](https://stackoverflow.com/)