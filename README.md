# Spothole

Spothole is a Flutter-based mobile application that helps users identify and avoid road hazards by displaying nearby potholes on an interactive map. The app combines real-time GPS tracking with crowd-sourced pothole data stored in Firebase to provide users with a visual representation of potential road dangers.

## Features

- 📍 Retrieves the user's live GPS location using the Geolocator package.
- 🗺️ Displays an interactive OpenStreetMap interface.
- ☁️ Fetches pothole locations from Firebase Realtime Database.
- 🚧 Visualizes verified potholes as translucent red danger zones.
- 🔵 Highlights the user's current location with a marker and accuracy radius.
- 🔄 Refresh and recenter the map using a floating action button.

## Tech Stack

- **Framework:** Flutter
- **Language:** Dart
- **Maps:** OpenStreetMap (`flutter_map`)
- **Location Services:** Geolocator
- **Backend:** Firebase Realtime Database

## How It Works

1. The application requests location permission from the user.
2. The user's current GPS coordinates are obtained using the Geolocator package.
3. The app connects to Firebase Realtime Database and downloads all verified pothole coordinates.
4. An OpenStreetMap view is rendered displaying:
   - The user's live location.
   - A blue accuracy radius around the user.
   - Red translucent circles representing nearby potholes.
5. Users can press the floating action button to refresh their location and recenter the map.

## Project Structure

```
lib/
├── main.dart          # Application entry point
├── home_page.dart     # Main map interface
├── services/          # Firebase and location services
├── models/            # Data models
└── widgets/           # Custom UI components
```

## Installation

1. Clone the repository.

```bash
git clone https://github.com/<your-username>/Spothole.git
```

2. Navigate to the project directory.

```bash
cd Spothole
```

3. Install dependencies.

```bash
flutter pub get
```

4. Run the application.

```bash
flutter run
```

## Dependencies

- flutter_map
- geolocator
- firebase_core
- firebase_database
- latlong2

Install all required packages using:

```bash
flutter pub get
```

## Demo

> **Note:** The pothole danger radius is currently set to **1,000 km** for demonstration purposes. In a production environment, this value should be reduced to a realistic distance.

## Future Improvements

- User authentication
- Add/report potholes from the app
- Image verification for reported potholes
- Severity-based hazard visualization
- Route planning that avoids hazardous roads
- Push notifications for nearby hazards
- Offline map support

## License

This project is intended for educational and demonstration purposes.
