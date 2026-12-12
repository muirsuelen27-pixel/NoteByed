# Food MAP — Tu destino tiene sabor

Demostración independiente de una experiencia gastronómica para Food MAP, San Rafael de Oreamuno, Cartago, Costa Rica. **No es un sitio oficial ni recibe pedidos reales.** Incluye inicio, menú, concepto y contacto, con fotografías ilustrativas descargadas y optimizadas localmente.

## Ejecutar localmente

Requisito: Node.js 22 o posterior. Desde esta carpeta:

```powershell
npm start
```

Abrir **http://127.0.0.1:4173**. El servidor de desarrollo usa únicamente módulos estándar de Node; no necesita instalar paquetes para mostrar el sitio ya generado. Alternativamente, `python -m http.server 4173 --bind 127.0.0.1` sirve los archivos, pero no aplica los encabezados de seguridad del servidor incluido.

No abrir `index.html` por `file://`: los módulos JavaScript y la lectura de `products.json` requieren HTTP. La implementación principal está en la raíz del proyecto.

## Funcionalidades

- Menú de nueve productos desde JSON, seis filtros, búsqueda sin distinción de mayúsculas o acentos, orden por precio, cantidades y detalle en modal.
- Disponibilidad y etiquetas por producto. Los ejemplos adicionales están identificados.
- Carrito con cantidades de 1 a 99, subtotales, eliminación, confirmación de vaciado, observaciones y opciones de entrega ilustrativas.
- Persistencia local, recuperación ante datos corruptos, funcionamiento en memoria si se bloquea LocalStorage y sincronización entre pestañas.
- Confirmación del resumen, mensaje estructurado y copia al portapapeles con alternativa manual si el navegador la bloquea.
- Panel lateral en escritorio y panel inferior en móvil; navegación móvil y barra de pedido con safe-area.
- Revelados por Intersection Observer, animación de filtros mediante Web Animations, parallax ligero, indicador de lectura y microinteracciones. Sin desplazamiento secuestrado ni animaciones infinitas.
- Movimiento reducido respetado desde el inicio y al cambiar la preferencia. Parallax y revelados desactivados con ahorro de datos o recursos limitados.
- Diálogos nativos con foco contenido, Escape y restauración del foco. HTML semántico, enlace de salto y anuncios de estado.

## Configuración y edición

| Archivo | Responsabilidad |
|---|---|
| `js/config.js` | Modo demo, permisos de activación, teléfono, zona, horario, redes, límites y claves de almacenamiento |
| `data/products.json` | Nombres, descripciones, precio entero CRC, categoría, disponibilidad, etiqueta y recurso de imagen |
| `css/variables.css` | Colores, tipografías, espacios y radios |
| `css/base.css`, `components.css`, `animations.css`, `responsive.css` | Diseño modular |
| `css/main.css` | CSS combinado generado; evita la cascada de solicitudes de `@import` |
| `scripts/build-pages.mjs` | Plantillas compartidas y contenido de las cuatro páginas; genera HTML estático y combina CSS |
| `js/menu.js`, `cart.js`, `cart-state.js`, `whatsapp.js` | Interfaz de catálogo, carrito, validación y mensaje |
| `js/navigation.js`, `animations.js`, `ui.js`, `app.js` | Navegación, movimiento, modales y arranque |

Para cambiar contenido estructural, editar las plantillas y ejecutar `node scripts/build-pages.mjs`. Para cambios CSS, editar los módulos y regenerar. Los HTML finales se pueden editar directamente, pero una regeneración sobrescribe esos cambios. El menú y la configuración se leen directamente, sin compilación.

Categorías de datos: `hamburguesas`, `mexicana`, `antojitos`, `combos`, `bebidas`. `todos` es solo un filtro. `available: false` bloquea compras y descarta ese producto de carritos antiguos. Los ID deben ser únicos, en minúsculas, números o guiones. La propiedad `image` indica el prefijo local de las variantes WebP; crear variantes de 480 y 900 px (640 y 1200 para `burger`). El catálogo valida las rutas y rechaza esquemas externos o rutas arbitrarias.

Para reutilizar con otro restaurante: ajustar configuración, catálogo, variables de diseño, marca SVG, textos y metadatos en la plantilla. No reutilizar el nombre Food MAP como identidad de otro negocio.

## WhatsApp: bloqueo deliberado

La entrega tiene `DEMO_MODE: true` y los tres permisos en `false`. No hay un enlace `wa.me` utilizable en modo demo; ningún botón inicia conversaciones, envía mensajes ni realiza cobros.

`getWhatsAppURL()` solo devuelve un enlace cuando se cumplen simultáneamente:

1. `DEMO_MODE === false`.
2. `numberConfirmed === true`.
3. `pricesConfirmed === true`.
4. `ownerAuthorized === true` y teléfono válido.

El enlace usa `encodeURIComponent`. Incluso activado, solo se abriría por un clic explícito y WhatsApp requeriría que la persona enviara el mensaje. No hay envío automático.

**La activación comercial requiere una adaptación editorial adicional:** confirmar catálogo, condiciones, alérgenos y entregas; actualizar los avisos y etiquetas de simulación de las plantillas, las opciones de ejemplo y los textos de confirmación. Las banderas técnicas no convierten esta demo en un sitio oficial autorizado. No se incluye pago, verificación de inventario, recepción ni seguimiento de pedidos.

