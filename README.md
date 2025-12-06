POS Demo App (Camera + Voice + Billing)
======================================

This is a ready-to-build Flutter demo app containing:
 - Camera product capture (uploads image to /ai/recognize-image)
 - Voice billing (records audio and uploads to /ai/voice-to-text)
 - Billing screen with local SQLite cart
 - Export bill as PDF
 - Advanced UI (material cards)

HOW TO BUILD APK (locally)
--------------------------
1. Install Flutter SDK: https://flutter.dev/docs/get-started/install
2. From project root run:
   flutter pub get
   flutter build apk --release

3. The APK will be at:
   build/app/outputs/flutter-apk/app-release.apk

Note: Set baseUrl in lib/screens/camera_voice_screen.dart to your backend FastAPI server (or a mock) before building.

Backend endpoints expected (simple mock is fine):
 - POST /ai/recognize-image -> returns JSON { "result": { "product_id":1, "name":"Sugar 1kg", "price":45.0 } }
 - POST /ai/voice-to-text -> returns JSON { "transcript":"add 2 kg sugar", "parsed": { "items":[ {"name":"sugar","qty":2,"price":45} ] } }

If you want, I can:
 - Provide a GitHub Actions workflow to auto-build the APK.
 - Build the APK for you (if you provide a CI or allow me to use a build service).
 - Provide a small FastAPI mock server for local testing.