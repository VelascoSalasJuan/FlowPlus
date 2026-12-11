# PROMPTS — Generador de imágenes por lote con respaldo automático

## Cómo usarlo

1. Crea una carpeta nueva para el proyecto y copia dentro `CLAUDE-generador.md`, **renombrado a `CLAUDE.md`**.
2. Abre Claude Code en esa carpeta.
3. Pega los prompts **uno por uno, en orden**. No pases al siguiente hasta que el anterior compile (`npm run build`) y lo hayas revisado en el navegador.
4. Los prompts 0 a 10 son la Fase 1 (sin gastar nada). Del 11 al 13, los proveedores reales. El 14 es la Fase 2 (Flow). El 15 es la Fase 3 (extensión).

---

## Prompt 0 — Preparación

```text
Lee CLAUDE.md completo. Es el contexto de todo el proyecto.

Antes de escribir código, respóndeme con un plan corto: carpetas y archivos que vas a crear.

Luego, sin construir todavía ninguna pantalla:
1. Crea un proyecto Vite + React (JavaScript) en la carpeta actual. Instala vitest, idb-keyval y jszip. Configura ESLint básico.
2. Configura el alias "@" hacia "src" en vite.config.js y jsconfig.json.
3. En vite.config.js agrega un proxy de desarrollo: la ruta /proxy/omniroute debe reenviar a http://localhost:20128 (quitando el prefijo).
4. Crea la estructura de carpetas del mapa de componentes de CLAUDE.md (solo las carpetas base).
5. Crea src/estilos/reset.css y src/estilos/tema.css con las variables de la sección 5 de CLAUDE.md. Impórtalos en main.jsx.
6. Crea src/config/app.js con: nombre de la app ("Generador de Escenas"), versión, relación de aspecto por defecto "16:9", imágenes por prompt por defecto 1, velocidad por defecto "rapida", reintentos máximos 3, esperas de reintento [2000, 4000, 8000], y el ancho del panel (420).
7. Crea src/servicios/almacenamiento.js: funciones asíncronas leer(clave), guardar(clave, valor) y borrar(clave) con localStorage dentro de try/catch. Es el único archivo que toca localStorage.
8. App.jsx: un contenedor centrado de 420 px de ancho, fondo oscuro, con un título provisional.
9. .gitignore (incluye .env y node_modules), git init y primer commit.

Verifica con npm run dev y npm run build.
```

---

## Prompt 1 — Componentes compartidos

```text
Siguiendo CLAUDE.md (secciones 4, 5 y 6), crea en src/components/compartidos/ los componentes de presentación. Cada uno en su carpeta con .jsx y .module.css, sin lógica de datos:

- ContenedorSeccion: props titulo, subtitulo, derecha (slot a la derecha del título), children. Fondo --superficie, borde fino, esquinas redondeadas.
- BotonIcono: props icono ("engranaje", "ayuda", "reloj", "reintentar", "editar", "quitar", "carpeta", "descargar"), titulo, onClick, deshabilitado. Íconos SVG simples y propios.
- ChipsOpcion: grupo de botones de selección única. Props opciones [{valor, etiqueta, deshabilitada}], valor, onCambiar, columnas. El seleccionado en blanco con texto oscuro, los demás en --superficie-2.
- Etiqueta y Insignia: pastillas pequeñas con texto y color (verde, amarillo, naranja, rojo, azul, gris).
- BarraProgreso: props valor (0–1), color.
- ZonaSoltar: recuadro punteado "Haz clic para añadir" o "Suelta imágenes aquí". Props onArchivos, multiple, aceptar. Maneja clic y arrastrar-soltar.
- ModalBase: props abierto, titulo, onCerrar, children; cierra con Escape y clic fuera.
- MensajeVacio, Miniatura (imagen cuadrada con borde, prop src y onClick), InterruptorSwitch, CampoNumero (con mínimo, máximo y unidad).

Crea también una página de galería de componentes, visible cuando la URL termine en #galeria, que muestre cada componente con varios ejemplos. Va en src/components/GaleriaComponentes/.

Verifica con npm run build y haz commit.
```

---

## Prompt 2 — Dominio: prompts, nombres y modelos (con tests)