## Despliegue estático

```powershell
npm ci
npm run build
```

Publicar únicamente **`dist/`** en Cloudflare Pages, Netlify u otro hosting estático. Para Cloudflare Pages: comando de construcción `npm run build`, directorio de salida `dist`. También puede subirse ese directorio manualmente. No se requieren funciones, base de datos, API keys ni servicios de pago. **No se ha publicado este proyecto.**

`_headers` aplica CSP, noindex, protección de marcos, restricción de permisos, política de referente, HSTS y caché de imágenes en hosts compatibles. En otros hosts hay que traducirlo a su configuración. Usar HTTPS; HSTS debe activarse solo en un dominio con HTTPS correctamente configurado. El sitio no registra service workers. Al reemplazar imágenes bajo el mismo nombre, purgar caché o cambiar nombres de archivo.

El servidor incluido se vincula a `127.0.0.1`: es de desarrollo, no de producción. No expone dependencias, scripts de prueba ni archivos arbitrarios fuera de las rutas públicas permitidas.

## SEO de la demostración

Las cuatro páginas incluyen `noindex,nofollow`, y el hosting recibe `X-Robots-Tag`; `robots.txt` bloquea el rastreo. Se prioriza no confundir este concepto con el negocio oficial. **Por eso Lighthouse penaliza SEO; no se eliminó la protección para mejorar una puntuación.** `noindex` no es una barrera de acceso ni privacidad: si hace falta acceso privado, configurar autenticación en el hosting.

Solo tras autorización y confirmación: retirar los tres bloqueos, añadir URL canónica y Open Graph absoluto del dominio real, generar sitemap y datos JSON-LD `Restaurant` con nombre, dirección exacta, teléfono, horario, URL y menú verificados. No añadir valoraciones, coordenadas, precios o redes sin confirmar. La imagen OG es local y relativa en esta demo; convertirla en absoluta para las plataformas sociales de producción.

## Privacidad y seguridad

Sin rastreadores, cookies publicitarias, fuentes remotas ni recursos externos en la navegación normal. Maps se abre únicamente al pulsar su enlace; transmite a Google una búsqueda de la zona de referencia, no coordenadas inventadas.

El carrito y las preferencias se guardan en el navegador. No se solicitan nombres, direcciones ni datos de pago. Se pide evitar datos personales en observaciones. “Vaciar pedido” borra productos, observaciones y modalidad guardados. El portapapeles recibe texto únicamente por acción explícita. Puede borrarse todo el almacenamiento de este origen desde el navegador.

Los datos variables se insertan mediante `textContent` o `value`. `innerHTML` se limita a estructuras constantes de confianza, sin interpolar catálogo u observaciones. Cantidades, ID, categorías, precios y rutas se validan. CSP no permite scripts de terceros, objetos ni formularios; `frame-ancestors` se sirve como encabezado. Estas medidas no equivalen a seguridad absoluta: un frontend no puede autenticar precios ni inventario. Cualquier sistema de pedidos reales necesitaría validación adicional del lado receptor.

## Pruebas y evidencia

```powershell
npm ci
npm test
npm run audit
```

Las pruebas E2E usan Google Chrome instalado y Playwright. Si Chrome no está instalado: `npx playwright install chromium` y quitar `channel: 'chrome'` de `playwright.config.mjs`. `npm test` arranca un servidor temporal si es necesario. `npm run audit` requiere el sitio en ejecución (`npm start` en otra terminal); `CHROME_PATH` permite indicar el ejecutable y `AUDIT_URL` otro servidor local.

- `tests/unit.test.mjs`: validación de catálogo/estado, cantidades, total de ₡13.500, mensaje y bloqueos de WhatsApp.
- `tests/site.spec.mjs`: recorridos reales, teclado, todas las categorías, persistencia, portapapeles, errores, inyección DOM, disponibilidad, vínculos, imágenes, responsive y axe.
- `tests/screenshots/`: capturas completas de inicio y menú y vistas del carrito en escritorio/móvil.
- `tests/lighthouse/`: informes HTML/JSON y resumen de las auditorías de inicio y menú.
- `tests/RESULTS.md`: resultados y límites de las verificaciones de esta entrega.

Lighthouse es una medición de laboratorio local, no una garantía para toda red o dispositivo. No se afirma INP de campo ni 60 FPS constantes. Las pruebas automatizadas no reemplazan una revisión con personas usuarias, lectores de pantalla reales o dispositivos físicos.

## Información pendiente de confirmar

- Autorización del titular para marca, recursos y publicación oficial.
- Capturas originales del catálogo y logotipo definitivo (no estaban adjuntos ni presentes en el proyecto).
- Teléfono `+506 8503-7412`, horario de referencia y dirección exacta.
- Productos y disponibilidad, precios, impuestos, tamaños, recetas y alérgenos.
- Papas especiales, Combo Food MAP y Bebida: ejemplos adicionales, no productos confirmados.
- Entrega, cobertura, costos, métodos de pago y condiciones comerciales.
- Fotografías reales autorizadas, dominio y cuentas oficiales de redes sociales.

Fuentes, autores y condiciones de recursos visuales: **[LICENSES.md](LICENSES.md)**.
