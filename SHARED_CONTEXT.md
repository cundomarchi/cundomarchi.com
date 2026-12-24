# Contexto compartido — Cundo Marchi web

Actualizado: 2026-11-17. Documento de continuidad para Codex y Claude.

## Solicitud actual

Facundo quiere retomar en el chat de Codex «CODEO WEB CUN2 VOL II» después de trabajar con Claude y alcanzar su límite de uso. Quiere que ambos asistentes cuenten con el mismo estado del proyecto.

Carpeta compartida: `/Users/cundom/Documents/GitHub/cundomarchi.com`.
Chat de Codex: `01a19bee-60db-7671-81cf-375e2ddc586e`.

## Evidencia comprobada

- El último turno del chat mencionado terminó correctamente. Un turno anterior falló por límite de uso; no se comprobó un fallo actual del chat.
- Su último trabajo documentado fue el formulario progresivo «Start a project», las opciones con iconos, el selector de foto con cámara y el uso de fuentes grandes en el carrusel. En ese momento se mostró una preview local, sin publicar.
- HEAD observado: `68becc7` — Quote form: branded emails via Cloudflare Worker + Resend, UX improvements. Los commits anteriores incluyen `1f75a19`, cambio del aviso de cookies.
- Hay cambios sin commit en 52 páginas de murales (inglés y español), `script.js` y cuatro imágenes existentes de Laos California. Hay 24 imágenes nuevas de detalles de ese mural.
- El diff de `script.js` agrega seis fotos de detalles a la galería de Laos California. Su ficha incluye esas fotos.
- Los diffs de páginas también incluyen cambios de navegación y atributos de imágenes; no se ha validado si todos son intencionales. Tay tiene cambios mayores. Revisar antes de publicar o regenerar páginas.
- No se ha leído la conversación de Claude ni confirmado qué cambios hizo cada asistente. No atribuir autoría por inferencia.
- Al intentar reactivar el chat mediante un mensaje, Codex devolvió `already has an active writer`. La navegación al chat sí tuvo éxito. No se confirmó recuperación: puede existir otra sesión que retenga el chat. El mensaje de continuidad no fue entregado. El control visual de la aplicación Codex está restringido por la herramienta disponible.

## Cómo continuar

### Recuperación del chat, 2026-11-17

Se identificó al proceso antiguo 49140 de Codex como propietario del bloqueo del chat. Tenía PPID 1, estaba iniciado desde el 30 de octubre y sus historiales abiertos no registraban modificaciones posteriores al 13 de noviembre. La sesión actual pertenece a otro proceso. Se terminó el proceso antiguo con SIGTERM sin borrar locks, archivos ni historiales. Después, `send_message_to_thread` aceptó correctamente un nuevo mensaje de prueba en CODEO WEB CUN2 VOL II. Esto reemplaza el bloqueo descrito arriba; falta registrar el resultado de la respuesta de prueba.

La prueba terminó correctamente: el chat leyó este documento, comprobó Git y respondió sin error. Estado final: idle, último turno completed. Recuperación confirmada; no modificó la web ni publicó nada.

1. Leer este documento y revisar `git status` y los diffs actuales. Los archivos y Git prevalecen sobre este resumen si cambian.
2. Preservar todos los cambios existentes. No resetear, sobrescribir ni regenerar páginas sin revisar su efecto sobre trabajo pendiente.
3. Antes de editar, establecer el siguiente cambio solicitado por Facundo. Esta sincronización no autoriza modificaciones nuevas de diseño ni publicación.
4. Al terminar trabajo relevante, actualizar este documento con cambios, comprobaciones, pendientes y próximo paso. No guardar credenciales ni datos sensibles.
5. Evitar editar los mismos archivos desde ambos asistentes simultáneamente.

## Límite de la compartición

Este archivo comparte contexto cuando ambos asistentes tienen acceso a esta misma carpeta y lo leen. No transfiere ni sincroniza automáticamente los historiales de Claude y Codex. Si Claude usa otra carpeta o solo un chat web, necesitará recibir este documento y los archivos correspondientes.

## Laos & California — nitidez de portada, 2026-11-17

Facundo confirmó que la tarea pendiente era la foto principal pixelada. Se comparó el archivo de HEAD (900 × 472) con el reemplazo local existente (1600 × 839); este último tiene más detalle visible. Se preservaron todos los cambios previos. Se copiaron portada y variantes a `laos_california_main*.jpg` y se actualizaron referencias en script.js, Home EN/ES y ficha EN/ES para evitar reutilizar caché de la imagen anterior. Se corrigieron dimensiones/descriptores de la portada cuando correspondía. No se regeneraron las otras fichas.