```text
Lee las secciones 7, 10 y 11 de CLAUDE.md. En src/dominio/ crea funciones puras, cada una con su archivo y pruebas Vitest:

1. parsearPrompts.js: recibe un texto y devuelve una lista de escenas { numero, texto, nombre, refsNombradas }.
   - Bloques separados por una o más líneas en blanco; un bloque = una escena.
   - Líneas que empiezan con "//" se ignoran.
   - "#nombre" da nombre al resultado (se quita del texto enviado y se guarda en nombre). "@nombre" se guarda en refsNombradas y se mantiene en el texto como mención.
   - Valida: nombres duplicados con "#", y "@nombre" que apunta a un "#nombre" definido en una escena posterior (error claro).
   - Devuelve también una lista de advertencias.
   Pruebas con: 1 escena, varias, líneas en blanco múltiples, comentarios, #/@ válidos y los casos de error.
2. plantillaNombres.js: aplica una plantilla ({n:3}, {i}, {nombre}, {proveedor}, {modelo}) y limpia el resultado para que solo tenga letras, dígitos, espacios y . _ -. Por defecto: "{n:3}" si hay 1 imagen por prompt y "{n:3}-{i}" si hay varias. Pruebas.
3. modelosLogicos.js: catálogo de modelos lógicos ("nano-banana-pro", "nano-banana-2-1", "nano-banana-lite") con su etiqueta.
4. relacionesAspecto.js: lista de relaciones (16:9, 4:3, 1:1, 3:4, 9:16) y una función que las traduce a ancho×alto aproximados para proveedores que usan tamaños (por ejemplo 16:9 → 1792×1024, 1:1 → 1024×1024, 9:16 → 1024×1792, 4:3 → 1365×1024, 3:4 → 1024×1365). La tabla debe ser configurable por proveedor.
5. errores.js: las clases de error de la sección 8 de CLAUDE.md (ErrorCuotaAgotada con reiniciaEn, ErrorLimiteRitmo con reintentarEnMs, ErrorTemporal, ErrorContenidoRechazado, ErrorAutenticacion, ErrorConfiguracion), todas con un campo proveedorId opcional.
6. estados.js: constantes de estado de escena y de lote de la sección 7.

Ejecuta las pruebas y haz commit.
```

---

## Prompt 3 — Proveedores, orquestador y mock con cuotas simuladas

```text
Esta es la parte más importante del proyecto. Lee las secciones 8 y 9 de CLAUDE.md.

1. src/servicios/proveedores/contrato.js: documenta el contrato de un proveedor con JSDoc y exporta una función validarProveedor(obj).
2. src/servicios/proveedores/mock.js: un proveedor simulado configurable por parámetros: nombre, límite de imágenes antes de agotarse (cuota), latencia, probabilidad de error temporal, probabilidad de rechazo de contenido. Genera una imagen de relleno con un canvas (un color distinto por proveedor, con el número de escena y el nombre del proveedor escritos). Al agotarse lanza ErrorCuotaAgotada con reiniciaEn.
3. src/servicios/uso.js: contadores por proveedor y por día (imágenes generadas hoy, agotadoHasta, ultimoError), guardados con almacenamiento.js y reiniciados al cambiar de fecha.
4. src/servicios/orquestador/: 
   - cadena.js: dada la lista de proveedores configurados y su estado, devuelve el siguiente proveedor disponible respetando el orden y los "agotadoHasta".
   - ritmo.js: controla la concurrencia (Lenta 1, Equilibrada 2, Rápida 4, Personalizada con intervalo) y la reducción a la mitad ante ErrorLimiteRitmo, con recuperación tras 10 éxitos.
   - reintentos.js: espera creciente [2000, 4000, 8000] ms.
   - orquestador.js: ejecuta un lote siguiendo EXACTAMENTE las reglas de la sección 9 de CLAUDE.md: respaldo automático, modos "Automático", "Pausar y esperar" y "Mismo proveedor para todo el lote", espera por cuota con temporizador de reanudación, Detener con AbortController, escenas con @nombre que esperan a su #nombre, e insignia del proveedor que generó cada imagen. Emite eventos de progreso (suscripción por callbacks) sin depender de React.
5. Pruebas Vitest del orquestador con proveedores mock y un reloj falso (fake timers). Casos obligatorios:
   a) Con un proveedor A de cuota 5 y un B de cuota ilimitada, un lote de 12 escenas termina completo: las 5 primeras con A y las 7 restantes con B, y los números de escena no cambian.
   b) Con el modo "Pausar y esperar", al agotarse A el lote queda en "esperando-cuota" y no usa B.
   c) Con el modo "Mismo proveedor para todo el lote", queda fijado el primer proveedor que genera con éxito.
   d) Si todos los proveedores se agotan, el lote espera y se reanuda cuando pasa el reinicio.
   e) ErrorLimiteRitmo reduce la concurrencia y luego la recupera.
   f) ErrorContenidoRechazado marca la escena como rechazada y el lote sigue.
   g) Detener cancela y deja pendientes las escenas sin terminar.
   h) Una escena con @nombre espera a que su #nombre exista.
Haz commit al terminar.
```

