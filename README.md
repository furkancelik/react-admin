# react-admin

**English** · [Türkçe](README.tr.md)

React admin panel for my GraphQL API (2020): admin users, posts and a file manager, built with Apollo Client and React Bootstrap.

> **Status:** Archived. Boilerplate from 2020, kept for reference; no longer maintained.

I wrote this in April 2020 as the admin front end of [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb); the two repositories were created on the same night. Compared with [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) it drops AdminLTE and jQuery for my own SCSS theme on React Bootstrap, and keeps UI state (flash messages, theme) in Apollo's local cache instead of a separate store. The UI is in Turkish and the app runs under the `/admin` path.

## Features
- Login with a JWT kept in `localStorage`; the session is checked with the `me` query.
- Admin users: list with column filters, sorting and paging, create, edit (password optional), detail, and delete with an optimistic update.
- Posts: title, rich text (CKEditor 4), plus an image and a document picked from the file manager.
- File manager: folder navigation with breadcrumbs, multi-file upload over GraphQL (`apollo-upload-client`), new folder, rename, delete, search by name, image previews and skeleton loading.
- The file manager also opens as a modal picker in forms and as CKEditor's file browser (`/admin/file-manager`).
- Dark / light theme switch and flash messages kept in Apollo local state (`@client`).
- Dashboard with placeholder statistic boxes.

## Tech stack
- React 16.13, react-scripts 3.4
- Apollo Client 2.6 (`apollo-client`, `@apollo/react-hooks` 3.1, `apollo-link-context`, `apollo-upload-client` 13), graphql 14
- React Bootstrap 1.0, Bootstrap 4.4, Sass (`node-sass` 4.13)
- react-table 7, ckeditor4-react 1.1, react-moment, react-content-loader, react-toggle, Font Awesome 5

## Project structure
```text
src/
  store/
    index.js        # Apollo Client: auth link, upload link, local resolvers
    Queries/        # GraphQL documents for users, posts and the file manager
    Fragment/       # shared User / Post fragments
    FlashMessage/   # flash messages in local state
    Theme/          # dark / light theme in local state
  pages/            # Dashboard, Login, Users, Posts, FileManager, NoMatch
    Users/index.js  # per-module constants: route, queries, page titles
  components/       # Layout, FileManager (+ modal picker), InfoBox, MenuItem, Loader
  include/          # CKEditor, react-table and moment wrappers
  thema/style.scss  # dark and light theme
```

## Running locally
Start [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) first; this app calls it at `http://localhost:4000/graphql` (see `src/config.js`). Then:
```bash
yarn install
yarn start
```
Open `http://localhost:3000/admin` and log in with a user from the API (for example the one its `yarn seed` command creates).

> Written for React 16.13 and Create React App 3.4 in 2020; `node-sass` 4.13 does not build on current Node versions, so it will need updates to run today.

## Architecture family

From 2018 to 2020 I built websites on a GraphQL API + React admin panel architecture and kept reworking it. These repositories are the versions that ended up on GitHub:

| Year | Repository | Role | Key technology |
| --- | --- | --- | --- |
| 2018 | [cms](https://github.com/furkancelik/cms) | Admin panel (CMS start) | React 16, MobX 4, AdminLTE 2 |
| 2019 | [graphql-boilerplate](https://github.com/furkancelik/graphql-boilerplate) | API boilerplate | Apollo Server (Express), Mongoose, bcrypt, JWT |
| 2019 | [react-admin-v0.1](https://github.com/furkancelik/react-admin-v0.1) | Admin panel | AdminLTE 3, Apollo Client hooks, JWT login |
| 2020 | [graphql-dataloader](https://github.com/furkancelik/graphql-dataloader) | Experiment | MongoDB driver, DataLoader, N+1 query logging |
| 2020 | [gql-api](https://github.com/furkancelik/gql-api) | API | PostgreSQL, DataLoader, JWT, schema merging |
| 2020 | [graphql-api-mongodb](https://github.com/furkancelik/graphql-api-mongodb) | API | Mongoose, DataLoader, JWT, file uploads |
| 2020 | [react-admin](https://github.com/furkancelik/react-admin) | Admin panel | Apollo Client, React Bootstrap, file manager |

`react-admin` is the last admin panel in the family and the front end of `graphql-api-mongodb`: every query, mutation and file-manager operation it sends matches that API's schema. It grew out of `react-admin-v0.1`.