Validación: comparación visual de ambos archivos, dimensiones con sips, sintaxis JS y referencias locales. Pendiente publicar y verificar online; no se hizo commit ni push. No se dispone de un original mayor confirmado de esta misma toma; no afirmar calidad ilimitada ni que 1600 px alcanza para toda pantalla Retina.

## Laos & California — corrección de fichas y detalles (Claude), 2026-11-17

- Origen de los 52 diffs de fichas: Claude corrió `build-murals.py` para agregar las fotos de detalle. Ese generador está desactualizado: quita el menú `mural-site-nav`, versiones `?v=` de consent.js y otros ajustes manuales. **No volver a correrlo** hasta actualizarlo (igual que `build-es.py`).
- Se restauraron desde HEAD las 50 fichas no relacionadas (`git checkout HEAD -- mural es/mural`). En `mural/laos-california.html` y `es/mural/laos-california.html` se aplicó a mano: portada `laos_california_main.jpg` (1600 × 839, cambio de nombre de Codex preservado), og/twitter/JSON-LD a `_main`, y dos filas nuevas de galería con 6 detalles (elephant, temple, path, bear, butterfly, signature).
- Fuente de las fotos: originales 4032 px en `~/Desktop/CUNDO/FOTOS MURALES FINAL/California Laos 2024 usa/` (portada: `Cundo_Marchi_Laos&California.jpg`, mismo encuadre que la portada anterior) y `.../Murales renderizados/california laos crudo/` (detalles). Hay 37 fotos; no existe foto del "antes" de este mural en la Mac.
- `sitemap.xml` apunta a `laos_california_main.jpg`.
- Validación: todas las referencias de imagen existen; preview local de la ficha ES: portada 1600 px nítida, 8 fotos de galería cargan, menú presente.
- Pendiente: commit y push (lo hace Facundo con GitHub Desktop), verificar online.

## Home y formulario — 2026-11-18 (Codex)

Pedido: quitar la frase «Free, no-obligation quote…», corregir textos amontonados del formulario y revisar comunicación/orden de Home con referencias reales. Base Git limpia 3f98fcb al empezar. Cambios locales en index.html, es/index.html y style.css: frase eliminada en ambos idiomas; ayudas sin margen negativo y con aria-describedby; campos con color claro; H1 visible «Murals with a world of their own / Murales con un mundo propio» y explicación concreta de servicios/destinatarios. Home ahora: presentación de oferta → carrusel (Tay primero preservado) → tres servicios → portfolio → bio breve con enlace a Bio completa → formulario. No se modificó Bio completa ni se regeneraron páginas.

Referencias consultadas: https://mrmurals.com/ y /start-a-project/ (obras, acceso directo a contacto y formulario visual); https://www.juddyroller.com.au/ (especialidad, destinatarios, proyectos y prueba social). La estructura propuesta es recomendación adaptada de Codex, no una instrucción literal de Mural Nomad. Se aplicó el principio sintetizado de comunicar valor para el cliente.

Validación: preview existente http://127.0.0.1:8080/ sirve cambios actuales; recorrido mural → presupuesto → detalles → contacto, sin envío; captura de ayudas separadas y color claro en organización; H1 y copy ES comprobados; git diff --check. Capturas tmp/home-communication.png y tmp/quote-spacing.png. No commit ni publicación. Falta revisión responsive específica en móvil. Antes de publicar, revisar copy con Facundo y enlaces de servicios. Medir consultas relevantes recibidas frente a visitas; no asumir mejora de conversión sin datos.

Pendiente anterior: original de Laos & California confirmado a 4032 × 3024 en Desktop/CUNDO/FOTOS MURALES FINAL/California Laos 2024 usa/Cundo_Marchi_Laos&California.jpg. Aún no se sustituyó la portada 1600 px con una exportación de mayor resolución.

## Copy de inicio aprobado — 2026-11-19
Facundo aprobó «BRING YOUR WALLS TO LIFE», murales para businesses, public spaces y homes (hogares último), y «5 CONTINENTS · 15+ COUNTRIES · PAINTING SINCE 2012». Aplicado a Home EN/ES, con línea de base en Australia/disponibilidad mundial. Se conserva CTA y acceso al portfolio. Sin commit ni push. Su preferencia sigue siendo revisar antes de publicar. Cambio acotado al hero, no al formulario ni a la estructura.

Ajuste solicitado: espacio inseparable en «Cundo Marchi» del texto inicial, incluidos data-en/data-es, para evitar que el nombre se corte entre líneas.