---

## Prompt 4 — Persistencia y descargas

```text
Lee las secciones 10 y 11 de CLAUDE.md.

1. src/servicios/persistencia.js (IndexedDB con idb-keyval o un wrapper propio): guardar y leer imágenes (blobs) por clave, la biblioteca de referencias, el lote actual y el historial de los últimos 10 lotes. Funciones para limpiar y para calcular el espacio usado.
2. src/servicios/descargas/: 
   - index.js: elige la implementación según el entorno.
   - descargaCarpeta.js: usa la File System Access API (showDirectoryPicker) para escribir en una carpeta elegida por el usuario, creando la subcarpeta del lote (lote-AAAAMMDD-HHmm), con los archivos numerados según la plantilla y el manifest.json (por escena: número, prompt, nombre, proveedor, modelo, archivos, hora).
   - descargaZip.js: la misma salida en un ZIP con jszip, como alternativa.
   - descargaExtension.js: solo la interfaz vacía por ahora, con un comentario de que se implementará con chrome.downloads en la Fase 3.
3. Descarga automática: el orquestador, al terminar cada imagen, debe poder avisar para que se escriba de inmediato si el ajuste está activo. Conéctalo mediante un callback, sin acoplar el orquestador a las descargas.
4. Pruebas de la plantilla de nombres con el manifest y de la lógica de nombres con varias imágenes por prompt.

Haz commit al terminar.
```

---

## Prompt 5 — Estructura de la interfaz

```text
Crea src/components/PanelPrincipal/ y sus primeros hijos, siguiendo la sección 6 de CLAUDE.md y el mapa de la sección 4.

- PanelPrincipal: maneja la pestaña activa: "Imágenes" | "Videos" (deshabilitada, con la etiqueta "Próximamente") | "Galería" | "Uso". Solo la pestaña "Imágenes" muestra el formulario completo; las demás montan sus paneles (PanelGaleria y PanelUso, por ahora vacíos con MensajeVacio).
- components/EncabezadoApp/: TituloApp (nombre y subtítulo "Generación de imágenes por lote"), ChipVersion y BotonAyuda.
- components/BarraEstado/: ChipEstado que muestra "Listo · Proveedor activo: {nombre}", "Sin proveedores activos", "Generando…" o "Esperando cuota · se reanuda a las {hora}", con un punto de color; y BotonAjustes (engranaje) que abre el panel de ajustes (por ahora solo llama a onAbrirAjustes).
- Crea los hooks useLote y useCola vacíos con la interfaz que usarán los demás componentes (estado del lote, escenas, estado de ejecución, iniciar, detener).

Móntalo en App.jsx. La barra inferior (BarraEjecucion) debe quedar fija abajo con los botones "Iniciar" y "Detener" (Detener deshabilitado cuando no hay ejecución). Todavía no conectes el orquestador. Haz commit al terminar.
```

---

## Prompt 6 — Referencias y biblioteca

