# Melo

Melo is a cross-platform meal-tracking app for keeping a simple record of what you eat and building consistent habits. Log meals, revisit your history, and use reminders and streaks to stay on track.

## What you can do

- **Log meals** with a meal type, date, calories, and photo.
- **Review your timeline** to revisit past meals and their details.
- **Build a routine** with daily streaks and meal reminders.
- **See your day at a glance** from the home dashboard.
- **Manage your account and preferences** from your profile and settings.
- **Keep working offline** with queued meal changes that can sync when connectivity returns.

## Built with

- [React Native](https://reactnative.dev/) and [Expo](https://expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/) for navigation
- [NativeWind](https://www.nativewind.dev/) for styling
- AsyncStorage for local storage
- Expo Notifications for reminders
- A Node.js and Express API, with MongoDB and Cloudinary (see [`server/README.md`](./server/README.md))

## Getting started

### Requirements

- Node.js 18 or later and npm
- iOS Simulator, Android Emulator, or a device with Expo Go
- The Melo API running locally or a deployed API endpoint

### Install and start the app

```bash
git clone <repository-url>
cd Melo
npm install
npm start
```

Use the Expo terminal menu to open the app on a simulator or scan the QR code with Expo Go.

You can also start a specific target:

```bash
npm run ios
npm run android
npm run web
```

### Connect to the API

The app uses the API at port `4000` by default. Start the backend by following [`server/README.md`](./server/README.md).

For local development, the API host is selected for the platform: web and iOS use `localhost`, and Android emulators use `10.0.2.2`. A physical device must use your development computer's LAN IP address. Create a `.env` file in the project root and set:

```env
EXPO_PUBLIC_LAN_IP=192.168.1.100
```

Replace the example address with your computer's LAN IP, ensure both devices are on the same network, then restart Expo.

To use a different API host or port, set:

```env
EXPO_PUBLIC_API_BASE_URL=https://your-api.example.com
EXPO_PUBLIC_API_PORT=4000
```

`EXPO_PUBLIC_API_BASE_URL` takes precedence when set. Do not put private credentials in `EXPO_PUBLIC_` variables; Expo exposes them to the client app.

## Project layout

```text
app/           App screens and reusable UI components
contexts/      Authentication and theme state
services/      API access and offline queue/storage
utils/         API configuration, networking, and notifications
assets/        App images and fonts
server/        Backend API
website/       Melo website
__tests__/     App service tests
```

## Useful commands

```bash
npm start       # Start the Expo development server
npm run ios     # Run on iOS
npm run android # Run on Android
npm run web     # Run in a browser
npm run lint    # Check the app with ESLint
```

## Troubleshooting

- **The app cannot reach the API:** Confirm the backend is running and the configured API host is reachable from the device. Physical devices need the computer's LAN IP, not `localhost`.
- **Android emulator connection fails:** Check that the backend is listening on port `4000` and that no firewall is blocking it.
- **Reminders do not appear:** Grant notification permissions and check that the reminder is enabled. Notification support depends on the platform.
- **Meal photos fail to upload:** Check the network connection and the backend's Cloudinary configuration.

For backend setup and API details, see [`server/README.md`](./server/README.md). For app issues, open a GitHub issue.
