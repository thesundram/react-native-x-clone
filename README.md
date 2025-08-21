<h1 align="center">📱 React Native X Clone APP 🚀</h1>

![Demo App](/mobile/assets/images/screenshot-for-readme.png)

Welcome to the **X Clone** React Native App! I am going to build a fully functional clone of the X (formerly Twitter) app using React Native — and deploy both frontend and backend with full authentication and cloud database integration.

---

## 🎯 What You'll Build

This is more than just a UI tutorial — it's a **full-stack mobile development** guide.

✅ Built with your existing **React knowledge**  
✅ Runs on both **Android & iOS**  
✅ No Swift, Kotlin, or other languages needed  
✅ Build the whole project in **under 7 hours**

---

## 🧑‍🍳 App Features Overview

- 🔐 **Authentication** via Clerk (Google / Apple ID supported)
- 🏠 **Home Screen** to post text & images (from gallery or camera)
- ❤️ **Like & Comment** system with smooth modal interactions
- 🔔 **Notifications Tab** for likes & comments
- 📬 **Messages Tab** with chat history & long-press delete
- 👤 **Profile Tab** with editable profile modal
- 🔎 **Search Tab** for trending content
- 🚪 **Sign Out** that returns to login screen

---

## 🧠 What You’ll Learn

- 🛠️ Build a REST API with Express.js & MongoDB
- 🔐 Implement robust auth with **Clerk**
- ☁️ Upload & serve images via **Cloudinary**
- 🛡️ Add rate-limiting, bot detection & security with **Arcjet**
- 🧪 Use **Git & GitHub** in real-world team workflow (PRs & branches)
- 📦 Connect everything in a real deployment setup

---

## 📁 .env Setup

### ⚙️ Backend (`/backend`)

```bash
PORT=5001
NODE_ENV=development

CLERK_PUBLISHABLE_KEY=<your_clerk_publishable_key>
CLERK_SECRET_KEY=<your_clerk_secret_key>

MONGO_URI=<your_mongodb_connection_uri>

ARCJET_ENV=development
ARCJET_KEY=<your_arcjet_api_key>

CLOUDINARY_CLOUD_NAME=<your_cloudinary_cloud_name>
CLOUDINARY_API_KEY=<your_cloudinary_api_key>
CLOUDINARY_API_SECRET=<your_cloudinary_api_secret>
```

### ⚙️ Mobile (`/mobile`)

```bash
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=<your_clerk_publishable_key>

EXPO_PUBLIC_API_URL=<your_backend_api_url>
```

## ⚙️ Run the backend

```bash
cd backend
npm install
npm run dev

```

## 📱 Run the mobile

```bash
cd mobile
npm install
npx expo start
```

---

## 📚 Resource
- [Clerk](https://clerk.com/)
- [Arcjet](https://arcjet.com/)
- [Cloudinary](https://cloudinary.com/)
- [MongoDB](https://www.mongodb.com/)
- [Express.js](https://expressjs.com/)
- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [Expo Router](https://expo.dev/guides/expo-router)

---

## 🎉 Get Started

1. Clone the repository
2. Run `npm install`
3. Run `npx expo start`
4. Run `npx expo start --android` or `npx expo start --ios`

---

## 📝 License

MIT License

Copyright (c) 2025 [Sundram Pandey](https://github.com/thesundram)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---