```text
Crea components/SeccionReferencias/ dentro de PanelPrincipal/components/, con sus hijos SlotReferencia y BibliotecaReferencias.

- SeccionReferencias: ContenedorSeccion con el título "Imágenes de referencia" y a la derecha "Sujeto · Escena · Estilo". Contiene tres SlotReferencia.
- SlotReferencia: props categoria. Muestra el título en negrita y su ayuda ("Sujeto — quién / qué (hasta 100)", "Escena — dónde ocurre (hasta 100)", "Estilo — estilo visual / ambiente (hasta 100)"), un botón "Biblioteca" a la derecha, y debajo la ZonaSoltar. Las imágenes añadidas se ven como miniaturas con un botón para quitarlas. Máximo 100 por categoría (el total puede combinarse).
- BibliotecaReferencias: ModalBase con la lista de imágenes guardadas (miniatura y nombre editable, que sirve para usarlas con @nombre), filtro por categoría, botones para añadir al slot, renombrar y borrar. Usa useBiblioteca (nuevo hook) con la persistencia del Prompt 4.
- Valida que el nombre de cada imagen de la biblioteca sea único y solo tenga letras, dígitos y guiones (para poder usarlo con @nombre).

Conecta las referencias globales con el estado del lote (useLote). Haz commit al terminar.
```

---

## Prompt 7 — Opciones del lote

```text
En PanelPrincipal/components/ crea las secciones de opciones, cada una conectada a la configuración del lote (useLote):

- SeccionModelo: ChipsOpcion con "Nano Banana Pro", "Nano Banana 2.1" y "Nano Banana Lite", en una cuadrícula como en la referencia (dos arriba y uno abajo a ancho completo). Título "Modelo".
- SeccionRelacionAspecto: ChipsOpcion con 16:9, 4:3, 1:1, 3:4 y 9:16 en una fila. Título "Relación de aspecto".
- SeccionImagenesPorPrompt: ChipsOpcion ×1, ×2, ×3 y ×4. Título "Imágenes por prompt".
- SeccionCalidad: ChipsOpcion "Estándar" y "Ampliación 2K" con la nota "La ampliación 2K usa un paso extra con su propia cuota diaria y vuelve a Estándar si no está disponible."
- SeccionReferenciasPorPrompt: un botón "Una imagen distinta para cada prompt…" con el texto "Da a ciertos prompts sus propias referencias (hasta 100); reemplazan a las globales." Abre ModalReferenciasPorPrompt (en su carpeta components/): lista las escenas cargadas y permite asignar a cada una referencias propias desde la biblioteca o nuevas.
- SeccionVelocidad: ChipsOpcion "Lenta", "Equilibrada", "Rápida" y "Personalizada". Si es "Personalizada", aparece un CampoNumero para el intervalo en segundos. Título "Velocidad de generación".

Guarda la configuración en almacenamiento.js para que persista. Haz commit al terminar.
```

---

## Prompt 8 — Prompts, cola y ejecución

```text
Conecta todo con el orquestador. En PanelPrincipal/components/:

1. SeccionPrompts (hijos en su carpeta components/: PestanasEntrada, EntradaTexto, EntradaArchivo, BotonGuiaPrompts, ModalGuiaPrompts):
   - Título "Prompts" con el contador "{n} prompts cargados" y a la derecha el botón "Guía de prompts" (abre un modal con ejemplos de la sintaxis de la sección 10 de CLAUDE.md).
   - Pestañas "Subir archivo" (acepta .txt) y "Pegar texto".
   - Texto de ayuda: "Separa cada prompt con una línea en blanco."
   - Botón "Cargar prompts": usa parsearPrompts, muestra las advertencias y crea las escenas en el lote.
2. SeccionCola (hijos: EncabezadoCola, PestanasCola, ItemCola, PanelHistorial):
   - EncabezadoCola: título "Cola", botón de historial (reloj), botón "Limpiar" y el contador "{hechas} / {total}".
   - PestanasCola: por ahora una sola pestaña "Principal".
   - ItemCola: número y texto del prompt; estado ("Pendiente", "Generando…", "Hecho — 1/1", "Fallido", "Rechazado", "Esperando cuota"); miniaturas de los resultados (clic para ampliar); Insignia con el proveedor que generó la imagen (y una marca especial si es distinto al de la primera escena); botones de reintentar (⟳), editar (✎, edita el texto y permite volver a ejecutar) y quitar. Colores según la sección 5.
   - PanelHistorial: lista de los últimos 10 lotes; permite restaurar uno (incluso si falló o se interrumpió) y retomarlo con "Iniciar".
3. BarraEjecucion: botón "Iniciar" (carga el lote en el orquestador), "Detener", barra de progreso, el proveedor activo y, si el lote está en "Esperando cuota", el tiempo restante. Antes de iniciar, si algún proveedor tiene costo configurado, muestra el costo estimado.
4. Conecta los hooks useLote y useCola con los eventos del orquestador: el estado de cada escena, las imágenes (guardadas en IndexedDB) y el estado del lote se actualizan en tiempo real. El proveedor por defecto de esta etapa es el Mock con cuota baja (por ejemplo 5 imágenes) y un segundo Mock ilimitado, para ver el respaldo en acción.

Prueba en el navegador con 12 prompts: debe verse el cambio de proveedor en la cola a mitad del lote. Haz commit al terminar.
```

