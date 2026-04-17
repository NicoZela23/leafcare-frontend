# LeafCare

Flutter frontend for plant disease detection and analysis. Captures or uploads leaf images, sends them to a backend via HTTP/WebSocket, and displays diagnosis results.

## Features

- Camera capture and gallery image selection
- Real-time analysis via WebSocket connection
- Plant disease identification from leaf photos
- Cross-platform: Android, iOS, Web, macOS, Linux, Windows

## Requirements

- Flutter SDK `^3.5.3`
- Dart SDK `^3.5.3`
- Backend API running (see backend repo)

## Dependencies

| Package | Purpose |
|---|---|
| `http` | REST API calls |
| `web_socket_channel` | Real-time backend communication |
| `image_picker` | Gallery image selection |
| `camera` | Live camera capture |
| `image` | Image processing before upload |

## Getting Started

```bash
# Install dependencies
flutter pub get

# Run on device/emulator
flutter run

# Build for release
flutter build apk          # Android
flutter build ios          # iOS
flutter build web          # Web
```

## Permissions

- **Android**: `CAMERA` permission declared in `AndroidManifest.xml`
- **iOS**: Camera and photo library usage descriptions required in `Info.plist`

## Project Structure

```
lib/
  main.dart           # App entry point
assets/
  images/
    leaf.png          # Default leaf placeholder
    splash.png        # Splash screen image
  icon/
    icon.png          # App icon source
```

## Platform Support

| Platform | Status |
|---|---|
| Android | Supported |
| iOS | Supported |
| Web | Supported |
| macOS | Supported |
| Linux | Supported |
| Windows | Supported |
