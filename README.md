# LYPG - Recargas de FF

Tienda web responsiva para Free Fire. El catálogo está renderizado directamente en HTML para que los seis paquetes aparezcan incluso sin Firebase. El flujo permite seleccionar paquete, consultar promo, aprobar tarifa, subir comprobante redimensionado y confirmar la entrega.

## Modo de prueba local (predeterminado)

Sin credenciales Firebase en `index.html`, la aplicación usa `localStorage` y funciona en el mismo navegador y dispositivo. El cliente puede crear la solicitud y el panel local puede aprobarla, recibir la captura y marcar la compra hecha. No hay sincronización entre dispositivos ni una bandeja compartida con otros clientes.

Contraseña solicitada del panel: `administradorlypgv`. El flag de sesión se guarda como `lypg_admin_logged=true` hasta pulsar Cerrar sesión. **Esta contraseña está en el JavaScript público y solo sirve para demostración: no protege realmente el panel ni los pedidos.** No uses esta modalidad para capturas o datos financieros reales en una web pública.

## Activar sincronización Firestore

1. Crea un proyecto Firebase y una app Web; copia la configuración en el objeto `firebaseConfig` de `index.html`.
2. Crea Firestore y configura reglas que limiten creación, lectura y actualización a clientes/administradores autorizados.
3. La versión actual solo integra Firebase Web SDK de Firestore y no incluye Firebase Authentication, a petición del flujo de demo. Para usarlo con pedidos reales hace falta una capa de servidor/Cloud Functions que autentique al cliente y autorice acciones de administrador. **No publiques reglas Firestore abiertas** (`allow read, write: if true`): cualquier persona podría leer IDs y comprobantes, cambiar tarifas o marcar pedidos como entregados.
4. La foto se reduce a un máximo de 700 px de ancho, JPEG calidad 0.7 y se guarda como Base64 dentro del documento. Firestore limita los documentos a 1 MiB; verifica que la captura resultante quepa. Para producción, usa Firebase Storage con reglas privadas y autenticación.
5. Asegúrate de servir el sitio por HTTPS y agregar el dominio a Firebase.

Los datos de pago móvil y los enlaces sociales son los indicados por el dueño. Las decisiones de promo, pago y entrega son manuales; el sitio no valida transferencias ni realiza recargas automáticamente.
