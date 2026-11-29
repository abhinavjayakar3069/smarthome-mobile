# SmartHome Mobile v4.0 — two-server integration

Flutter source derived from the existing Studio v3.2 app. The premium Bento layout, artwork, animation, BLE setup and demo are retained; the voice strip has a new text-assistant button. Source only: Flutter/Dart and Android SDK are not installed in this review environment, so the APK, Flutter analyzer and Flutter unit tests have not been run. Do not use for live appliance control until home-side issues in HOME_SERVER_REVIEW.md are fixed and hardware tests are supervised.

## Windows build

Install Flutter stable (workflow pins 3.32.8), Android SDK and JDK 17. Extract this ZIP, open PowerShell at its root and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_android.ps1
```

The script creates the native platform scaffolding, installs dependencies, analyzes, tests and builds a debug APK at `dist/SmartHome-test.apk` only if the preceding steps succeed. For a new private mobile GitHub repository, upload the entire package root; `.github/workflows/android-apk.yml` builds the same app on `main` and provides a downloadable artifact if successful. This package is not yet uploaded to GitHub. iOS scaffolding can be generated on a suitable macOS system with `python mobile/bootstrap.py`; iOS signing/build requires Xcode.

## First setup

- Home server owner configures the real private Render HUB_TOKEN and APP_TOKEN in `.env`, sets separate MCU and balcony tokens and verifies safe hardware communication. Start `python server.py` in the home server folder. Do not share credentials in chat or GitHub.
- App Settings > Advanced Device Setup > Connection configuration. Cloud URL defaults to `https://smarthome-relay.onrender.com`. Enter the existing Render APP_TOKEN. Leave the LAN URL empty until trusted HTTPS is available on the home network. Save & connect.
- The home server must be online and publishing a valid snapshot before the app enables commands. Null hardware state means unavailable. The app never retries an uncertain command automatically. All Off sends explicit OFF to the five targets that have no outstanding command; inspect each final state.
- Optional LAN URL must have a trusted certificate and include `/smarthome` e.g. `https://home.example.com/smarthome`. The friend's current server is plain HTTP on 8000; the included Caddyfile.example is an optional starting point for private TLS termination and is not a deployed service. Do not disable TLS verification or expose the home server publicly. The mobile app prefers LAN when it is configured and reachable, then cloud. Without LAN HTTPS, offline local control from the phone is not enabled.
- The cloud service may sleep after inactivity. The app allows a longer connection timeout for Render and retries with backoff. Free hosting is not high availability.

## Protocol changes

Raw `{command_id,target_device,action}` on `/ws/app`; `type:result` acknowledgement; authenticated `/state` polling replaces unsupported application-level ping. HTTP telemetry refreshes the actual state, revision and epoch. Connection loss clears live state and never invents success. Mobile voice: mono PCM16 WAV 16 kHz 1–30s. Text assistant: `POST /assistant`. Both accept the existing three-field reply and play WAV if available. No Groq or hub secrets in mobile source. State and text transport are TLS-only.

## Verification boundary

Home integration suite: original upload 5 passed, 1 failed due to an outdated missing relay import. In a temporary copy, fixing the import and testing against our current v4 relay gives 6/6 passed. An additional integration test exercised ten ON/OFF commands across all five mock devices and the voice/text API round trips, using the actual connector and relay locally. Combined result: 7 passed. These are Python integration tests, not Flutter, live cloud authentication, AI inference, firmware compilation, sensor calibration, or physical device tests. Background alerts and persistent history remain pending. No fake hub was connected to the real Render service.
