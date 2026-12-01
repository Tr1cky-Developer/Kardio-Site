# Cardio Workout Tracker

A browser-based workout tracker that places running and cycling sessions on an interactive map.

## Features

- Use the browser's location permission to center the map.
- Add running workouts with distance, duration, and cadence.
- Add cycling workouts with distance, duration, and elevation gain.
- View saved workouts on the map and return to them from the list.
- Keep workout records in the browser's local storage.

## Built with

- HTML, CSS, and vanilla JavaScript
- Leaflet for the interactive map
- OpenStreetMap tiles

## Run locally

Open `index.html` through a local development server (for example, VS Code Live Server). The browser will ask for location permission before the map can use your current position.

## Privacy

Workout details and coordinates are saved in this browser's local storage. The app has no application backend, but the map provider receives tile requests for the map area being displayed. Avoid adding workouts on a device you do not control, and clear the browser's site data to remove locally saved workouts.

## Notes

This is a learning project. It is not a medical or fitness measurement service.
