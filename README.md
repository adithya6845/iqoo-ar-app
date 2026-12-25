# MedTwin AR

MedTwin AR is a React Native Web/Vite prototype for first-aid learning and health-data visualization. It combines guided CPR and bleeding-control walkthroughs with interactive Three.js scenes, a simulated digital-twin dashboard, and an AI health-assistant screen.

This is an educational prototype, not a medical device or a substitute for emergency services or professional medical advice. Do not use its simulated vitals, scores, or AI-generated text to make clinical decisions.

## Features in the current code

- **CPR walkthrough:** seven guided steps, spoken instructions, a compression counter, and a completion summary.
- **Bleeding-control walkthrough:** eight guided steps with on-screen interactions and a completion summary.
- **3D scenes:** Three.js scenes load the bundled CPR and bleeding GLB models from `public/`, with procedural scene fallbacks and mouse/touch controls.
- **Camera preview:** the training scenes can request the device camera and layer the scene over its video preview where browser camera access is available. This is not world-tracked AR; camera access requires permission and a secure context (localhost or HTTPS).
- **Health assistant:** chat, optional speech input/output, a symptom checklist, and consultation/prescription summary screens. It can call NVIDIA NIM when configured; otherwise it uses the local symptom-response fallback in `src/services/nvidiaAi.ts`.
- **Digital-twin simulator:** a Three.js body visualization and editable demo health/lifestyle values. App state is held in React context and is not persisted across reloads.

## Requirements

- Node.js **20.19+** or **22.12+** (required by the Vite version in this project).
- npm (the repository includes `package-lock.json`).
- A modern browser with WebGL for the 3D scenes. Camera and speech features depend on browser/device support and permissions.

## Run the web app

```bash
git clone https://github.com/adithya6845/iqoo-ar-app.git
cd iqoo-ar-app
npm ci
npm run dev
```

Open the local URL printed by Vite (the configured development port is `8081`). Allow camera and microphone permissions if you want to try those browser features.

To create and locally preview a production build:

```bash
npx vite build
npx vite preview
```

## Optional NVIDIA NIM configuration

The AI assistant can send requests to NVIDIA's OpenAI-compatible endpoint when `EXPO_PUBLIC_NVIDIA_API_KEY` is set. For local development, create an untracked `.env.local` file in the project root containing:

```dotenv
EXPO_PUBLIC_NVIDIA_API_KEY=your_key_here
```

The `EXPO_PUBLIC_` prefix means the value is embedded in the client bundle. This is **not a secure way to store a key**: use only for private local testing, never commit the key, and do not configure it in a public client-side deployment. A public deployment needs a server-side proxy that keeps provider credentials off the client; this repository does not include one. Any provider key that has previously been committed should be treated as exposed and rotated with its provider.

Without a key, the assistant skips the remote request and returns the local fallback response. The fallback is not a clinical diagnostic system.

## Tests and project scripts

There is no automated test suite or `test` script in the repository. `npx vite build` checks that the Vite web bundle can be produced. `npx tsc --noEmit` is available, but currently reports existing issues with React DOM/Vite type resolution and browser-only style properties typed as React Native styles; this check does not currently pass.

`package.json` also declares Expo scripts (`npm run start`, `npm run web`, `npm run android`, and `npm run ios`). The documented primary workflow is Vite/web: the 3D scenes and camera preview use browser DOM and media APIs, and native iOS/Android execution has not been validated as part of this project review.

## Code map

- `index.html`, `src/main.tsx`, `App.tsx` — Vite browser entry and screen shell.
- `src/screens/` — home, training, assistant, summary, prescription, digital-twin, and profile screens.
- `src/components/` — navigation, 3D scenes, and the digital-twin simulator.
- `src/context/AppContext.tsx` — in-memory app state and screen navigation.
- `src/services/nvidiaAi.ts` — optional NVIDIA NIM request and local fallback responses.
- `public/*.glb` — bundled 3D model assets.