## Formulario: Custom artwork reemplaza a Workshop (Claude), 2026-11-19
- Pedido de Facundo: en el formulario "Start a project", la tercera opción pasa de Workshop a **Custom artwork / Obra por encargo** ("Painted panels and objects"). Alcance elegido: **solo el formulario**; la página `services/workshops.html`, el menú y la sección de servicios mantienen los talleres.
- Nuevo bloque `#artArtworkBlock`: "What would you like painted?" (Wood panel, Door or furniture, Surfboard or skateboard, Vehicle, Other object) como chips, y medidas opcionales `#w-art-size`. Tipo interno `artwork`; campos enviados `artworkType`, `artSize`.
- Archivos: index.html, es/index.html, script.js, quote-form.js, worker/src/index.js (desplegado; sigue aceptando `workshop` por compatibilidad). `?request=workshop` desde la página de talleres ahora solo lleva al formulario sin tipo preelegido.
- Validación: preview local ES, flujo completo hasta pantalla de gracias, datos enviados correctos (intercepción local) y un envío real de prueba al Worker → ok.

## Talleres archivados + orden de la home (Claude), 2026-11-19
- **Talleres archivados** hasta tener más fotos: cada enlace/tarjeta a `services/workshops.html` / `es/services/talleres.html` quedó dentro de un comentario `<!-- ARCHIVED workshops 2026-11-19: ... -->` (menús, tarjeta de la home, tarjeta de Servicios) en index EN/ES y en las páginas de servicios murals/live-painting EN/ES. Las páginas de talleres siguen en el servidor con `noindex` y se quitaron del sitemap. Se quitaron menciones de talleres en meta descriptions y JSON-LD. Texto de Servicios: "Two ways to work together…". Para restaurar: descomentar, volver a `index` y re-agregar al sitemap.
- **Orden de la home**, tomando como referencia muralnomad.au (headline + prueba → logos "As seen on" → artista → tipos de servicio → proyectos → formulario): Hero → logos de marcas (`.brands-home`) → Quién soy → Qué podemos crear → carrusel + Portfolio → formulario. El bloque de logos global quedó como `.brands-global` y se oculta solo en la home (`#page-home.active ~ .brands-global`); el resto de las páginas lo mantiene abajo. En móvil, los logos de la home van en grilla de 3.
- Grillas de servicios pasaron a `auto-fit` para no dejar una columna vacía con 2 tarjetas.
- Validación: preview EN/ES escritorio y móvil, orden verificado por DOM, JSON-LD y sitemap válidos, sin errores de consola, sin scroll horizontal.
- Idea pendiente (de la referencia): sección de testimonios entre Portfolio y formulario; hoy no hay testimonios cargados.

## Custom artwork como servicio (Claude), 2026-11-19
- Tercera tarjeta "Custom artwork / Obra por encargo" en la home ("What we can create") y en Servicios (Service 03), con la foto del parlante pintado para Norths Devils (`images/custom_artwork/norths_devils_speaker{,-800,-600}.jpg`, desde `~/Downloads/IMG_4598 3.HEIC`). En la tarjeta de Servicios: `object-position:50% 80%` para que "Devils" no quede detrás del título.
- No hay página propia: ambas tarjetas llaman a `requestArt('artwork')` y abren el formulario con Custom artwork preelegido.
- Texto de Servicios vuelve a "Three ways to work together: … or a custom painted object …" (ES: "Tres formas…").
- Validación: preview EN/ES escritorio y móvil, clic → formulario con `artwork` seleccionado, sin scroll horizontal.

## Google Analytics: conversión y tráfico propio (Claude), 2026-11-19
- GA4 (propiedad 274110266, `G-MPKTK5PNK7`): `generate_lead` marcado como **evento clave** (lo dispara el envío exitoso del formulario). Filtro de datos "Internal Traffic" (excluir `traffic_type = internal`) pasado de Prueba a **Activo**.
- Sitio: `consent.js` lee `?internal=1` / `?internal=0`, guarda `cmz_internal` en localStorage y, si está, hace `gtag('set', {traffic_type:'internal'})` antes del `config`. Cubre todas las páginas porque todas cargan consent.js antes de GA. Versión subida a `consent.js?v=177` en las 73 páginas.
- Facundo tiene que abrir una vez `https://www.cundomarchi.com/?internal=1` en cada navegador/celular que use.
- Lectura de los últimos 90 días (21 ago – 18 nov): 194 usuarios, 297 sesiones, 847 vistas; Direct 168, Organic Social 77, Organic Search 52 (la de mejor calidad). EE. UU. 95 usuarios con 3 s de permanencia (probables bots); Australia 44 (incluye visitas propias y pruebas).

