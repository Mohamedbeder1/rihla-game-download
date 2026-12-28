# Rihla download page

Static HTML page for the Rihla Android preview APK. Deploy this folder (`site/`) as the Vercel project root. The APK is a debug-signed preview build and must not be submitted to Google Play.

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server 8000` from this directory and visit http://localhost:8000.

## Where the pictures come from

`img/mark.svg` is a copy of `docs/icon/rihla-mark.svg` in the app. The screenshots are the app itself, saved by its own test (`flutter test test/look_test.dart --dart-define=SHOTS=folder`). Font: Cairo, under the licence in `fonts/`.
