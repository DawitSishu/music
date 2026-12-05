# Music: song library manager

A full-stack app for managing a personal song library: add, edit, delete, search, and paginate songs, with a statistics view that charts the library by genre, artist, and album. The React client uses Redux Toolkit with Redux-Saga for side effects, and talks to an Express and MongoDB REST API.

**Live demo:** https://music-tawny-sigma.vercel.app (the client is deployed on Vercel and calls an API hosted on Render)

## Features

- Create, update, and delete songs (title and artist are required; album and genre are optional)
- Client-side search across title, artist, and album, with pagination
- Statistics dashboard: totals for songs, artists, albums, and genres, pie charts by genre and artist, and a bar chart of songs per album (Chart.js)
- Server-side aggregation with MongoDB (`$group`, `$addToSet`) behind a single `/stats` endpoint
- Consistent JSON error responses from a central Express error handler
- Dockerfile for the API

## Stack

| Layer | Tech |
|-------|------|
| Client | React 18, TypeScript, Vite, Redux Toolkit, Redux-Saga, Material UI, Emotion, Chart.js, Axios |
| API | Node.js, Express, Mongoose |
| Database | MongoDB |
| Deployment | Vercel (client), Render (API), Docker |

## API

Base path: `/api/songs`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | List all songs |
| POST | `/create` | Create a song (`title`, `artist`, optional `album`, `genre`) |
| GET | `/stats` | Aggregate statistics for the whole library |
| GET | `/:id` | Get one song |
| PUT | `/:id` | Update a song |
| DELETE | `/:id` | Delete a song |

## Running locally

Prerequisites: Node.js 18+ and a MongoDB database (local or Atlas).

**API**

```bash
cd server
npm install
# create server/.env
#   DB_URI=<your MongoDB connection string>
#   PORT=5000        (optional, defaults to 5000)
npm run dev
```

Or with Docker:

```bash
cd server
docker build -t music-api .
docker run -p 5000:5000 --env DB_URI="<your MongoDB connection string>" music-api
```

**Client**

The client's API base URL is set in `client/src/services/ApiHandler.ts` and points at the deployed API. To use your local API, change it to `http://localhost:5000/api/songs`, then:

```bash
cd client
npm install
npm run dev
```

## Project layout

```
client/src/Components/   SongList, CreateSong, UpdateSong, Stats
client/src/redux/        Redux Toolkit slices, store, and Redux-Saga sagas
client/src/services/     Axios API handler
server/Controllers/      Request handlers, including the stats aggregation
server/Models/           Mongoose Song model
server/Routes/           Express routes
server/Middlewares/      Central error handler
```

## Known limitations

- No authentication; every endpoint is public.
- The API base URL is hard-coded in the client instead of coming from an environment variable.
- No automated tests yet.
