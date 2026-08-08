# Dayflow

Dayflow is a responsive daily planner that combines tasks and shopping lists in one calm, mobile-first experience.

## Run locally

```bash
npm install
npm run build
```

Open `dist/index.html` with any static server. For a native device build, install Android Studio or Xcode, then run:

```bash
npm run android:sync
npm run ios:sync
```

## Automated builds

The GitHub Actions workflow creates an Android debug APK and an iOS unsigned `.xcarchive` on every push to `main` and on manual runs. Download both from the workflow run's **Artifacts** section.

An iOS archive is unsigned by design; it must be signed with an Apple Developer certificate before it can be installed on a physical device or submitted to the App Store.

## Website deployment

The **Deploy web app** workflow publishes the built website to GitHub Pages for free on every push to `main`. Enable GitHub Pages once in the repository: **Settings → Pages → Build and deployment → Source → GitHub Actions**. The site will then be available at `https://prasanth595.github.io/dayflow/`.
