# Issues / Tasks (ready to import to GitHub/Trello)

## Epic: MVP - GiguClone
- [ ] Project setup (monorepo structure)
- [ ] CI: GitHub Actions basic pipeline

### Mobile (Android)
- [ ] Create Android Studio project (Kotlin) and add manifest + permissions
- [ ] Implement AccessibilityService to capture app screens
- [ ] Implement OfferExtractor (heuristics to parse value/dist/km/origem/destino)
- [ ] Implement OfferClassifier with configurable rules (prefs screen)
- [ ] Implement overlay/bubble UI + TTS notifications
- [ ] Implement RecordingForegroundService (secure audio recording)
- [ ] Implement CryptoHelper (Android Keystore + AES-GCM file encryption)
- [ ] Implement Retrofit API client to upload encrypted recordings
- [ ] Add onboarding + permissions UX
- [ ] Add unit tests for extractor and classifier (JUnit)

### Backend
- [ ] Implement Express API (auth, offers/detect, recordings upload)
- [ ] Persist metadata to Postgres
- [ ] Store files in S3-compatible storage (MinIO for dev)
- [ ] Implement admin endpoints and authentication
- [ ] Add unit & integration tests (jest)

### Admin Panel (React)
- [ ] Implement login (JWT)
- [ ] List offers, users, recordings metadata
- [ ] Rules editor (change costPerKm, thresholds)
- [ ] Playback/download for recordings (decrypt server-side? or serve encrypted file+key flow)
- [ ] Add basic analytics charts

### Security & Legal
- [ ] Prepare Privacy Policy and Terms (consent for recording)
- [ ] Implement data deletion workflow (LGPD compliance)
- [ ] Review Play Store policies re: Accessibility and background recording

### QA
- [ ] Collect dataset of screenshots from partner apps to validate extractor
- [ ] E2E tests (Espresso) for Android onboarding & permissions
- [ ] Penetration test for upload endpoints
