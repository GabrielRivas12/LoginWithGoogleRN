# Login con Google + Firebase (React Native + Expo)

---

#  Tecnologías usadas

- React Native
- Expo
- Firebase Authentication
- Google Sign-In

---

#  Instalación de dependencias

```bash
npm install firebase
npm install @react-native-google-signin/google-signin
npm install @react-native-async-storage/async-storage
```


# Configuración Firebase

## Crear Proyecto

1. Crear proyecto en Firebase.
2. Ir a **Authentication**.
3. Activar proveedor **Google**.
4. Ir a **Configuración del Proyecto**.
5. Agregar aplicación **Android**.
6. Agregar el package name de la aplicación
7. Agregar SHA-1 y SHA-2 de la aplicación
6. Descargar `google-services.json`.

---

##  Configuración base en `firebase.js`

```js
import { initializeApp } from "firebase/app";
import { initializeAuth, getReactNativePersistence } from "firebase/auth";
import AsyncStorage from "@react-native-async-storage/async-storage";

const firebaseConfig = {
  apiKey: "TU_API_KEY",
  authDomain: "TU_AUTH_DOMAIN",
  projectId: "TU_PROJECT_ID",
  storageBucket: "TU_STORAGE_BUCKET",
  messagingSenderId: "TU_MESSAGING_SENDER_ID",
  appId: "TU_APP_ID",
};

const app = initializeApp(firebaseConfig);

export const auth = initializeAuth(app, {
  persistence: getReactNativePersistence(AsyncStorage),
});
```
---

# Generar carpeta de android prebuild
```bash
expo prebuild
```
---

#  Ubicación de google-services.json

android>app>google-services.json

---

# Limpiar y compilar el proyecto

```bash
cd android
.\gradlew clean
cd ..
```

# Ejecutar la aplicación

```bash
npx expo run:android
```