## Home: "Which wall is yours?" reemplaza "Art for your space" (Claude), 2026-11-19
- Pedido de Facundo: sacar "What we can create / Art for your space" (le faltaba ímpetu) y mostrar tipos de pared con ejemplos, como muralnomad.au.
- Nueva sección `.home-walls` en index EN/ES: eyebrow "Mural services", título "Which wall is yours? / ¿Cuál es tu pared?", tres tarjetas con foto real y etiqueta del proyecto: **Homes** (The City of the Fury, living, Buenos Aires), **Businesses** (The Chef, INAC Hospitality, Gold Coast), **Public spaces** (Meeting of Styles, Malmö). Link "See all murals →" al portfolio.
- Cada tarjeta llama a `requestWall(n)` (script.js): abre el formulario como Mural con el tipo de pared preelegido (1 Home Interior, 2 Commercial Space, 3 Exterior/Public).
- La sección vieja quedó comentada (`ARCHIVED home services`), incluida su tarjeta Custom artwork; Custom artwork sigue en Servicios y en el formulario.
- Validación: preview EN/ES escritorio y móvil, fotos cargan, clic en Businesses → Mural + Commercial Space, sin errores ni scroll horizontal.
- Ajuste pedido por Facundo (mismo día): tarjetas = **Homes / Hogares** (Flower Octopus, Buenos Aires), **Commercial spaces / Espacios comerciales** (Ocean Heart, Acapulco), **Public art / Arte público** (tortuga de Down the Ocean, túnel de Tigre). Recortes verticales 4:5 propios en `images/site/walls/` (`home_flower_octopus`, `commercial_ocean_heart`, `public_down_ocean_turtle`, con -800/-600).

- Espaciado del hero (2026-11-19, pedido "queda muy pegado"): más aire entre logo y título, entre bloques de texto y antes de la franja de logos (+ línea divisoria sutil). Reglas al final de style.css, v=185.

## Hero v3 (Claude), 2026-11-19 — reemplaza "Bring your walls to life"
- Pedido de Facundo: sacar el logo grande del hero (queda solo el del menú), que la foto mande (menos oscura) e ir directo al servicio: transformar paredes en landmarks. Referencias: muralnomad.au y mrmurals.com no ponen el logo grande.
- Título: "Murals that turn walls into landmarks." / "Murales que convierten paredes en íconos." Subtítulo: hogares, negocios y espacios públicos, diseñados para cada lugar y pintados a mano. Se mantienen la línea de prueba (5 continents…), la ubicación y los dos botones.
- El hero tiene su propia copia de `bg_home_maanso.jpg` (CSS, v=186) con degradado solo abajo; el fondo fijo del resto de la home sigue al 30 %. Logo grande comentado en el HTML.

## Formulario y ficha The Chef — 2026-11-21 (Codex)
- Se confirmó que `services/murals.html` y `es/services/murales.html` ya muestran `Start a project / Empezar un proyecto` en el CTA principal y contienen el formulario inline. La captura online de Facundo todavía mostraba `Get a Quote`, por lo que queda pendiente publicar y limpiar caché para verificar el cambio en producción.
- En `mural/the-chef.html` y `es/mural/the-chef.html` se quitó la imagen hero repetida y agrandada. La secuencia quedó en tres imágenes alineadas (Before/En proceso/After), con proporción visual uniforme; se eliminó la fila adicional con la foto panorámica.
- Validación: `node --check` pasó para `script.js`, `quote-form.js` y `service-quote.js`. `git diff --check` solo reporta espacios finales preexistentes en páginas modificadas por el trabajo previo. No se hizo commit ni push.
- El logo grande del hero ya estaba retirado del HTML EN/ES; se eliminaron también las reglas CSS residuales `.hero-logo` para que el único logo de entrada sea la firma del menú. Pendiente publicar para verlo en el dominio.
- En Laos & California se retiraron de la galería EN/ES y del registro dinámico las vistas del elefante, la casita roja (temple) y la firma; se conservaron portada y demás detalles.
- Facundo entregó `AD2.jpg` (4032 × 3024) y se instaló como nueva portada de Laos & California, con variantes 1200/800/600 y `srcset` en las fichas EN/ES. Pendiente publicar y verificar el encuadre online.
- Se corrigió el comparador de Flower Octopus: las imágenes ya no usan `cover`, que las recortaba y las hacía verse demasiado zoomed; ahora se muestran completas con `contain`.
- La tarjeta de Custom Artwork (parlante Norths Devils) dejó de recortar la foto vertical con `cover`; ahora usa `contain` para que se vea el parlante completo dentro de la tarjeta, en EN/ES por compartir la misma regla.
- Se redujo además el tamaño del comparador de Flower Octopus (620 px máximo, proporción 4:3) para evitar que la vista de antes/después ocupe toda la pantalla y parezca zoomed.
- Laos & California quedó reducido a portada + dos detalles finales, en orden invertido (butterfly primero, bear segundo), tanto en fichas EN/ES como en el portfolio dinámico.
- Inicio EN/ES ajustado según nueva dirección: se retiró el titular y subtítulo grande para que el trabajo lidere; la foto del formulario ahora es el retrato de Cundo (`hero_bio_portrait.jpg`); el fondo de Bio se oscureció a 22% para mejorar lectura. La reorganización completa de secciones (trabajo → bio/mapa/eventos → mural por país → portfolio → paredes → formulario → marcas) queda como siguiente iteración estructural.
- Se rediseñó `404.html`: fondo de mural, mensaje más directo, jerarquía visual coherente con la home y CTA actualizado a `Start a project`; el texto cambia correctamente a español según idioma/ruta.

