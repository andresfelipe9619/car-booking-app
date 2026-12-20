# Car Booking App

The start of a ride-hailing app for iOS and Android, built with React Native in 2018: a map centred on where you are, and the Redux logic for the rest of a booking (address search, distance and time, fare estimate, nearby drivers, sending the booking).

It is an unfinished prototype from my early mobile work, kept public as a reference for how a booking flow's state can be laid out. It is not maintained and runs on an old React Native (0.57).

## Where it stands

On screen today:

- **Your location:** the app asks for the phone's location and shows a map centred on it, with a marker.
- **Search box:** the pick-up and drop-off fields sit over the map.

Written in `src/routes/Home/modules/home.js` but not yet connected to the screen:

- **Address search:** Google Places autocomplete for pick-up and drop-off.
- **Distance and time:** the Google Distance Matrix API, once both points are set.
- **Fare estimate:** `src/util/fareCalculator.js` adds a base fare, a rate per minute and a rate per kilometre, then applies a surge factor.
- **Nearby drivers:** driver positions fetched from the backend.
- **Booking:** pick-up, drop-off, fare and a nearby driver sent to the backend as a pending booking.

## How it is built

| Part | Choice |
| --- | --- |
| App | React Native 0.57, NativeBase for the UI |
| Maps and places | `react-native-maps`, `react-native-google-places`, Google Distance Matrix API |
| State | Redux with `redux-thunk`, one module per route (`src/routes/Home/modules/home.js`) |
| Navigation | `react-native-router-flux` |
| HTTP | `superagent`, wrapped with a default timeout in `src/util/request.js` |

```
src/
  main.js                 store + router
  routes/Home/
    components/           Home screen, map, search box
    containers/           connects Home to the store
    modules/home.js       actions and reducer: location, search, fare, booking
  util/
    fareCalculator.js     the fare formula
    request.js            HTTP helper
```

The booking backend (`/api/bookings`, `/api/driverLocation`) is not in this repository; the app expects it at `http://localhost:3000`.

## Running it

You need a React Native 0.57 setup (Node, the Android SDK or Xcode) and your own Google Maps API key with the Maps SDK, Places and Distance Matrix APIs enabled.

1. Put your key in `android/app/src/main/AndroidManifest.xml` and in `src/routes/Home/modules/home.js`.
2. Install and start: `npm install`, then `npm start`.
3. In another terminal: `npx react-native run-android` (or `run-ios`).

Address search is limited to one country in `getAddressPredictions` (`country: "MY"`); change it to yours.

## License

Free for non-commercial use under [LICENSE.md](LICENSE.md). For commercial use, see [LICENSE_COMERCIAL.md](LICENSE_COMERCIAL.md).

## Author

Andrés Suárez, independent consultant and Forward Deployed Engineer in Cali, Colombia: [andressuarez.dev](https://www.andressuarez.dev)
