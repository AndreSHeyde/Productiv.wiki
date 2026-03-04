# Running the Application

This page explains how to run **Productiv** locally during development.

Productiv currently consists of:

* **Mobile App:** React Native + Expo
* **Backend:** *(Not implemented yet — see TODO section)*

Most development is done using **Expo Go on a physical device** and the **LAN URL provided by `npx expo start`**.

---

# 1. Prerequisites

Before running the app, ensure you have completed:

**[[Developer Environment Setup](https://chatgpt.com/wiki/Developer-Environment-Setup)](../../wiki/Developer-Environment-Setup)**

Then install project dependencies:

```bash
npm install
```

---

# 2. Starting the Mobile Application

From the project root:

```bash
npx expo start
```

This will start the **Metro bundler** and open Expo DevTools.

You will see:

* A **QR code**
* A **LAN URL** (example: `exp://192.168.x.x:8081`)
* Options to launch iOS / Android

---

# 3. Running the App on iPhone (Recommended)

### Option A: Expo Go on a Physical iPhone

This is currently the **most common development workflow**.

1. Install **Expo Go** on your iPhone:

[https://apps.apple.com/us/app/expo-go/id982107779](https://apps.apple.com/us/app/expo-go/id982107779)

2. Run:

```bash
npx expo start
```

3. Open **Expo Go** on your phone

4. Tap **Scan QR Code**

5. Scan the QR code displayed in your terminal

The app will load directly on your device.

### Notes

* Your phone and computer must be on the **same WiFi network**
* If connection fails, switch Expo to **Tunnel mode**

---

# 4. Running the App on the iOS Simulator (Mac Only)

If you prefer not to use a physical device.

### Step 1

Install **Xcode** from the Mac App Store.

### Step 2

Install Xcode developer tools:

```bash
xcode-select --install
```

### Step 3

Run the Expo server:

```bash
npx expo start
```

Then press:

```text
i
```

in the terminal to launch the **iOS Simulator**.

---

# 5. Running the App on Android

There are two main ways to test Android during development.

---

# Option A: Expo Go on a Physical Android Device

This is the **simplest Android workflow**.

### Step 1

Install **Expo Go** from Google Play:

[https://play.google.com/store/apps/details?id=host.exp.exponent](https://play.google.com/store/apps/details?id=host.exp.exponent)

### Step 2

Start Expo:

```bash
npx expo start
```

### Step 3

Open Expo Go and scan the QR code.

---

# Option B: Android Emulator

If you want a consistent Android testing environment.

### Step 1

Install **Android Studio**:

[https://developer.android.com/studio](https://developer.android.com/studio)

### Step 2

Open Android Studio and create an **Android Virtual Device (AVD)**.

### Step 3

Start the emulator.

### Step 4

Run:

```bash
npx expo start
```

Then press:

```text
a
```

to open the app in the Android emulator.

---

# 6. Expo Networking Modes

Expo supports different connection modes.

### LAN (Default)

Fastest option when phone and computer are on the same WiFi network.

### Tunnel

Works even if local network discovery fails.

You can switch modes in:

* Expo DevTools
* Terminal options

If connection issues occur, try restarting with cache cleared:

```bash
npx expo start -c
```

---

# 7. Common Development Commands

Start the Expo development server:

```bash
npx expo start
```

Clear the Metro cache:

```bash
npx expo start -c
```

Install dependencies:

```bash
npm install
```

---

# 8. Backend (TODO)

Backend services have **not yet been implemented**.

When backend development begins, this section will include instructions for:

* Running the backend locally
* Connecting the mobile app to the backend
* Managing environment variables
* Running local services with Docker
* Database setup

Expected workflow (future example):

```bash
cd backend
npm install
npm run dev
```

More details will be added once the backend architecture is finalized.

---

# 9. Troubleshooting

### Expo Go Cannot Connect

* Ensure phone and computer are on the **same WiFi network**
* Try switching Expo to **Tunnel mode**
* Restart Expo:

```bash
npx expo start -c
```

### App Loads But Does Not Update

Clear the Metro cache:

```bash
npx expo start -c
```

### Simulator Fails to Launch

Ensure Xcode command line tools are installed:

```bash
xcode-select --install
```

---

# Recommended Development Workflow

Typical development flow:

1. Start Expo

```bash
npx expo start
```

2. Open Expo Go on your phone

3. Scan the QR code

4. Begin development

---

# Related Documentation

* **[[Developer Environment Setup](../Developer-Environment-Setup)]**
* **[[Git Workflow](../Git-Workflow)]**