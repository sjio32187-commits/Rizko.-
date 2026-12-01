RIKZO Android starter project (demo wrapper)

This is an Android WebView wrapper around the RIKZO front-end demo.
It is NOT a production ride-hailing service.

Current demo features:
- E-rickshaw booking form (local demo only)
- Pickup and destination fields
- Cash / UPI choice selector (does not process payments)
- Punjabi / English toggle

Not connected yet:
- Driver/customer accounts
- Real booking dispatch or driver acceptance
- Live GPS tracking
- Fare calculation
- UPI payment processing
- Admin backend, database, privacy/security controls

BUILD FROM A PHONE (GitHub website):
1. Sign in to GitHub and create a new repository named RIKZO.
2. Upload the contents of this ZIP into the repository (keep the folder structure).
3. Open the repository's Actions tab.
4. Select "Build RIKZO APK" and press "Run workflow".
5. When it finishes, open the workflow run, scroll to Artifacts, and download
   RIKZO-debug-apk. Extract it to get app-debug.apk.
6. Android may warn that this APK is from outside Play Store. Only install APKs
   you built and trust. This debug APK is for testing, not Play Store release.

If GitHub upload or Actions is unavailable on your phone, use the included
rikzo_muktsar_demo.html for the current browser demo instead.

A production launch requires a secure backend, real driver onboarding and
verification, tested booking dispatch, payment-provider setup, privacy policy,
and safety testing. Do not take real customer bookings or payments with this demo.
