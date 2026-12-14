# E-Noun Loan — Deploy

## រៀបចំក្នុង Firebase Console (ម្ដងគត់)
1. Authentication → Sign-in method → បើក Email/Password
2. Authentication → Users → Add user → kkon00644@gmail.com + ពាក្យសម្ងាត់ថ្មី
3. Authentication → Settings → User actions → ដកធីក "Enable create (sign-up)"
4. Firestore Database → Rules → ចម្លងខ្លឹមសារ firestore.rules ទៅដាក់ → Publish

## Deploy (ត្រូវការ Node.js)
បើក Terminal ក្នុង folder e-noun-loan នេះ៖
    npm install -g firebase-tools
    firebase login
    firebase deploy

បន្ទាប់មកបើក https://e-noun-loan.web.app

## បន្ថែម Staff
Console → Authentication → Add user → ចម្លង User UID → ក្នុង Website ចូលទំព័រ "អ្នកប្រើប្រាស់" បញ្ចូល UID។
