# Dev Fundamentals
- [ ] package.json
- [ ] .env files
- [ ] codegen
- [ ] ts vs js

The best command:
`git reset --hard origin/master`

# Frontend
The frontend is built with Vue and has the following structure.

## Sitemap
>Refer to *router.js* and *index.vue* for each page  
<pre>
<b>/</b> <- Redirects to /app
<b>/app</b> (src/components/App/index.vue) <- Entry Point
<b>/app/exams</b> (src/components/App/Exam/index.vue)
<b>/app/admin</b> (src/components/App/Admin/index.vue)
<b>/auth</b> (src/components/Auth/index.vue)
<b>/site</b> (src/components/Site/index.vue)
</pre>

# Backend
The backend is built with Express.js and Node, exposes a GraphQL API, is hooked up to Firebase as a database, and has the following structure.
<img width="1118" alt="image" src="https://user-images.githubusercontent.com/60201391/232362719-bed4ff40-f3e9-4382-abc1-adb7e89fa4c0.png">

# Deployment
TBD