# YG FLASH ANIME 2.0

Anime streaming web application and Android Capacitor wrapper built with React 19, Vite 6, Tailwind CSS v4, Express, Firebase (Authentication, Firestore, Realtime Database, Storage), HLS.js, and Capacitor 7.

---

## Project Structure

- `src/` — React + TypeScript frontend (`views/`, `components/`, `context/`, `lib/`, `utils/`, `assets/`)
- `server.ts` — Express API server (catalog endpoints, Firebase Admin token verification, chunked video upload & FFmpeg faststart remuxing, AniList proxy, HLS inspection, user profile/history sync, and Vite/static serving)
- `android/` — Capacitor Android project (Android Gradle Plugin `8.13.0`, Gradle `8.14.3`, Java 21)
- `.github/workflows/android-build.yml` — Automated GitHub Actions workflow to build debug and optional signed release APKs
- `firebase-applet-config.json` — Public Firebase Web SDK configuration
- `firestore.rules`, `database.rules.json`, `storage.rules` — Firebase security rules
- `firebase-blueprint.json` — Firestore data schema blueprint
- `public/` — PWA manifest and static icons/assets
- `data/uploads/` — Runtime local upload directory (ignored from git except `.gitkeep`)

---

## Prerequisites

- **Node.js 22+** (matches `.github/workflows/android-build.yml`) and **npm**
- **Java 21 (Temurin)** and **Android SDK (`platform-tools`)** for local Android APK builds
- Optional **FFmpeg / FFprobe** on the backend host for automatic `.mp4` `+faststart` remuxing of uploaded videos

---

## Environment Variables

Copy `.env.example` to `.env` for local configuration (do **not** commit `.env`):

```bash
cp .env.example .env
```

Variables in `.env.example`:
- `APP_URL` — Hosted origin for the Express server
- `VITE_API_BASE_URL` — Public HTTPS backend URL baked into mobile APK builds (for example, your deployed Cloud Run / VPS HTTPS origin; leave empty for same-origin web hosting)
- `GEMINI_API_KEY` — Optional server-side key placeholder

> **Security note:** Never commit `.env`, `google-services.json`, Android `.keystore` / `.jks` files, or Firebase service account JSON keys. Admin authentication verifies Firebase ID tokens against the authorized owner email (`xyronbhaiii@gmail.com`).

---

## Web Development & Checks

1. Install dependencies:

```bash
npm install --legacy-peer-deps
```

2. Start the full-stack development server (Express + Vite middleware on port `3000`):

```bash
npm run dev
```

3. Run TypeScript type checking and Firebase rules validation:

```bash
npm run lint
npx eslint firestore.rules
```

4. Build the production frontend bundle (`dist/`):

```bash
npm run build
```

5. Run the production server (requires `dist/` built first):

```bash
NODE_ENV=production node --import tsx server.ts
```

---

## Android Capacitor APK Build

### Local Debug APK Build

1. Build the web bundle pointing to your live HTTPS backend origin:

```bash
VITE_API_BASE_URL="https://your-backend-origin.example.com" npm run build
```

2. Sync web assets into the Capacitor Android project:

```bash
npx cap sync android
```

3. Build the installable debug APK (keeps AGP `8.13.0` and Gradle `8.14.3` intact):

```bash
cd android
chmod +x gradlew
./gradlew assembleDebug --no-daemon
```

Output path: `android/app/build/outputs/apk/debug/app-debug.apk`

### GitHub Actions Automated APK Build

Push to `main` or `master` (or trigger manually via **Actions -> YG Flash Anime — Android APK Build**):
- Runs `npm ci --legacy-peer-deps`, `npm run lint`, `npm run build`, `npx cap sync android`, and `./gradlew assembleDebug`
- Uploads `YG-FLASH-ANIME-debug-apk` as a workflow artifact
- Optional repository secrets for native Firebase / signed release APKs:
  - `GOOGLE_SERVICES_JSON_BASE64`
  - `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`
- Optional repository variable `VITE_API_BASE_URL` to override the backend API origin baked into the APK

---

## Firebase Rules Deployment

Deploy Firestore, Realtime Database, and Storage rules via Firebase CLI after selecting your project:

```bash
firebase deploy --only firestore:rules,database,storage
```
