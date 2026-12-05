# LYPG - Recargas de FF

Tienda web responsiva con catálogo Free Fire, flujo numerado en dos columnas, resumen de pedido en vivo y panel de administración. Los pedidos y las imágenes comprimidas se escriben directamente en Firestore; no hay modo de pedidos local. `localStorage` se usa únicamente para persistir la sesión visual del panel de administrador (`lypg_admin_logged`).

## Conectar Firebase

1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/) y registra una aplicación Web.
2. En `index.html`, reemplaza todos los valores `PEGA_AQUI_*` del objeto `firebaseConfig` por la configuración Web que entrega Firebase.
3. Crea una base de datos Cloud Firestore.
4. Publica el sitio por HTTPS y agrega su dominio a los dominios autorizados del proyecto si corresponde.
5. En la consola del navegador, revisa los mensajes si Firestore rechaza una lectura o escritura. La página muestra el error en vez de quedarse en “Conectando”.

## Importante: control de acceso

El panel conserva el requisito de contraseña `administradorlypgv` en el código de navegador. **No es una autenticación segura**: la contraseña y el flag `localStorage` pueden ser inspeccionados o modificados por cualquier visitante. Firestore no puede confiar en ese flag ni en una contraseña comprobada solo en JavaScript.

Los pedidos contienen IDs de jugador y comprobantes de pago. No configures Firestore con reglas públicas de lectura/escritura para que “funcione”; cualquiera podría descargar comprobantes, cambiar tarifas o marcar pedidos como entregados. Para datos reales, debe añadirse Firebase Authentication con rol administrador y reglas seguras (o un backend/Cloud Functions que valide las acciones). El flujo del código cliente ya está preparado para Firestore, pero sus reglas de seguridad deben configurarse conscientemente antes de operar.

## Flujo implementado

- El cliente selecciona uno de los seis paquetes y crea una consulta de promo.
- Firestore actualiza el cliente en tiempo real cuando el admin elige promo válida o tarifa normal.
- El cliente envía referencia y comprobante convertido a JPEG Base64 en canvas (máximo 700 px, calidad 0.7) y la consulta cambia a verificación de pago.
- El administrador puede confirmar **Compra Hecha** o **Pago no recibido**; el estado aparece en el resumen del cliente y ofrece WhatsApp directo si se rechaza.
- El comprobante se almacena dentro del documento de Firestore, por lo que se comprime y limita para no exceder el límite de tamaño por documento. Para producción es preferible Firebase Storage con acceso privado.

Las decisiones de promo y pago son manuales. La página no comprueba transferencias bancarias ni recarga diamantes automáticamente.
