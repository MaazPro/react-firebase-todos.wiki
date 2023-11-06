```javascript
1 // Import the functions you need from the SDKs you need
2 import { initializeApp } from "firebase/app";
3 import { getFirestore } from "firebase/firestore";
4 // TODO: Add SDKs for Firebase products that you want to use
5 // https://firebase.google.com/docs/web/setup#available-libraries
6
7 // Your web app's Firebase configuration
8 const firebaseConfig = {
9  apiKey: "AIzaSyCL7vicyhetG7L8sIA4e260rW4CRmLAkFk",
10  authDomain: "todo-app-yt-656e6.firebaseapp.com",
11  projectId: "todo-app-yt-656e6",
12  storageBucket: "todo-app-yt-656e6.appspot.com",
13  messagingSenderId: "283737295970",
14  appId: "1:283737295970:web:355fa6a36198935f13153b"
15 };
16
17 // Initialize Firebase
18 const app = initializeApp(firebaseConfig);
19 export const db = getFirestore(app)
```