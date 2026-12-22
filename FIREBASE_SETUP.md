# Cross-device invitation responses

The invitation uses Firebase Anonymous Authentication and Cloud Firestore for live response sync. The GitHub Pages workflow generates `firebase-config.js` during deployment from repository Actions variables; it does not commit the generated configuration.

Add these repository variables under **Settings → Secrets and variables → Actions → Variables**:

- `FIREBASE_API_KEY`
- `FIREBASE_AUTH_DOMAIN`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_APP_ID`

`.env.example` lists the same values for local setup. A static browser page cannot read `.env`; `file://` also cannot use Firebase Authentication. Test RSVP sync on the HTTPS GitHub Pages URL. Configure **Settings → Pages → Build and deployment → Source** to **GitHub Actions** before deploying.

The Firebase web API key is a public client identifier and will be visible in the deployed browser config; it is not a backend secret. Never commit it or a service-account key. Restrict the API key to the required Firebase APIs and deployed HTTP referrers in Google Cloud Console. Firebase Authentication and Firestore rules—not API-key secrecy—must protect response data.

The Firestore rules should be scoped to this invitation's single response document:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/date-invitation-app/public/data/invitation_responses/current_response {
      allow read: if request.auth != null;
      allow create, update: if request.auth != null;
      allow delete: if false;
    }
  }
}
```

## Before deploying / rotating credentials

1. Confirm the Firebase project has Anonymous Authentication enabled, the Firestore database is active in the intended region, and the rules above are deployed.
2. Add the four Firebase web-app values as repository Actions variables and set the Pages source to GitHub Actions. Confirm the build emits the runtime object without logging its values.
3. In Google Cloud Console, restrict the API key to the Firebase APIs this app uses and to the production website referrer(s). Do not use a service-account key in the browser.
4. The former client key was checked into the project, so treat it as public: review its API/referrer restrictions and usage, create a replacement if needed, update the deployment variable, deploy, verify anonymous sign-in and a test RSVP on the host dashboard, then disable/delete the old key. Review Firebase usage and rules for unexpected access.
5. Verify a guest response updates date type, location/Car Date playlist, date, and time in the host dashboard from a separate browser/device.
