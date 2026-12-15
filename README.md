# Tim's Cosmic Website

This is a static kids' clothing website. The Firebase project is configured for the admin editor.

## Files

- `index.html` - the complete website

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html` and `README.md`.
3. In the repository, open **Settings** > **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Open the GitHub Pages URL.

## Firebase settings

In Firebase Console:

1. Enable **Authentication** > **Sign-in method** > **Email/Password**.
2. Add `villanuevasummerq@gmail.com` as an Authentication user.
3. Create the Firestore database.
4. In **Authentication** > **Settings** > **Authorized domains**, add the GitHub Pages domain.
5. Publish the Firestore rules shown in the site setup instructions.

The admin opens with `Ctrl+Shift+E`. The admin password is the password created for the Firebase Authentication user.

## Firestore rules

Use these rules in Firebase Console > Firestore Database > Rules:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /orders/{orderId} {
      allow create: if true;
      allow read, update, delete: if request.auth != null &&
        request.auth.token.email == "villanuevasummerq@gmail.com";
    }
    match /storefront/{document=**} {
      allow read: if true;
      allow write: if request.auth != null &&
        request.auth.token.email == "villanuevasummerq@gmail.com";
    }
    match /storefront_images/{document=**} {
      allow read: if true;
      allow write: if request.auth != null &&
        request.auth.token.email == "villanuevasummerq@gmail.com";
    }
  }
}
```
