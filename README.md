# PET-ID LIVE · KUNDEV — Demo v9

Prototipo estático de identificación animal con QR, control de salud, alertas de extravío, comunidad, membresías, pedidos de collares y finanzas operacionales.

**SOLO DEMOSTRACIÓN.** Este repositorio es público por decisión del propietario. No contiene datos reales, ni credenciales productivas, tokens, integraciones de cobro o base de datos. La autenticación, roles, registros, pagos, adopciones y envíos se simulan localmente en el navegador. No usar con datos reales.

## Ejecutar
Con Python 3, desde la raíz:
```bash
python -m http.server 8000
```
Abrir http://localhost:8000/ en el navegador. Para probar la entrada única:
- Usuario: 99.999.991-3 | PetUser26!
- Usuarios cercanos/lejanos: 99.999.992-1 y 99.999.993-K | PetUser26!
- Administración 1: 99.999.994-8 | PetAdmin26!
- Administración 2: 99.999.995-6 | PetAdmin02!
- Administración 3: 99.999.996-4 | PetAdmin03!
- Administración 4: 99.999.997-2 | PetAdmin04!

Los cuatro RUT son ficticios y cuentan con acceso administrativo completo a la simulación local. La identidad de cada cuenta se muestra en el panel. La sesión antigua de administrador debe volver a iniciar sesión.

## Estructura
- index.html: entrada única.
- app.js: lógica y vistas.
- catalogs.js: regiones, comunas y razas.
- styles.css: estilos responsivos y de impresión.
- assets.js: QR SVG de demostración y fotografías ilustrativas empaquetados sin dependencias de red.
- admin.html: redirección de compatibilidad hacia acceso único.

Los QR de este repositorio se prepararon para la URL prevista https://matiascaceresgutierrez.github.io/pet-id-live/; activar GitHub Pages es una operación independiente de publicar el código. Si se aloja en otro dominio, regenerar las imágenes QR para la URL definitiva. Los perfiles creados en un navegador no son accesibles desde otro dispositivo; el servicio real requiere API, base de datos y autorización de servidor. No publicar claves reales ni información de clientes.

## Evolución del prototipo
## v2 — Registro y pedidos
Los perfiles nuevos requieren tres fotos JPG/PNG/WebP distintas, al menos 300 × 300, comprimidas localmente. Dos fotos adicionales son opcionales. La claridad se confirma por el usuario; no se valida automáticamente. Los pedidos de collar y medalla QR son ficticios: administración fija precio de ejemplo, el dueño puede simular el pago y administración simular entrega.

Las alertas de proximidad calculan la distancia Haversine entre coordenadas de sectores ficticios, no la ubicación real de quien utiliza la demo. Excluyen al dueño, usuarios suspendidos, quienes deshabilitaron el aviso y usuarios fuera de 2 km. Se guardan en el buzón local del destinatario; no hay envío push, correo ni SMS. Cuentas usuario2 y usuario3 tienen la misma contraseña demo que usuario. Para producción: base de datos compartida, consentimiento, ubicación voluntaria, permisos de push y servidor con envío seguro e idempotente. App futura.

## v3 — Acceso y alta de usuario
El acceso de dueños está en la raíz; la administración de demostración tiene entrada separada en /admin.html (no tiene enlace público en el login de usuarios). Las credenciales son simuladas; separar rutas NO reemplaza autenticación y autorización reales.

La inscripción pide nombre completo, RUT de prueba, nacimiento, región y comuna con selección dependiente (16 regiones y 346 comunas), y alias. Se valida matemáticamente el dígito verificador del RUT, duplicados por hash, mayoría de edad con fecha y alias reservado; no se autentica la identidad contra organismo alguno. Se guarda el resultado de edad y huella del RUT en lugar de la fecha o RUT completo. No ingresar datos reales. Se simula pago obligatorio del kit inicial a $6.990 CLP exclusivamente como valor de ejemplo (no precio definitivo). Se crea la cuenta y una orden inicial en el mismo paso; se vincula al primer perfil sin cobrar de nuevo.

