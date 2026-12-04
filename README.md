# LYPG - Recargas de FF: instalación Firebase

La página incluye catálogo, solicitudes de promo, pago móvil, subida privada de comprobantes a Storage y panel de administración en tiempo real. Antes de usarla hay que conectar un proyecto Firebase; `index.html` contiene configuración de ejemplo, no credenciales funcionales.

## 1. Crear y configurar Firebase

1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/) y registra una aplicación Web.
2. Copia la configuración Web y reemplaza en `index.html` los valores `REEMPLAZA_*` del objeto `firebaseConfig`. La clave web de Firebase no es una contraseña; la seguridad depende de Authentication y las reglas.
3. En **Authentication → Sign-in method**, activa **Anonymous** y **Email/Password**.
4. Crea **Cloud Firestore** y **Storage** en la misma región. Publica `firestore.rules` y `storage.rules` en sus respectivas secciones Rules.
5. En Firebase Authentication crea la cuenta del administrador. Usa una contraseña fuerte y única; no pongas una contraseña compartida ni un secreto en el HTML.
6. Asigna el custom claim `admin: true` a la cuenta. Desde un entorno privado con Firebase Admin SDK (nunca en el navegador), ejecuta un script como:

```js
const { initializeApp, applicationDefault } = require('firebase-admin/app');
const { getAuth } = require('firebase-admin/auth');
initializeApp({ credential: applicationDefault() });
getAuth().getUserByEmail('ADMIN_EMAIL').then(async user => {
  await getAuth().setCustomUserClaims(user.uid, { admin: true });
  console.log('Claim admin configurado; cierra y vuelve a iniciar sesión.');
});
```

Configura credenciales del Admin SDK solo en un entorno privado que controles. Nunca publiques claves de service account en este repositorio.

## 2. Publicar

Sube los archivos a la raíz del repositorio y publica con GitHub Pages. En Firebase Console, agrega el dominio de GitHub Pages en **Authentication → Settings → Authorized domains**. Recarga la página después de sustituir la configuración.

## 3. Flujo que implementa

- El cliente crea una consulta de promo vinculada a su Firebase Anonymous Auth UID.
- El administrador decide promo o tarifa normal; esa decisión fija el monto en Firestore.
- El cliente carga referencia y una imagen; la imagen se sube a Storage y el pedido cambia a revisión de pago.
- El panel escucha consultas y pagos en tiempo real. El botón **Compra hecha** marca el pedido completado.
- La sesión de Firebase usa persistencia local del navegador. Los pedidos se asocian al usuario anónimo y al dispositivo/sesión donde se inició la compra.

## Límites / seguridad

- Se reemplazó el inicio por contraseña fija en HTML por Firebase Authentication y el claim de administrador. Un secreto cliente no puede proteger un panel público.
- Los comprobantes se guardan en Storage, no en `localStorage`; las reglas limitan la lectura al propietario del pedido y al administrador.
- El plazo de 2 horas se informa al usuario y se comprueba en reglas al enviar el comprobante. Aun así, para expiración automática y manejo operativo robusto conviene añadir Cloud Functions programadas.
- Los datos de Pago Móvil publicados son visibles para cualquiera que visite el sitio; confirma que tienes autorización para publicarlos.
- No se puede verificar automáticamente una transferencia real ni realizar la recarga de Garena; el administrador revisa manualmente el comprobante y entrega los diamantes.
