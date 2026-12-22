# wave-updater-test

Throwaway QA channel for the **Wave** in-app updater end-to-end tests.

Releases here are **test-signed** APKs (`com.wave.music`) used only to exercise the update
pipeline on an emulator: version check, HTTPS download, SHA-256 verification, certificate
match and the system installer hand-off. Nothing here is a user-facing release.

Production downloads: https://github.com/felipecastro009/wave/releases
