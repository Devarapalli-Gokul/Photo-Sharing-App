# PhotoShare — Full-Stack Photo-Sharing Social App

A photo-sharing social network built on the **MERN stack** (MongoDB, Express, React, Node.js). Users register, upload photos, comment on each other's posts, like/dislike images, control who can see their content, and manage their own data — all backed by a session-authenticated REST API and a single-page React front end.

Developed iteratively as an Agile/Scrum team project, shipping features story-by-story across multiple sprints.

---

## What it does

- **Accounts & authentication** — registration, login, and logout with server-side sessions; protected routes that reject unauthenticated requests.
- **Photo upload & feeds** — users upload images (handled with Multer) that appear in their personal photo stream.
- **Commenting** — threaded comments on any photo, with author attribution and timestamps; a running comment count per photo.
- **Like / dislike voting** — users can react to other people's photos.
- **Privacy & sharing controls** — each photo can be made public, kept private, or restricted to a custom sharing list of specific users. Photos with no list stay public by default.
- **Profile insights** — a user's profile surfaces their *most recently uploaded* photo and their *most commented* photo as clickable thumbnails that jump straight into the full photo view.
- **Full account & content deletion** — users can delete individual comments, individual photos, or their entire account. Account deletion cascades through the database, removing the user's photos, their comments, and comments they left elsewhere — leaving no orphaned records. Users can only delete their own content.

## Architecture

A classic SPA + API split:

- **Front end** — React 17 single-page app with React Router for client-side navigation between the user list, user detail, and user photos views. UI built with Material UI (MUI). Bundled with Webpack + Babel.
- **Back end** — Express REST API on Node.js, with `express-session` for auth state and Multer for multipart file uploads.
- **Data** — MongoDB via Mongoose, with schemas for users, photos (embedding comments, likes, sharing lists, and privacy flags), and schema versioning.

### Data model

```
User    → first/last name, location, occupation, description, login + credentials
Photo   → file name, owner, timestamp, comments[], likes[], commentCount,
          sharingList[], isPrivate
Comment → text, timestamp, author (embedded in Photo)
```

### API surface (selected)

```
POST   /user                       Register a new user
POST   /admin/login                Log in (creates session)
POST   /admin/logout               Log out
GET    /user/list                  All users (sidebar)
GET    /user/:id                   User profile
GET    /photosOfUser/:id           A user's photos (privacy-filtered)
POST   /photos/new                 Upload a photo
POST   /commentsOfPhoto/:photo_id  Add a comment
POST   /photo/like/:photoId        Like / dislike a photo
GET    /user/recentPhoto/:userId           Most recent upload
GET    /user/mostCommentedPhoto/:userId    Most commented photo
DELETE /deletePhoto/:photoId       Delete a photo
DELETE /deleteComment/:commentId   Delete a comment
DELETE /deleteUser/:userId         Delete account (cascading)
```

## Tech stack

- **React 17**, React Router, Material UI (MUI)
- **Node.js + Express**, `express-session`, Multer
- **MongoDB + Mongoose**
- **Webpack**, Babel, ESLint (Airbnb config)

## Repository layout

```
.
├── components/         # React views
│   ├── loginRegister/  # auth screens
│   ├── topBar/         # navigation + sharing controls
│   ├── userList/       # user sidebar
│   ├── userDetail/     # profile + usage insights
│   └── userPhotos/     # photo feed, comments, likes
├── schema/             # Mongoose models (user, photo, schemaInfo)
├── webServer.js        # Express API server
├── loadDatabase.js     # database seeding
├── photoShare.jsx      # SPA entry point / router
└── webpack.config.js   # build config
```

## Getting started

```bash
npm install
npm run build           # bundle the React front end (or build:w to watch)
node loadDatabase.js    # seed MongoDB
node webServer.js       # start the API server
```

Then open the app at the served `index.html`. Requires a running local MongoDB instance.

## Engineering notes

Built using a Scrum workflow — features were scoped as user stories with point estimates and delivered across sprints (profile usage insights, photo visibility controls, cascading deletion, and like voting were among the later-sprint stories). The project emphasizes a clean REST contract between the React client and Express API, session-based access control, and referential integrity when data is removed.