Catálogo de razas de ejemplo con búsqueda por especie y selección cerrada, opciones de mestizo y raza no determinada. No se pretende catálogo exhaustivo. Referencias de nomenclatura: https://fci.be/es/Nomenclature/Default.aspx y https://fifeweb.org/cats/breeds/. Referencia territorial: https://www.subdere.gov.cl/documentacion/c%C3%B3digos-%C3%BAnicos-territoriales-actualizados-al-06-de-septiembre-2018 (CUT), DIPRES Configuración Global 2026.

## v4 — Acceso único y membresías
El mismo acceso reconoce RUT y clave de cada cuenta. No se muestra opción administrativa ni un alias de acceso. Pruebas: 99.999.991-3, 99.999.992-1 y 99.999.993-K / PetUser26!; administración: 99.999.994-8 / PetAdmin26!. Los números son identificadores inventados para probar el dígito verificador. La inscripción pide una clave de prueba y confirmación; las cuentas antiguas creadas en v3 mantienen su clave demo. No ingresar identidad ni claves reales: el hashing local es solo demostrativo, no autenticación segura. La antigua ruta administrativa redirige a la entrada única.

Tarifas editables desde administración > Membresías y tarifas: collar CLP 6.990 y mensualidad CLP 2.990, ambos referenciales. El kit inicial y primer mes se pagan juntos de manera simulada; pedidos adicionales tienen precio visible y se pueden pagar en la demo inmediatamente. Renovaciones y vigencia mensual con historial y tarifas futuras; importes históricos no cambian. No se procesan pagos ni se activa cobro automático. La demo informa morosidad sin bloquear alertas ni perfiles QR; las reglas de suspensión deberán definirse antes de producción.

## v5 — Operación interna y caja
Administración permite eliminar cuentas ficticias previa confirmación. Retira los perfiles, fotos, salud, publicaciones, alertas y otros datos relacionados; retira sus identificadores de mascota para evitar reutilización de QR. Mantiene ingresos ya pagados y mensualidades anonimizados, y descarta pedidos sin pago. No sustituye una política legal de conservación de datos.
Los collares se personalizan automáticamente con el QR de la mascota: el kit inicial espera el primer registro, y después pasa a preparación. Administración descarga el QR, confirma que está listo, registra despacho ficticio y entrega; el dueño no vincula ningún código. No hay fabricación ni envío real.
Finanzas muestra caja por mes, ingresos automáticos de pedidos pagados y mensualidades (fecha de cobro), otros ingresos y egresos manuales, comparación, saldo neto, categorías y detalle descargable en CSV. Las tarifas anteriores se mantienen en los pagos históricos. Los pedidos v4 pagados sin fecha de cobro usan la fecha de solicitud como referencia. Los datos son de demostración local; no es contabilidad formal ni flujo bancario real.

## v6 — Finanzas gerenciales
Tres vistas: resumen mensual, movimientos y cobros/suscripciones. Resumen muestra ingresos, egresos, flujo neto y saldo acumulado desde el primer registro (no saldo bancario), comparación con el mes anterior, 6 meses de tendencia, acumulado anual al corte, origen de ingresos y categoría de gasto, y presupuesto editable por mes. Aportes de capital se distinguen de ingresos operativos. La proyección recurrente es la base vigente actual por la tarifa mensual vigente, no ingresos confirmados; las renovaciones pendientes son estimaciones de una mensualidad y los pedidos pendientes no entran a caja. Seguimiento del estado actual y vencimientos próximos a siete días. Los registros manuales se filtran y buscan; se añadieron categorías operacionales. CSV incluye resumen y detalle del mes; Informe PDF abre impresión del informe mensual para guardar como PDF. Solo simulación local, no conciliación, facturación ni contabilidad formal.

## v8 — Cuatro administradores ficticios
Cuatro cuentas administrativas independientes, con permisos iguales y acceso desde el mismo formulario de RUT y clave. La versión publicada no incluye ningún identificador personal ni clave privada.

## v9 — Formato automático del RUT
El inicio de sesión y el registro formatean el RUT automáticamente al escribir o pegar, incluso con dígito verificador K. Basta escribir los números y el dígito verificador; el sistema agrega los puntos y el guion. Se valida el dígito verificador como antes.
