# Dev Fundamentals
- [ ] package.json
- [ ] .env files
- [ ] codegen
- [ ] ts vs js

The best command:
`git reset --hard origin/master`

# Yarn
The Yarn version for this project has been set to `1.22.19`. 

Yarn workspaces has also been set up with three workspaces: `@nzpmc-exam-portal/service`, `@nzpmc-exam-portal/client`, and `@nzpmc-exam-portal/common` in each corresponding directory (i.e., the `service`, `client`, and `common` directories).

The `@nzpmc-exam-portal/common` workspace has been set up to contain modules/files that may be used in both the `service` and `client` (by including the workspace as a dependency in the `package.json` files in both the `service` and `client`). To use modules/files from the workspace, it can be imported with the reference: `@nzpmc-exam-portal/common/<path to file>`.

# Frontend (client)
[WDCC NZMPC Frontend Deep Dive 24/04/23 (YouTube)](https://youtu.be/dyTYhIWo5CQ?t=64)

The frontend is built with Vue and has the following structure.

## Sitemap
>Refer to *router.js* and *index.vue* for each page  
<pre>
<b>/</b> <- Redirects to /app
<b>/app</b> (src/components/App/index.vue) <- Entry Point
<b>/app/exams</b> (src/components/App/Exam<b>s</b>/index.vue)
<b>/app/exam/:quizID</b> (src/components/App/Exam/index.vue)
<b>/app/exam/:quizID/:questionID</b> (src/components/App/Exam/Question/index.vue) <- 
<b>/app/admin</b> (src/components/App/Admin/index.vue)
<b>/auth</b> (src/components/Auth/index.vue)
<b>/site</b> (src/components/Site/index.vue)
</pre>
*Components for each page are contained in the same folder as their *index.vue**

*Please see ["Exam pages"](#exam-pages) section for details about the **/app/exam/:quizID** route*

## Block Diagram 
![image](https://user-images.githubusercontent.com/100653148/233331036-b12233f0-3ac6-4587-ba8a-ef05a035c9e3.png)

## Entry Point
On loading of **/**, there is a redirect to **/app**, which then either:
- Redirects to **/auth** if the current user is not authenticated or does not exist
- Redirects to **/app/exams** if the current user is authenticated and exists

## Authentication
The **/auth** route has allows the user to sign in or sign up, and redirects back to **/app** on successful completion. This authentication is handled by firebase.

<h2 id="exam-pages"> Exam pages </h2>

![image](https://user-images.githubusercontent.com/100653148/232413925-9c540d5a-a9da-416b-a418-d8a6f55a947d.png)

*Sample document from collection *UserQuizs**
> **Green** is the id passed as the parameter to **/app/exam/:quizID** and note that the **red** userID **MUST** be the currently logged in user for the exam to appear, otherwise you will get the following:

![image](https://user-images.githubusercontent.com/100653148/232415083-7bef34ba-d438-4512-8b8f-217b2f07f303.png)

>Example

![image](https://user-images.githubusercontent.com/100653148/232413116-1ef3cbba-59ac-46c4-84f8-ae9c4c328740.png)

![image](https://user-images.githubusercontent.com/100653148/232413035-85fd922a-96f1-4903-a54f-e489c266706a.png)

## UI Library
The NZPMC frontend uses [Vuetify](https://vuetifyjs.com/en/), a material UI component library

Click [this link](https://vuetifyjs.com/en/components/all/) for styling/premade component options

# Backend (service)
[WDCC NZPMC Backend Deep Dive 17/04/23 (YouTube)](https://youtu.be/73f8l6a5BBk?t=1746)

The backend is built with Express.js and Node, exposes a GraphQL API, is hooked up to Firebase as a database, and has the following structure.

<img width="1118" alt="image" src="https://user-images.githubusercontent.com/60201391/232362719-bed4ff40-f3e9-4382-abc1-adb7e89fa4c0.png">

# Deployment
TBD