HELPING HANDS WEBSITE - FIRST VERSION

Files:
- index.html: website page
- style.css: responsive green/white design
- app.js: Firebase login and app features
- firebase-config.js: Firebase Web app settings (needs your Web app appId)

IMPORTANT SETUP BEFORE USE
1. Open Firebase Console for project helping-hands-53678.
2. Project settings > General > Your apps > Add app > Web (</>).
3. Register a Web app name such as Helping Hands Website. Do NOT delete or change the Android app.
4. Copy the Web app configuration values into firebase-config.js. Keep projectId as helping-hands-53678.
5. In Firebase Authentication > Settings > Authorized domains, add your Hosting domain after deployment if it is not already listed.
6. In Authentication > Sign-in method, ensure Email/Password is enabled.
7. Deploy this folder with Firebase Hosting, using website as the public directory.

DATABASE COMPATIBILITY
This website uses the same collections and fields read from the uploaded Android MainActivity.java:
- admins/{uid}
- users/{uid}/blocked/{ownerUid}
- helpers/{uid}
- requests/{autoId}
- reports/{autoId}
Fields: ownerId, name, phone, description, pay, createdAt; requests also use type=maid or any. Reports use reporterId, postPath, ownerId, createdAt.

SECURITY WARNING
The website uses Firebase client SDK. Firestore Security Rules must enforce ownership and admin permissions. Hiding admin controls in JavaScript is NOT security. Do not allow public writes to admins. Review rules before launch. Test with a non-admin account and an admin account.

SCOPE NOTES
This is a separate website interface; it does not automatically copy Android screen/design changes. Both can share Firestore data. A future Android feature that changes the database schema may require a matching website update.
\nUPDATED FEATURES\n- House Maid, Old Age Care and Any Help request options.\n- Any Help pay is per task; House Maid and Old Age Care pay is per hour.\n- Helpers sorted by completed-task count ascending, so newcomers appear first.\n- Optional helper profile photo upload (max 250 KB).\n- Reports collect comments and display them in Admin Reports.\n\nIMPORTANT: completedTasks is preserved from an existing helper document and defaults to 0. This website does not automatically verify or increment completed tasks; add a trusted task-completion workflow before relying on counts.\n