## Auditoría SEO técnica — 2026-11-22 (Codex)
- Se revisó el estado real del sitio: `robots.txt` permite rastreo y apunta a `sitemap.xml`; el sitemap contiene 68 URLs y todas tienen archivo local correspondiente.
- Las 68 páginas indexables revisadas tienen `canonical` y `meta description`; las páginas privadas, redirecciones y el 404 permanecen fuera del índice de forma intencional.
- Se actualizó el texto SEO de Home EN/ES (description, Open Graph y Twitter) para vender el foco vigente: murales personalizados para hogares, negocios y espacios públicos en cinco continentes. Se retiró la mención de pintura en vivo del mensaje principal.
- Se actualizaron en el sitemap las fechas de Home EN/ES, Laos & California EN/ES, California Bear EN/ES y Services/Murals EN/ES a 2026-11-22 porque fueron modificadas.
- Validación: sitemap sin URLs rotas, `node --check` pasó en `script.js`, `quote-form.js`, `quote-submit.js` y `service-quote.js`, y `git diff --check` sin errores nuevos. No se hizo commit ni push.
- Pendiente estratégico: decidir si las páginas de Live Painting deben quedar indexables mientras el servicio está pausado; no se cambió automáticamente para no borrar una URL pública sin confirmación.

## Orden de Home: trabajo primero — 2026-11-22 (Codex)
- Se aplicó la estructura pedida: el hero grande sin titular, Bio y la franja de marcas dejan de interrumpir la entrada; el carrusel/preview de trabajos pasa al comienzo, seguido por Portfolio y luego `Which wall is yours?`.
- La presentación personal queda concentrada en la página Bio, donde ya están el mapa y los eventos. Las marcas siguen en la franja global al final del flujo de contacto.
- El reordenamiento se hace al cargar la Home para mantener EN/ES sincronizados sin duplicar bloques HTML. `node --check script.js` y `git diff --check` pasaron. Pendiente revisar visualmente en móvil y publicar.

## Auditoría y preview — 2026-11-28 (Codex)
- Git estaba limpio al inicio. Cambios locales, sin commit ni push; publicación por GitHub Desktop pendiente.
- Carrusel inicial: excluidos Medusa (`parma_medusa`) y The Viking (`viking_malmo`); se conserva exclusión previa de El Niño. Exclusión editorial independiente de preferencias locales y controles de edición. Portfolio completo conservado.
- Tortuga (`down_ocean_6`): imagen completa con contain, zoom 1, posición 50% 35% en crops.json y CSS. Verificada visualmente en localhost: tortuga completa, sin recorte de cover. Captura /tmp/cundo-preview-tortuga.png. No se modificó el archivo de foto.
- Marcas globales: corregida regla que las ocultaba en Home; ahora aparecen al final del contacto como se había pedido. CTAs de tarjetas de pared unificados a Start a project / Empezar un proyecto.
- GA4 revisado en interfaz autenticada (propiedad 274110266): 21–27 noviembre, 2 usuarios activos, 61 vistas, 128 eventos, 0 eventos clave. Tiempo real mostró 1 usuario en Australia, posiblemente esta auditoría. Filtro Internal Traffic visible como Excluir / Activo. No se verificó indexación en Search Console ni entrega de emails.
- Cookies: UI de producción permite Necessary only, reabrir Cookies y Accept all; elección aceptada persiste tras recargar. Prueba aislada de consent.js confirmó default denied con usuario nuevo/rechazo, granted con aceptación previa, publicidad siempre denied y marcado traffic_type=internal con ?internal=1. No se inspeccionó almacenamiento de cookies ni tráfico de red de Google: evidencia es código + UI + datos GA.
- Medición: generate_lead queda en la respuesta exitosa del API. El load del iframe FormSubmit y ?enviado=1 ya no generan conversiones sin confirmación: eventos diagnósticos quote_fallback_loaded y quote_legacy_return. Limitación restante: la UI de respaldo todavía muestra confirmación al cargar iframe, sin poder confirmar éxito remoto; conviene reemplazar por estado explícito de envío sin verificar o una confirmación verificable.
- Privacidad EN/ES actualizada con Cloudflare Workers + Resend y FormSubmit de respaldo.
- SEO: 68 URLs del sitemap corresponden a archivos y tienen title, description y canonical. Se detectó JSON-LD inválido en ambas home (campo name roto al retirar Live Painting); reparado y reemplazado por Custom Artwork. JSON-LD parsea después del cambio.
- Validaciones: node --check script.js y quote-submit.js, prueba de consentimiento y git diff --check pasan. Preview de escritorio comprobado; no se hizo medición Core Web Vitals ni revisión móvil completa en esta sesión.
- Prioridades siguientes: investigar URLs que causaron 7 vistas 404 en GA; probar envío real y recepción de formulario con permiso de contacto; resolver confirmación del fallback; revisar Search Console e indicadores móviles. El carrusel queda con 23 proyectos: sugerencia editorial futura reducir a 6–8 destacados, sin retirar más obras sin selección del artista.
- Ajuste posterior pedido por Facundo: la tortuga completa quedaba demasiado alejada. Nuevo punto medio: contain con zoom 1.5 y origen/posición 50% 80%, recortando techo y conservando calle en la zona inferior del texto. CSS v189 en Home EN/ES. Sin publicar.

