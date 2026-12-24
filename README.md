# Twogether App

Twogether is an Expo and React Native prototype for shared couple activities, keepsakes, rewards, and a relationship journey.

## Run the app

```sh
npm install
npm start
```

The repository does not include the API server. Signup and login need an API that implements `/auth/signup` and `/auth/login`, and the activity and session screens expect `/activity/today` and `/sessions` endpoints. Set its reachable base URL before starting Expo:

```sh
EXPO_PUBLIC_API_URL=http://YOUR_DEVELOPMENT_HOST:4000 npm start
```

Use a host address reachable from the device or simulator. `localhost` points to the device itself on a physical phone. Do not commit production credentials or tokens.

## Checks

```sh
npm run lint
npm test
```

The Detox scripts in `package.json` require their matching iOS simulator or Android emulator and native build tools.

## Current boundaries

- Couple details, the active session, and local session history are stored on device with AsyncStorage.
- Authentication and server-backed activities depend on the separately hosted API.
- Pictionary, charades, music, notification, and rewards screens are prototype surfaces; the API does not live in this repository.
