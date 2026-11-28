# City Tour Booking

A small React single-page app for booking guided city tours around Finland. Pick one of six
cities (Helsinki, Tampere, Turku, Oulu, Kuopio, Joensuu), read about it and the sights the tour
visits, then send a booking request with your name, phone number and city.

![Home page with the six cities](docs/screenshots/home.jpg)

![A city page with the places included in the tour](docs/screenshots/city.jpg)

## Tech stack

- [React 16](https://react.dev/) bootstrapped with Create React App (`react-scripts` 3.4)
- [React Router 5](https://v5.reactrouter.com/) for the city pages (`/helsinki`, `/tampere`, ...) and `/book`
- [Firebase Hosting](https://firebase.google.com/docs/hosting) for deployment (`firebase.json`)

## Project structure

```
public/            index.html and the city photos (helsinki.jpg, tampere.jpg, ...)
src/
├── App.js         Routes and page footer
├── index.js       Mounts the app inside a BrowserRouter
└── components/
    ├── home.js    City picker
    ├── helsinki.js, tampere.js, turku.js, oulu.js, kuopio.js, joensuu.js
    │              One page per city: photo, description, places on the tour
    ├── book.js    Booking page
    └── form.js    Booking form with simple validation
```

## Running locally

You need [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/mhkbgd/citytour.git
cd citytour
npm install
npm start
```

The app opens at <http://localhost:3000>.

### Node version

This project uses `react-scripts` 3.4, which was made for Node 12 to 16. The easiest option is
Node 16 (there is an `.nvmrc`, so `nvm use` picks it up).

On Node 17 or newer, `npm start` and `npm run build` stop with
`error:0308010C:digital envelope routines::unsupported`. Tell Node to allow the older
OpenSSL algorithms and it works:

```bash
# macOS / Linux
NODE_OPTIONS=--openssl-legacy-provider npm start

# Windows (PowerShell)
$env:NODE_OPTIONS="--openssl-legacy-provider"; npm start
```

## Available scripts

| Command | What it does |
| --- | --- |
| `npm start` | Runs the dev server with hot reload on port 3000 |
| `npm run build` | Makes an optimized production build in `build/` |
| `npm test` | Runs the tests in watch mode |

## Deploying

The app is set up for Firebase Hosting. All routes are rewritten to `index.html`, so the city
pages work on refresh.

```bash
npm run build
npx firebase-tools login
npx firebase-tools deploy --only hosting
```

`.firebaserc` points to the Firebase project `citytour-mhkbgd`. To deploy to your own project,
run `npx firebase-tools use --add`.

## Notes

The booking form checks the input and shows a confirmation, but it doesn't store or send the
booking anywhere. It's a front-end demo.