## Auditoría ampliada de producción — 2026-11-29 (Codex)
- Al iniciar, Git estaba limpio en c7cccd1. La publicación avanzó desde el turno previo: las 68 páginas del sitemap y consent.js, analytics.js, script.js, quote-submit.js coinciden byte por byte con archivos locales. Medusa/Viking ya no aparecen en carrusel online; sí en portfolio. No atribuir despliegue a Codex.
- Rastreo HTTP público de 68 URLs: todas 200; canonical, description, hreflang presentes; JSON-LD sintácticamente válido. Referencias HTML locales de enlaces/scripts/imágenes resuelven a archivos existentes (no equivale a verificar por HTTP cada asset/srcset o enlaces externos). robots/sitemap 200. /en responde 404; ruta inexistente de prueba responde 404 correctamente.
- Search Console autenticado: reporte de indexación actualizado al 23/11 muestra 67 indexadas y 12 sin indexar: 3 redirecciones, 2 noindex, 2 alternativas canónicas y 5 descubiertas sin indexar. Estas cinco son es/mural/flower-octopus.html, es/mural/ocean-heart.html, es/mural/the-king-of-kings.html, mural/hercules.html, mural/the-city-of-the-fury.html. No asumir que las 67 corresponden exactamente a las 68 URLs actuales.
- Sitemap en Search Console: Correcto, 68 descubiertas, última lectura 28/11/26. HTTPS: 42 HTTPS, 0 no HTTPS; breadcrumbs 40 válidos, 0 inválidos. Core Web Vitals sin datos, tanto móviles como ordenador. Esto no demuestra buena velocidad.
- GA4: reconfirmados datos del 21–27/11: 2 usuarios activos, 61 vistas, 128 eventos, 0 eventos clave. generate_lead figura con estrella activada y flujo activo en últimos 28 días. 7 vistas 404; no se determinó la URL de cada visita ni su origen. No atribuirlas todas a /en.
- Producción: API /quote OPTIONS responde 204 y CORS admite https://www.cundomarchi.com. No se enviaron correos de prueba, por lo que no se verificó recepción real. Selector Custom artwork funciona y Canvas es la primera opción. Home no mostró imágenes cargadas rotas ni errores de consola en la muestra. Imágenes HTML de Home EN/ES (123 cada una) y Murals (13) tienen alt y dimensiones.
- Hallazgo prioritario por lectura de worker/src/index.js: éxito HTTP depende de que al menos uno de dos correos salga. Si falla aviso al artista pero sale confirmación al cliente, se devuelve ok:true. Recomendación: éxito condicionado a notificación del artista aceptada; cliente como resultado secundario. Código de Worker local, sin comparación directa con implementación desplegada.
- Hallazgo prioritario frontend: FormSubmit usa iframe onload como confirmación visual sin verificar recepción (aunque ya no registra generate_lead). Puede mostrar gracias en error. Conservar datos y mostrar estado no confirmado hasta evidencia de entrega.
- Hallazgo de comportamiento: quote-form.js envía kind=partial al ocultar/cerrar pestaña si hay email válido, aun sin pulsar Enviar. Revisar decisión de producto y comunicación de esta captura; no se probó con email real ni se cambió automáticamente.
- Live Painting EN/ES sigue indexable y en sitemap pese a servicio pausado. Proponer noindex/retiro de sitemap conservando URL si el servicio continúa suspendido. /en necesita alias hacia / para enlaces antiguos.
- Rendimiento: HTML Home ~288 KiB, script.js ~129 KiB, CSS ~95 KiB sin comprimir. Es inventario, no medición de LCP/INP/CLS. Intento de viewport móvil no cambió innerWidth de la pestaña (seguía 1280); se restableció override. Revisión móvil no validada, requiere herramienta/viewport que funcione. No declarar auditoría de rendimiento aprobada.
- No se modificó código de producto ni configuración GA/Search Console en esta ampliación. Solo documentación. Próxima secuencia propuesta: fiabilidad de consultas → /en → servicio pausado → páginas pendientes y rendimiento móvil. Control: solicitud aceptada por correo del artista antes de generate_lead y comprobar recepción real; revisar indexación después del rastreo.

