# Firebase Setup Guide

This guide will walk you through setting up Firebase for the Realtime Database Demo website.

## Prerequisites

- A Google account (for Firebase)
- A modern web browser
- The code files from this project

---

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click on **"Add project"** or **"Create a project"**
3. Enter your project name (e.g., `my-realtime-app`)
4. Follow the prompts:
   - Disable Google Analytics (optional, for simpler setup)
   - Accept the terms and conditions
5. Wait for the project to be created
6. Click **"Continue"** when ready

---

## Step 2: Configure Authentication

### Enable Email/Password Authentication

1. In the Firebase Console, click on **"Authentication"** (under Build section)
2. Click on **"Get Started"**
3. Go to the **"Sign-in method"** tab
4. Click on **"Email/Password"**
5. Toggle **"Enable"** to ON
6. Check both "Email/password" options (Email link (passwordless sign-in) is optional)
7. Click **"Save"**

### Enable Google Authentication

1. In the Authentication page, click on **"Sign-in method"**
2. Click on **"Google"**
3. Toggle **"Enable"** to ON
4. Select your **Support email** from the dropdown
5. Click **"Save"**

---

## Step 3: Set Up Realtime Database

1. In the Firebase Console, click on **"Realtime Database"** (under Build section)
2. Click on **"Create Database"**
3. Select a location near you (or use the default)
4. Choose **"Start in test mode"** for development
   - ⚠️ **Note**: Test mode allows read/write access for 30 days. For production, you'll need to set proper security rules.
5. Click **"Enable"**

---

## Step 4: Get Your Firebase Configuration

1. In the Firebase Console, click on the **gear icon** (⚙️) next to "Project Overview"
2. Select **"Project settings"**
3. Scroll down to **"Your apps"** section
4. Click on the **web icon** (`</>`) to add a web app
5. Register your app:
   - App nickname: `My Firebase App` (or any name)
   - Optional: Set up Firebase Hosting
6. Click **"Register app"**
7. **Copy the `firebaseConfig` object** - you'll need this for your code

The configuration will look like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...................",
  authDomain: "your-project-id.firebaseapp.com",
  databaseURL: "https://your-project-id-default-rtdb.firebaseio.com",
  projectId: "your-project-id",
  storageBucket: "your-project-id.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef123456"
};
```

---

## Step 5: Update Your Code

Open `index.html` in your project and replace the placeholder configuration:

```javascript
// FIND THIS SECTION IN index.html (around line 190)
const firebaseConfig = {
    apiKey: "YOUR_API_KEY_HERE",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

Replace each field with your actual Firebase configuration values from Step 4:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSy...................",
    authDomain: "my-realtime-app.firebaseapp.com",
    databaseURL: "https://my-realtime-app-default-rtdb.firebaseio.com",
    projectId: "my-realtime-app",
    storageBucket: "my-realtime-app.appspot.com",
    messagingSenderId: "123456789012",
    appId: "1:123456789012:web:abcdef123456"
};
```

---

## Step 6: Configure Security Rules (Important!)

### For Development (Test Mode)
The database is already in test mode, which allows full read/write access.

### For Production Security
When you're ready to deploy, update your Realtime Database rules:

1. Go to **Realtime Database** in Firebase Console
2. Click on **"Rules"** tab
3. Replace the content with:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

This ensures only logged-in users can read/write data.

---

## Step 7: Enable Google OAuth Consent Screen

For Google Sign-In to work, you need to configure the OAuth consent screen:

1. Go to **Authentication** in Firebase Console
2. Click on the **"OAuth consent screen"** tab (in a separate browser tab, navigate to https://console.cloud.google.com/apis/credentials)
3. Or go to: **Firebase Console → Authentication → Sign-in method → Google → Configure your OAuth consent screen**
4. Select **External** as user type
5. Fill in:
   - App name
   - User support email
   - Email addresses (your own email)
6. Click **Save and continue**
7. Skip the scopes section (or add basic info)
8. Click **Save and continue**
9. Under Test users, add your email address (this allows you to test Google sign-in)
10. Click **Save and continue**
11. Click **Back to dashboard**
12. Click **Publish App** (when ready for production)

---

## Step 8: Test Your Application

1. Open `index.html` in a web browser
2. Try registering a new account with email/password
3. Or sign in with Google
4. Submit some data through the form
5. Verify the data appears in real-time
6. Test real-time sync by:
   - Opening the app in two different browsers
   - Submitting data in one browser
   - Watching it appear instantly in the other!

---

## Troubleshooting

### "Firebase App not initialized"
- Make sure you replaced the placeholder configuration with your actual Firebase config

### "Permission denied" errors
- Check that Authentication is enabled
- Verify your database rules allow access

### "Sign-in failed" with Google
- Make sure Google Auth is enabled
- Verify OAuth consent screen is configured
- Add your email as a test user

### Database not working
- Make sure Realtime Database is enabled (not Cloud Firestore)
- Check that databaseURL is correct in your config

---

## Next Steps

- Explore Firebase Documentation: https://firebase.google.com/docs
- Learn about Security Rules: https://firebase.google.com/docs/database/security
- Add more features like:
  - User profiles
  - Data validation
  - Offline support
  - Cloud Functions

---

## Support

If you encounter issues:
1. Check browser console for error messages
2. Verify Firebase configuration is correct
3. Ensure all services are enabled in Firebase Console