---

## Prompt 9 — Galería y Uso

```text
1. PanelGaleria: muestra todas las imágenes del lote actual como una cuadrícula con el número de escena, el proveedor y el modelo. Al hacer clic se amplía. Botones: "Descargar todo (ZIP)", "Guardar en carpeta" (descargaCarpeta) y "Descargar esta imagen". Si no hay imágenes, MensajeVacio.
2. PanelUso (hijo TarjetaProveedorUso en su carpeta components/): una tarjeta por proveedor configurado con: nombre, estado (Activo, Agotado hasta {hora}, Desactivado), imágenes generadas hoy, el último error, el costo estimado acumulado si hay costoPorImagen, y un botón "Marcar como disponible" para quitar manualmente un "agotado". Arriba, un resumen del día: total de imágenes por proveedor y total general.

Los datos salen de servicios/uso.js a través del hook useUso. Haz commit al terminar.
```

---

## Prompt 10 — Ajustes y cadena de proveedores

```text
Crea src/components/PanelAjustes/ (panel que se abre desde el engranaje, a pantalla completa dentro del ancho del panel) con hijos en su carpeta components/:

- SeccionCarpetaDescarga: botón "Elegir carpeta", muestra la carpeta actual, interruptor "Descarga automática" y selector entre "Escribir en carpeta" y "ZIP".
- SeccionNombres: campo de plantilla de nombres con vista previa en vivo ("001-1.png"), y una lista de las variables disponibles.
- SeccionCadenaProveedores (hijos: ListaProveedoresOrdenable y FormularioProveedor): lista de los proveedores configurados que se puede reordenar (arrastrar o con flechas arriba/abajo), con un interruptor de activar/desactivar y un botón para editar. FormularioProveedor: nombre, tipo, URL base, API key (campo de contraseña), mapa de modelos (qué id de modelo usa cada modelo lógico), costo por imagen opcional, y un botón "Probar conexión" que genera una imagen de prueba.
- SeccionRespaldo: selector del modo (Automático, Pausar y esperar, Mismo proveedor para todo el lote) con una explicación breve de cada uno, interruptor "Probar otros proveedores si se rechaza un prompt", y reintentos máximos.
- SeccionEstilo: campo "Prefijo de estilo (se antepone a todos los prompts)", con una ayuda que explique por qué conviene.
- SeccionAvanzado: borrar caché de imágenes, borrar historial, borrar la biblioteca y ver el espacio usado (cada uno con confirmación).

Las API keys se guardan solo en el almacenamiento local y nunca se muestran completas. Crea el hook useAjustes. Haz commit al terminar.
```

---

## Prompt 11 — Proveedor OmniRoute

