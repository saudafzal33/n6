NutriWalk AI – Codemagic FIXED BUILD

IMPORTANT:
This repo is **NOT Flutter**.
Codemagic MUST use `codemagic.yaml`.

Root structure (correct):
/codemagic.yaml
/mobile
/backend

If Codemagic says "No Flutter projects found", it means YAML mode is NOT enabled.

---

BUILD STEPS (Codemagic):
1. App → Settings → Configuration
2. Enable **YAML configuration**
3. Path: codemagic.yaml
4. Start new build

---

ANDROID SIGNING:
Add keystore in Codemagic UI:
Name: nutriwalk_keystore

ENV VARS (Codemagic):
EXPO_PUBLIC_API_BASE_URL=https://your-backend-url

---

LOCAL DEV:
cd mobile
npm install
npx expo prebuild --clean
npx expo run:android