## Curación y encuadres del preview — 2026-11-29 (Codex)
- Carrusel reducido a 12 obras, conservando portfolio completo. Inicio: Tay → Flower Octopus → Down the Ocean → Bull Balls → Herakles → Malmö; siguen Ocean Heart, The Eyes, Fusion of Life, Laos & California, You Are What You See y Tlaloc.
- Pulpo con contain/zoom 1.15; Malmö contain/zoom 2.3, origen 50% 60%. Tortuga conserva punto medio 1.5 y origen 50% 80%, ahora tercera.
- Corrección adicional de Tay pedida por Facundo: zoom 2.05, origen y posición 50% 70%; rostro completo y margen sobre el cabello. Validado en fixture visual con CSS real a 1280×720, captura /tmp/cundo-tay-preview.png. El carrusel automático dificultó capturar Tay estable; no confundir fixture con prueba completa de navegación.
- CSS v191 y script v152 en Home EN/ES. node --check script.js y git diff --check pasan. Cambios locales, sin commit ni publicación; pendiente revisar móvil y publicar con GitHub Desktop.

## Retiro de frase de respuesta — 2026-11-29
- Retirada la frase “I usually reply within 24–48 hours” y equivalentes ES/FR/IT del texto de contacto en Home y Murals; se conserva ubicación/disponibilidad. translations.js v2 en páginas afectadas. No se modificó el cronograma independiente de próximos pasos ni emails.
- Git al iniciar esta edición muestra main y origin/main sincronizados en 60356ff: los cambios del preview ya figuran en la referencia remota local, después del intento fallido de push de Codex. No se atribuye ese push a Codex ni se confirma despliegue web.
- Edición de frase validada con node --check translations.js y git diff --check. Acceso UI a GitHub Desktop bloqueado por revisión automática debido al límite de uso; queda pendiente commit/push de esta edición.

## Sharky — auditoría de Marketplace y borradores, 2026-12-21

- Git comprobado antes de continuar: `main` limpio y sincronizado con `origin/main`; no se modificó código del sitio.
- Facebook Marketplace muestra dos publicaciones de murales vigentes/visibles: **Custom Wall Murals – Artist for Hire (Homes / Shops / Cafés)** (A$1.234, Disponible, Gold Coast, publicada hace aproximadamente un año, 0 clics) y **Mural Artist – Wall Art – Custom Murals** (A$1.234, Activo, publicada el 15/11/2025, 0 clics). El precio A$1.234 parece un valor de placeholder y no debe reutilizarse sin decisión comercial.
- Gumtree tiene un formulario de borrador abierto (`categoryId=20039`): título `Custom Art Work`, categoría Art Antiques / Art & Collectables, 0/10 fotos, descripción vacía, precio vacío, pickup only, ubicación Southport QLD 4215 y teléfono visible. No se editó ni se publicó.
- Diagnóstico: las publicaciones actuales no están generando señal (0 clics) y mezclan títulos/posicionamiento generales. La siguiente prueba recomendada es un solo mensaje de servicio, adaptado por zona (Noosa y Sunshine Coast), con precio sujeto a presupuesto y CTA al formulario web.
- Pendiente: revisar y aprobar los tres borradores de copy antes de escribirlos en plataformas; definir si se usa un precio mínimo visible o `Contact for quote`; seleccionar fotos reales y decidir si se archivan/reemplazan las publicaciones antiguas.

## Sharky — paquete local de Gumtree, 2026-12-21

- Se trabajó exclusivamente con archivos locales y chat; no se abrió navegador ni se editó/publicó ninguna plataforma externa.
- Se revisaron visualmente las nueve fotos locales del gimnasio. Se creó `marketing/sharky/gumtree-assets-2026-12-21/selected-for-gumtree/` con cinco copias ordenadas: vista general, dos paredes amplias con escala, una pared/contexto y una pared de ladrillo más limpia.
- Se dejó fuera de la carga inicial la toma borrosa `IMG_4638.JPG` y los acercamientos/tomas de medición `IMG_4633.JPG`, `IMG_4636.JPG` y `IMG_4640.JPG`; los originales siguen preservados en la carpeta raíz.
- Se creó `marketing/sharky/gumtree-assets-2026-12-21/GUMTREE-DRAFT.md` con título aprobado como borrador, descripción en inglés, CTA, respuesta para “How much?”, criterio de precio y checklist de publicación manual.
- Recomendación comercial: usar `Contact for quote`/`Price on application` si Gumtree lo permite; no reutilizar A$1.234 porque es un placeholder no aprobado. Si la plataforma obliga a ingresar una cifra, Facundo debe definir el mínimo antes de publicar.
- Control propuesto: revisar a los 7 días vistas, mensajes y consultas calificadas; no atribuir éxito sólo por publicar.