```text
Implementa src/servicios/proveedores/omniroute.js con el contrato de la sección 8 de CLAUDE.md.

- URL base configurable (por defecto "/proxy/omniroute/v1", que usa el proxy de Vite) y API key opcional (encabezado Authorization: Bearer).
- Genera con POST {urlBase}/images/generations con un cuerpo compatible con OpenAI: { model, prompt, n, size } (y response_format "b64_json" si el servidor lo acepta). El "model" sale del mapa de modelos del proveedor (puede ser el nombre de un combo de OmniRoute) y "size" de la tabla de relaciones de aspecto.
- Procesa la respuesta de forma TOLERANTE: acepta data[i].b64_json o data[i].url (si es una URL, descárgala como blob). Si la respuesta trae otra forma, lanza un error claro que muestre el JSON recibido (recortado).
- Clasifica errores: 429 con indicios de cuota o saldo agotado → ErrorCuotaAgotada; 429 por ritmo → ErrorLimiteRitmo (leer el encabezado Retry-After si existe); 401 y 403 → ErrorAutenticacion; 400 con indicios de seguridad o contenido → ErrorContenidoRechazado; 5xx y errores de red → ErrorTemporal. Si el servidor no responde en localhost, ErrorConfiguracion con el mensaje "OmniRoute no responde: ¿está en marcha?".
- Capacidades: sin referencias en esta etapa (si OmniRoute las admite, lo anotaremos después), sin ampliación 2K.
- "Probar conexión": una imagen de prueba con 1 imagen.
- Añade la función listarModelos() que consulte {urlBase}/models para ayudar a rellenar el mapa de modelos.

Dime exactamente qué debo probar en mi OmniRoute para validar la respuesta real (panel Media y Providers). Haz commit al terminar.
```

---

## Prompt 12 — Proveedor Gemini (opcional, de pago)

```text
Implementa src/servicios/proveedores/gemini.js con el contrato de la sección 8 de CLAUDE.md, usando la API de Gemini para generar imágenes.

- API key configurable. El id del modelo es configurable por modelo lógico (los nombres de los modelos de imagen cambian con el tiempo; no los fijes en el código).
- Petición: POST a generateContent del modelo, con el prompt como texto y, si hay referencias, las imágenes como partes inline en base64. Pide la modalidad de respuesta con imagen.
- La relación de aspecto se indica según lo que admita la API; si no se puede, añade la indicación al prompt y avisa en la insignia.
- Procesa la respuesta de forma tolerante (busca la parte con datos de imagen en base64). Si no hay imagen, lanza un error claro con el texto de la respuesta.
- Clasifica los errores como en OmniRoute (429 de cuota → ErrorCuotaAgotada, etc.).
- Capacidades: referencias = sí.
- costoPorImagen configurable (para el estimado).

Dime qué debo comprobar en mi cuenta antes (que la generación de imágenes por API esté disponible en mi nivel y su costo). Haz commit al terminar.
```

---

## Prompt 13 — Proveedor Cloudflare Workers AI (opcional)

```text
Implementa src/servicios/proveedores/cloudflare.js con el contrato de la sección 8 de CLAUDE.md, usando Workers AI para generar imágenes con un modelo FLUX.

- Datos configurables: ID de cuenta, token de API y el id del modelo.
- Petición: POST a la API de Cloudflare (ruta ai/run del modelo) con Authorization Bearer. En la Fase 1 usa un proxy de Vite (/proxy/cloudflare) para evitar problemas de CORS.
- Procesa la respuesta de forma tolerante (puede venir la imagen en base64 dentro del JSON o como binario). Si hay otra forma, lanza un error claro.
- Clasifica los errores; la cuota diaria gratuita agotada → ErrorCuotaAgotada con reinicio estimado a la medianoche UTC.
- Capacidades: sin referencias, sin ampliación 2K.
- Un solo imagen por llamada: el proveedor debe repetir las llamadas si cantidad > 1.

Dime qué debo configurar en mi cuenta de Cloudflare (Workers AI) y cómo comprobar mi cuota diaria. Haz commit al terminar.
```

---

## Prompt 14 — Adaptador de Google Flow (Fase 2)

