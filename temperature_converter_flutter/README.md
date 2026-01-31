# Temperature Converter - Flutter Web App

A beautiful temperature converter app built with Flutter that converts between Celsius and Fahrenheit.

## Features

- 🎨 Beautiful, modern UI with gradient designs
- 🌓 Dark mode support
- 📱 Responsive design
- ⚡ Fast and efficient
- 🔄 Real-time conversion
- 🎯 Type-safe API calls

## Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK
- Docker (for containerization)

## Local Development

### Install Flutter

If you don't have Flutter installed:

```bash
# macOS
brew install --cask flutter

# Or download from: https://flutter.dev/docs/get-started/install
```

### Run Locally

```bash
# Get dependencies
flutter pub get

# Run in web mode
flutter run -d chrome

# Or build for web
flutter build web
```

## Building for Production

### Using Flutter

```bash
flutter build web --release
```

### Using Docker

```bash
# Build image
docker build --platform linux/amd64 -t temperature-converter-frontend:latest .

# Run locally
docker run -p 8080:80 temperature-converter-frontend:latest
```

## Environment Variables

Set the API URL when building:

```bash
docker build --build-arg API_URL=http://your-backend-url:8080 .
```

Or set it in the Flutter app:

```bash
flutter run -d chrome --dart-define=API_URL=http://localhost:8080
```

## Deployment

The app is configured to deploy to Google Kubernetes Engine (GKE). See the `k8s/` directory for deployment manifests.

### Quick Deploy

```bash
cd k8s
./deploy.sh YOUR_PROJECT_ID us-central1 us-central1-a
```

## Architecture

- **Frontend**: Flutter web app served via Nginx
- **Backend**: gRPC service with REST gateway
- **Communication**: REST API calls to backend

## API Endpoints

- `POST /convert` - Convert Celsius to Fahrenheit
- `POST /convert-fahrenheit` - Convert Fahrenheit to Celsius

## Project Structure

```
temperature_converter_flutter/
├── lib/
│   └── main.dart          # Main app code
├── web/
│   └── index.html         # Web entry point
├── pubspec.yaml           # Dependencies
├── Dockerfile             # Container build
└── README.md             # This file
```

## Dependencies

- `flutter`: SDK
- `http`: ^1.1.0 - For API calls
- `cupertino_icons`: ^1.0.6 - iOS-style icons

## License

Private project

