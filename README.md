# Compugames

Este es un proyecto de React + Vite con integración de Firebase (Autenticación y Firestore). 

## Requisitos Previos

- Node.js (versión 18 o superior recomendada)
- Una cuenta de Firebase

## Instalación

1. Clona el repositorio en tu máquina local:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <NOMBRE_DEL_DIRECTORIO>
   ```

2. Instala las dependencias del proyecto:
   ```bash
   npm install
   ```

## Configuración de Firebase

Este proyecto utiliza Firebase para la autenticación y la base de datos. Para que funcione localmente o en tu propio entorno, necesitas configurar tus credenciales de Firebase.

1. Ve a la [Consola de Firebase](https://console.firebase.google.com/) y crea un nuevo proyecto (o usa uno existente).
2. Habilita **Authentication** (con el proveedor de Correo/Contraseña y Google) y **Firestore Database**.
3. Copia el archivo de ejemplo de configuración:
   ```bash
   cp firebase-applet-config.example.json firebase-applet-config.json
   ```
4. Abre `firebase-applet-config.json` y reemplaza los valores de marcador de posición (`TU_PROJECT_ID`, `TU_API_KEY`, etc.) con la configuración real de tu proyecto de Firebase (puedes encontrar esto en la configuración de tu proyecto en la consola de Firebase).

*Nota: El archivo `firebase-applet-config.json` está ignorado en `.gitignore` para evitar subir tus credenciales a repositorios públicos.*

## Scripts Disponibles

En el directorio del proyecto, puedes ejecutar:

### `npm run dev`

Ejecuta la aplicación en modo de desarrollo.
Abre [http://localhost:3000](http://localhost:3000) para verla en el navegador.

La página se recargará si haces ediciones.
También verás cualquier error de linting en la consola.

### `npm run build`

Construye la aplicación para producción en la carpeta `dist`.
Empaqueta correctamente React en modo de producción y optimiza la compilación para obtener el mejor rendimiento.

### `npm run lint`

Ejecuta ESLint para buscar problemas en el código.

## Tecnologías Utilizadas

- **React** (UI Library)
- **Vite** (Build Tool)
- **Tailwind CSS** (Styling)
- **Firebase** (Auth & Firestore)
- **React Router** (Navegación)
- **TypeScript** (Tipado estático)