```text
Esta es la parte frágil. NO inventes selectores ni adivines cómo está construida la página de Flow.

Paso 1 — Antes de escribir el adaptador, entrégame:
a) Un script corto, para pegar en la consola de DevTools de la pestaña de un proyecto de Flow, que imprima la información que necesitas: el elemento donde se escribe el prompt (etiqueta, atributos, si es textarea o contenteditable), el botón de generar, los controles de modelo, relación de aspecto y cantidad, la zona donde aparecen los resultados, los indicadores de carga y cualquier mensaje de error o de falta de créditos.
b) Una lista de capturas y textos que debo darte (por ejemplo, el mensaje exacto que muestra Flow cuando se agotan los créditos).
Espera mi respuesta antes de seguir.

Paso 2 — Con mi información, implementa src/servicios/proveedores/flow/ (con un archivo selectores.js que concentre TODOS los selectores, con alternativas por aria-label, rol y texto, para repararlos en un solo lugar):
- Detecta una pestaña de Flow abierta (URL del proyecto) y muestra en la barra de estado "Listo · Proyecto {id}".
- Para cada escena: escribe el prompt (para campos controlados por frameworks, usa el setter nativo y dispara los eventos de input), aplica modelo, relación de aspecto y cantidad, pulsa generar y espera a que terminen (MutationObserver con tiempo límite y detección de que desaparece el indicador de carga).
- Extrae las imágenes resultantes (puede ser blob: o una URL firmada), descárgalas como blob dentro del contexto de la página y pásalas al panel (por mensajes, convirtiendo a base64 o en trozos si hace falta).
- Detecta la falta de créditos con una lista configurable de textos y lanza ErrorCuotaAgotada. Detecta rechazo de contenido y lanza ErrorContenidoRechazado.
- Ritmo: esperas aleatorias de 3 a 8 segundos entre envíos en modo Equilibrada o Lenta; en Rápida, paralelo con un aviso del riesgo de que Google limite la cuenta.
- Botón Detener funcional.
- Capacidades: referencias = según lo que permita la interfaz de Flow (dímelo).

Incluye en el README una advertencia: automatizar la interfaz puede ir contra los términos de Flow y puede romperse si Google cambia la página; es para uso personal y a ritmo moderado.

Haz commit al terminar.
```

---

## Prompt 15 — Convertir en extensión de Chrome (Fase 3)

```text
Convierte el proyecto en una extensión de Chrome (Manifest V3) sin reescribir los componentes.

1. Instala @crxjs/vite-plugin (o configura un build de Vite con múltiples entradas si hay problemas) y crea manifest.json: nombre desde config/app.js, version, manifest_version 3, permisos "storage", "unlimitedStorage", "downloads", "sidePanel", "tabs" y "scripting", host_permissions para el dominio de Flow, http://localhost:20128/* y los dominios de las APIs que uses.
2. Panel lateral: al hacer clic en el ícono se abre el panel lateral con la app (chrome.sidePanel). El ancho se adapta al del panel.
3. background.js (service worker) para abrir el panel y coordinar mensajes con el content script de Flow.
4. content script de Flow: carga el adaptador de la Fase 2 solo en las páginas de Flow.
5. Implementa descargaExtension.js con chrome.downloads: guardar en una subcarpeta de Descargas por lote y con los nombres numerados, más el manifest.json.
6. Cambia solo servicios/almacenamiento.js para usar chrome.storage.local cuando exista. Elimina los proxys de Vite y usa las URL reales con host_permissions.
7. Verifica que no se cargue ningún script desde internet (política de Manifest V3).
8. Genera íconos de 16, 48 y 128 px.
9. README con los pasos para cargarla: chrome://extensions, activar el Modo desarrollador y "Cargar descomprimida" con la carpeta dist.

Verifica que funciona igual dentro de la extensión (cola, respaldo, descargas, ajustes). Haz commit al terminar.
```

---

## Prompt 16 — Revisión final

```text
Revisa todo el proyecto contra CLAUDE.md:
1. Convención de carpetas: componentes usados por dos o más padres que no estén en compartidos, y carpetas components/ vacías.
2. Que no haya fetch, IndexedDB ni lógica del orquestador dentro de componentes de presentación.
3. Que las reglas de la sección 9 (orquestador) estén cubiertas por pruebas y que todas pasen.
4. Que ninguna API key esté en el código ni en el historial de Git.
5. Estados de carga, error y vacío en todas las pantallas, y mensajes claros cuando falta configurar un proveedor.
6. Que los textos de la interfaz coincidan con la sección 6.
7. Ejecuta npm run build, las pruebas y el linter.

Dame la lista de lo que corregiste y de lo que dejaste pendiente.
```