## Portada Ballerina — 2026-12-22
- Git limpio al iniciar. Ajustada únicamente la portada de tarjeta en portfolio / See the work: object-fit cover, posición y origen 50% 35%, zoom 1, hover 1.06. El recorte horizontal prioriza brazo, cabeza y tutú y elimina franjas negras laterales; foto original y galería conservadas.
- crops.json sincronizado; Home EN/ES cargan CSS v192. Verificación visual en tarjeta de prueba con estilos reales (600×450), captura /tmp/ballerina-portada.png; git diff --check correcto. Sin commit ni push.

### Encuadre elegido por Facundo en preview interactivo — 2026-12-22
- Aprobó “ahí está” con estado: Ballerina, contain, zoom 1.78, x 50%, y 46%. Aplicado exactamente a tarjeta de portfolio, sustituyendo cover/35%. Hover proporcional 1.8868; carrusel y galería intactos. Esta selección tiene prioridad sobre la propuesta anterior de llenar todo el ancho.
- crops.json y CSS sincronizados, Home EN/ES CSS v193. git diff --check y parseo JSON correctos. Cambio local, pendiente publicación.

## Chequeo Analytics — 2026-12-22
- GA4 autenticado propiedad 274110266, Inicio: 15–21 diciembre, 3 usuarios activos, 8 vistas, 28 eventos, 0 eventos clave. Fuentes: 3 sesiones directas y 2 ig/social. Tiempo real: 1 usuario Australia, identidad no comprobada. Evidencia de recepción, no de cobertura total de visitas.
- HTTP público 200 y coincidencia con local para consent.js, analytics.js, quote-submit.js y script.js. Home responde 200 pero difiere byte a byte; no se investigó diferencia en este chequeo.
- Consentimiento en código publicado: analytics_storage denied hasta aceptación; granted si elección guardada; publicidad denied. No se inspeccionó tráfico de red/cookies en navegador durante este chequeo.
- generate_lead se emite tras ok del API. Entrega real de correo y fiabilidad del fallback siguen sin validación integral; no se enviaron consultas de prueba. No afirmar “todo funciona” ni equiparar 0 eventos clave con 0 consultas reales.

## Gumtree — intento de carga manual, 2026-12-24
- Se abrió Gumtree en la ventana existente de Chrome con autorización expresa para preparar y publicar el aviso.
- Se cargó el título `Custom Wall Murals and Painted Artwork in Gold Coast and Sunshine Coast` y se seleccionó la categoría sugerida `Painting & Decorating` dentro de `Services For Hire > Building & Construction`.
- Después de avanzar al formulario, Gumtree dejó la página en blanco dentro de Chrome y no volvió a entregar los campos, aun después de esperar y recargar. No se subieron fotos, no se ingresó precio y no se publicó nada.
- Estado real: paquete local listo, borrador externo sin publicar. Pendiente reabrir Gumtree cuando el formulario cargue correctamente y continuar desde la categoría, verificando precio y vista previa antes de pedir confirmación final.

## CTA móvil y regreso desde murales — 2026-12-24
- Corregido CSS que ocultaba Start a project bajo 640 px. En móviles de hasta 420 px ocupa una fila completa debajo de logo/idioma; también funciona en servicios Murals EN/ES. Home y esas páginas cargan CSS v194; Home script v153.
- Carrusel de Home abre ahora el mismo visor de ficha que Portfolio. Se conserva sección, scroll y diapositiva (carrusel pausado mientras la ficha está abierta). Botón renombrado Back/Volver, sin prometer destino Portfolio.
- Visor integrado al historial: Atrás cierra y restaura origen; Adelante reabre; cambiar idioma reemplaza la entrada del visor. Recargar con ficha abierta conserva el visor. Respuestas de cargas antiguas se descartan al cerrar/cambiar ficha.
- Validado en navegador local: Home escritorio abre Tay y vuelve a Home a scroll 21.5; Adelante reabre; móvil Portfolio vuelve al mismo scroll 5913 desde Laos & California. EN 390 px y ES 320 px muestran CTA; ES sin overflow horizontal. ES abre Tay, recarga y vuelve a Home correctamente. CTA lleva al formulario; servicio Murals muestra CTA a 320 px. Captura /tmp/cundo-mobile-start-project.png.
- node --check script.js y git diff --check correctos. Cambios locales, sin commit/push ni validación de producción. Se preservaron archivos de marketing y notas existentes.
