# LYPG - Recargas de FF

Aplicación estática para GitHub Pages que usa Firebase Web SDK CDN 10.14.1 y Cloud Firestore. Pedidos, consultas, comprobantes Base64 y cambios de estado se guardan en la colección `pedidos`; las vistas de administración y el estado del pedido usan `onSnapshot`.

## Configuración

El objeto `firebaseConfig` en `index.html` ya contiene la configuración proporcionada. Firebase Authentication y Storage no se usan. Sirve la página por HTTPS (GitHub Pages lo hace automáticamente) y crea Cloud Firestore en Firebase Console.

## Aviso de seguridad crítico antes de publicar pedidos reales

El acceso admin solicitado (`administradorlypgv` + `localStorage`) solo oculta/muestra la interfaz en el navegador; no autentica al administrador ante Firestore. La contraseña está en el JavaScript público y cualquiera puede verla, cambiar el flag local o llamar a Firestore desde la consola. Sin autenticación real, las reglas de Firestore no pueden distinguir al admin de un comprador. Por ello, **no publiques reglas abiertas y no uses esta configuración para almacenar IDs o comprobantes reales**. Para una operación real, configura Firebase Authentication con rol administrador y reglas restrictivas, o un backend/Cloud Function que valide las decisiones admin. El API key de configuración Web identifica el proyecto; las reglas son las que protegen la base de datos.

Las imágenes se redimensionan a 700 px de ancho, JPEG calidad 0.7 y Base64. Se limita la longitud antes de guardar para respetar el máximo de tamaño de documento de Firestore. La aplicación no verifica transferencias ni realiza recargas automáticamente.
