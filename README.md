# ignite_lab

Event platform built during Rocketseat's Ignite Lab in 2022: a video-lesson site with a sidebar of lessons, a lesson page per slug and a subscription form.

- Content and subscribers come from a headless CMS (GraphCMS) through GraphQL
- Typed queries and mutations generated with GraphQL Code Generator
- Routing with React Router, styling with Tailwind CSS

**Stack:** React · TypeScript · Vite · Apollo Client · GraphQL · Tailwind CSS

Create `event-platform/.env.local` with your GraphCMS endpoint and a read token:

```bash
VITE_API_URL=https://<region>.graphcms.com/v2/<project-id>/master
VITE_API_ACCESS_TOKEN=<your-token>
```

```bash
cd event-platform
npm install
npm run dev
```
