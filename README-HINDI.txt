SHRI LADLI SHRINGAR - UPDATED PACKAGE

Files:
- index.html: complete single-file website with Firebase config.
- firestore.rules: Firestore security rules with the configured admin email.
- firebase.json and .firebaserc: Firebase CLI project/deploy configuration.

Live server / GitHub Pages:
1. Upload/publish index.html as the website entry page.
2. Keep your existing Firebase Firestore rules published in Firebase Console.
3. Add your actual GitHub Pages hostname in Firebase Authentication > Settings > Authorized domains.

Validation updates:
- Mobile number field accepts digits only and limits input to 10 digits; validation requires a valid Indian 10-digit mobile number beginning 6-9.
- PIN code field accepts digits only and limits input to 6 digits; validation requires exactly 6 digits.
- Existing saved values are also checked before saving an account or placing an order.

Admin login:
- Email: sonijikartikdss01@gmail.com
- Password: use the password already created for this email in Firebase Authentication. Do not share the password or OTP.
- Demo Admin login has been removed.

Note: This package was not deployed to your live domain or tested against your production Firebase project. Test account signup and order placement after publishing.
