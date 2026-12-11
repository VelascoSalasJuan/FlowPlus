# CLAUDE.md — Generador de imágenes por lote con respaldo automático

(Este archivo debe llamarse `CLAUDE.md` dentro de la carpeta del proyecto nuevo.)

Lee este archivo completo al empezar cada sesión. Es el contexto permanente del proyecto.

## 1. Qué estamos construyendo

Una herramienta **de uso personal** para generar por lote las imágenes de las escenas de un video (por ejemplo, un canal de historia con un personaje stickman). Se pega una lista de prompts (uno por bloque), se eligen modelo, formato y cantidad, y la herramienta genera todas las imágenes, las numera en orden y las descarga en una carpeta.

La idea del panel parte de una extensión comercial para Google Flow que el usuario probó y le gustó (capturas de pantalla de su interfaz). Aquí se replica **la funcionalidad y la distribución general del panel**, con nombre, código y estilo visual propios. No se copia código ni marca de nadie.

### Lo que la hace distinta: respaldo automático entre generadores

El usuario quiere algo parecido a **OmniRoute** (un gateway local que prueba proveedores en orden y pasa al siguiente cuando uno agota su cuota). Aquí: una **cadena de generadores** ordenada. Si un generador se queda sin créditos o cuota, la cola pasa sola al siguiente y continúa hasta terminar el lote.

Generadores previstos (cada uno es un "proveedor"):
1. **Mock** (simulado, para probar el respaldo sin gastar nada).
2. **OmniRoute** (local, endpoint `/v1/images/generations` compatible con OpenAI).
3. **Gemini API** (opcional, de pago).
4. **Cloudflare Workers AI** (opcional, cuota diaria gratuita).
5. **Google Flow** (Fase 2): automatiza la pestaña de Flow del usuario, con sus créditos.

### Qué NO es
- No tiene backend propio ni dominio.
- No usa ningún LLM para su lógica.
- No promete que todas las imágenes tengan el mismo estilo: cada generador dibuja distinto (ver sección 9).

## 2. Fases

1. **Fase 1 — Web local** (React + Vite, ancho de panel lateral, unos 420 px): interfaz completa, orquestador con respaldo, proveedores por API (mock y OmniRoute; Gemini y Cloudflare opcionales). Es robusta y se puede probar de verdad.
2. **Fase 2 — Adaptador de Flow:** controla la pestaña de Google Flow. Es la parte frágil (se rompe si Google cambia la página) y su uso puede ser zona gris respecto a los términos de Flow. Se hace al final y de forma aislada.
3. **Fase 3 — Extensión de Chrome (Manifest V3)** con panel lateral (`chrome.sidePanel`) y descargas con `chrome.downloads`.

**Salida del programa:** una carpeta por lote con imágenes numeradas y un `manifest.json` que servirá más adelante a un ensamblador de video (lee las imágenes en orden).

## 3. Stack y decisiones

- React 18 + Vite, **JavaScript (JSX)**, sin TypeScript.
- **CSS Modules** (`Nombre.module.css`). Variables del tema en un único archivo global.
- **Vitest** para dominio y orquestador.
- Persistencia en el navegador: **IndexedDB** (con `idb-keyval` o un wrapper propio) para imágenes, biblioteca y lotes; `localStorage` solo para ajustes pequeños, siempre a través de `servicios/almacenamiento.js`.
- Alias `@` hacia `src`.
- **Sin CDN** (requisito de Manifest V3).
- Para evitar problemas de CORS en la Fase 1, el servidor de desarrollo de Vite define proxys: `/proxy/omniroute` hacia `http://localhost:20128` (y los demás que hagan falta). En la Fase 3 se reemplazan por `host_permissions`.
- Idioma de la interfaz y nombres de componentes, archivos y variables: **español**.
- Diseño pensado para un ancho de **380 a 480 px** (panel lateral), con una sola columna con scroll.

## 4. Convención de carpetas (obligatoria)

Cada componente en su propia carpeta:

```
NombreComponente/
├── NombreComponente.jsx
├── NombreComponente.module.css
└── components/            ← solo si tiene hijos que ÚNICAMENTE él usa
    └── Hijo/ ...
```

Reglas:
- Si lo usan **dos o más** padres, sube a `src/components/compartidos/`.
- No crear carpetas `components/` vacías.
- Componentes de presentación: reciben datos por props. **Nada de `fetch`, IndexedDB ni lógica del orquestador dentro del JSX**; eso vive en `servicios/` y llega por hooks.

### Mapa de componentes

```
src/
├── main.jsx, App.jsx
├── config/app.js
├── estilos/ (reset.css, tema.css)
├── dominio/            (puro, con tests)
│   parsearPrompts.js, plantillaNombres.js, modelosLogicos.js, relacionesAspecto.js,
│   errores.js, estados.js
├── servicios/
│   ├── almacenamiento.js, persistencia.js (IndexedDB), uso.js (cuotas locales)
│   ├── descargas/ (index.js, descargaCarpeta.js, descargaZip.js, descargaExtension.js)
│   ├── orquestador/ (orquestador.js, cadena.js, ritmo.js, reintentos.js)
│   └── proveedores/ (contrato.js, mock.js, omniroute.js, gemini.js, cloudflare.js, flow/)
├── hooks/ (useLote, useCola, useAjustes, useBiblioteca, useUso, useHistorial)
└── components/
    ├── compartidos/
    │   ContenedorSeccion, BotonIcono, ChipsOpcion, Etiqueta, Insignia, BarraProgreso,
    │   ZonaSoltar, ModalBase, MensajeVacio, Miniatura, InterruptorSwitch, CampoNumero
    ├── PanelPrincipal/            (pestañas: Imágenes | Videos (deshabilitada) | Galería | Uso)
    │   └── components/
    │       EncabezadoApp/   (TituloApp, ChipVersion, BotonAyuda)
    │       BarraEstado/     (ChipEstado, BotonAjustes)
    │       SeccionReferencias/   components/ SlotReferencia, BibliotecaReferencias
    │       SeccionModelo/
    │       SeccionRelacionAspecto/
    │       SeccionImagenesPorPrompt/
    │       SeccionCalidad/
    │       SeccionReferenciasPorPrompt/   components/ ModalReferenciasPorPrompt
    │       SeccionVelocidad/
    │       SeccionPrompts/       components/ PestanasEntrada, EntradaTexto, EntradaArchivo,
    │                                         BotonGuiaPrompts, ModalGuiaPrompts
    │       SeccionCola/          components/ EncabezadoCola, PestanasCola, ItemCola,
    │                                         PanelHistorial
    │       BarraEjecucion/       (botones Iniciar y Detener, resumen del proveedor activo)
    ├── PanelGaleria/
    ├── PanelUso/                  components/ TarjetaProveedorUso
    └── PanelAjustes/
        └── components/ SeccionCarpetaDescarga, SeccionNombres, SeccionCadenaProveedores
                        (ListaProveedoresOrdenable, FormularioProveedor), SeccionRespaldo,
                        SeccionEstilo, SeccionAvanzado
```

## 5. Diseño visual

Tema **oscuro**, letras claras, acentos de color de estado. Variables en `estilos/tema.css`:

```
--fondo: #0e1014;  --superficie: #171a21;  --superficie-2: #1f232c;  --borde: #2a303c;
--texto: #f1f4f9;  --texto-suave: #98a2b5;
--verde: #3ddc84;  --amarillo: #ffd23f;    --naranja: #ff8a3d;       --rojo: #ff5468;
--azul: #5aa8ff;   --acento: #ffffff;
```

- Distribución del panel de arriba abajo, como en la referencia: encabezado, barra de estado, referencias, modelo, relación de aspecto, imágenes por prompt, calidad, referencias por prompt, velocidad, prompts, cola, y una **barra inferior fija** con Iniciar y Detener.
- Botones de opciones tipo "chip" con el seleccionado en blanco con texto oscuro.
- Estados de escena: pendiente (gris), generando (azul), hecho (verde), fallido (rojo), rechazado (naranja), esperando cuota (amarillo).

## 6. Opciones del panel (textos de la interfaz)

- **Encabezado:** nombre de la app (constante en `config/app.js`), subtítulo "Generación de imágenes por lote", chip de versión, botón de ayuda.
- **Pestañas:** "Imágenes" | "Videos" (deshabilitada, "Próximamente") | "Galería" | "Uso".
- **Barra de estado:** chip con "Listo · Proveedor activo: {nombre}" (o "Sin proveedores activos" / "Esperando cuota") y botón de ajustes (engranaje).
- **Imágenes de referencia:** tres bloques, cada uno con su zona para soltar o hacer clic y un botón "Biblioteca":
  - **Sujeto** — "quién / qué (hasta 100)"
  - **Escena** — "dónde ocurre (hasta 100)"
  - **Estilo** — "estilo visual / ambiente (hasta 100)"
  Se aplican a todos los prompts del lote (si el proveedor lo permite).
- **Modelo:** botones "Nano Banana Pro", "Nano Banana 2.1", "Nano Banana Lite" (modelos lógicos; cada proveedor los mapea a su propio modelo).
- **Relación de aspecto:** 16:9 (por defecto), 4:3, 1:1, 3:4, 9:16.
- **Imágenes por prompt:** ×1 (por defecto), ×2, ×3, ×4.
- **Calidad de imagen:** "Estándar" o "Ampliación 2K". Nota: "La ampliación 2K usa un paso extra con su propia cuota diaria y vuelve a Estándar si no está disponible."
- **"Una imagen distinta para cada prompt…":** abre un modal para dar referencias propias a prompts concretos (hasta 100). Reemplazan a las globales.
- **Velocidad de generación:** "Lenta" (una tarea a la vez), "Equilibrada" (2 en paralelo), "Rápida" (4 en paralelo, por defecto) y "Personalizada" (un intervalo de espera entre tareas, en segundos).
- **Prompts:** contador "{n} prompts cargados", botón "Guía de prompts", pestañas "Subir archivo" y "Pegar texto", ayuda "Separa cada prompt con una línea en blanco." y botón "Cargar prompts".
- **Cola:** título, botón de historial (reloj), botón "Limpiar", contador "{hechas} / {total}", pestañas de cola (por defecto "Principal"). Cada ítem: número, texto del prompt, estado (por ejemplo "Hecho — 1/1"), miniaturas, insignia del proveedor que la generó, botón de reintentar (⟳), editar (✎) y quitar.
- **Barra inferior:** "Iniciar" y "Detener".

## 7. Modelo de dominio

```
Escena   { id, numero, texto, nombre?, refsNombradas[], refsPropias[], estado, intentos,
           resultados: [{ proveedorId, modeloId, blobKey, nombreArchivo, creadoEn }], error? }
Lote     { id, creadoEn, config, escenas[], estado }           // estado: borrador|ejecutando|pausado|esperando-cuota|terminado
ConfigLote { modelo, relacionAspecto, imagenesPorPrompt, calidad, velocidad, intervaloSeg,
             refsGlobales: { sujeto[], escena[], estilo[] }, prefijoEstilo }
Referencia { id, nombre, categoria: "sujeto"|"escena"|"estilo", blobKey, miniatura }
ProveedorConfig { id, tipo, nombre, activo, orden, baseUrl?, apiKey?, mapaModelos, costoPorImagen? }
EstadoProveedor { agotadoHasta?, usadasHoy, fecha, ultimoError? }
```

## 8. Contrato de proveedor y errores

```
Proveedor {
  id, nombre,
  capacidades: { referencias, ampliacion2k, maxImagenesPorLlamada, relaciones[] },
  generar(peticion, { signal }) -> { imagenes: [{ blob, mime }], meta }
}
// peticion = { prompt, modeloLogico, relacionAspecto, cantidad, calidad,
//              referencias: { sujeto[], escena[], estilo[], nombradas[] } }
```

Errores tipados (en `dominio/errores.js`), con un clasificador por proveedor:
- `ErrorCuotaAgotada { reiniciaEn? }` — se acabó el saldo o la cuota diaria.
- `ErrorLimiteRitmo { reintentarEnMs }` — demasiadas peticiones por minuto (HTTP 429 sin agotamiento).
- `ErrorTemporal` — red o 5xx.
- `ErrorContenidoRechazado` — el prompt fue bloqueado por filtros de seguridad.
- `ErrorAutenticacion` — key inválida o sesión caducada (401/403).
- `ErrorConfiguracion` — falta un dato del proveedor.

## 9. Reglas del orquestador (corazón del proyecto)

- La cola se ejecuta con concurrencia según la velocidad: Lenta 1, Equilibrada 2, Rápida 4, Personalizada 1 con intervalo.
- Para cada escena se recorre la **cadena activa en orden**, saltando los proveedores cuyo `agotadoHasta` sea futuro.
- `ErrorCuotaAgotada`: marca al proveedor como agotado (hasta `reiniciaEn` o, si no se conoce, hasta la próxima medianoche local), lo registra y **pasa al siguiente sin consumir un intento de la escena**.
- `ErrorLimiteRitmo`: reduce la concurrencia a la mitad (mínimo 1), espera, reintenta con el mismo proveedor (hasta 3 veces) y luego pasa al siguiente. Recupera la concurrencia tras 10 éxitos seguidos.
- `ErrorTemporal`: reintentos con espera creciente (2, 4 y 8 segundos), luego pasa al siguiente.
- `ErrorContenidoRechazado`: la escena queda "rechazada" y no se prueba en otros proveedores, salvo que el ajuste "Probar otros proveedores si se rechaza un prompt" esté activo.
- `ErrorAutenticacion` o `ErrorConfiguracion`: desactiva ese proveedor en la sesión, avisa con un mensaje claro y pasa al siguiente.
- **Modo de respaldo** (en Ajustes):
  1. **Automático** (por defecto): lo descrito arriba.
  2. **Pausar y esperar:** nunca cambia de proveedor. Si se agota, deja la cola en "Esperando cuota" y la reanuda al reiniciarse la cuota.
  3. **Mismo proveedor para todo el lote:** el primero que genera con éxito queda fijado; si se agota, pausa.
  **Motivo:** cada generador dibuja distinto. Mezclarlos en un mismo video puede cambiar el aspecto del personaje a mitad del video. Para mantener el estilo: prefijo de estilo idéntico en todos los prompts (`prefijoEstilo`), referencias de personaje donde el proveedor las permita, y avisar con una insignia cuando una escena se generó con un proveedor distinto al de la primera.
- Si todos los proveedores están agotados: el lote pasa a "esperando-cuota", se muestra cuándo se reinicia el primero y se reanuda solo con un temporizador (o manualmente).
- **Detener:** cancela con `AbortController` y deja las escenas sin terminar como "pendiente".
- **Persistencia:** el lote y las imágenes se guardan para poder reanudar tras recargar.
- **Numeración estable:** `numero` es la posición de la escena en el lote (desde 1) y no cambia aunque otra falle.
- Cada resultado guarda de qué proveedor y modelo salió.

## 10. Sintaxis de los prompts

- Bloques separados por una **línea en blanco**. Un bloque = una escena.
- `#nombre` en el bloque: da nombre al resultado (para reutilizarlo y para el nombre del archivo).
- `@nombre` en el bloque: usa como referencia una imagen de la biblioteca o un resultado nombrado antes. Las escenas con `@nombre` esperan a que exista `#nombre`.
- Las líneas que empiezan con `//` son comentarios y se ignoran.
- El `prefijoEstilo` global se antepone a cada prompt al enviarlo (no se muestra en la cola).
- Los archivos `.txt` siguen el mismo formato.

## 11. Descargas y nombres de archivo

- Plantilla por defecto: `{n:3}` si hay 1 imagen por prompt (`001.png`) y `{n:3}-{i}` si hay varias (`001-1.png`, `001-2.png`).
- Variables: `{n}`, `{i}`, `{nombre}`, `{proveedor}`, `{modelo}`. Solo letras, dígitos, espacios y `. _ -`.
- Una carpeta por lote: `lote-AAAAMMDD-HHmm/`, con un `manifest.json` que lista, por escena: número, prompt, nombre, proveedor, modelo, archivos y hora.
- Fase 1: File System Access API (`showDirectoryPicker`) para escribir en una carpeta elegida, con alternativa de ZIP. Fase 3: `chrome.downloads`.

## 12. Uso y cuotas locales

- La app lleva contadores por proveedor y por día en `servicios/uso.js` (imágenes generadas hoy, última hora de reinicio, último error), aunque el proveedor no informe su saldo.
- Si el proveedor tiene `costoPorImagen`, se muestra el costo estimado del lote antes de empezar.

## 13. Reglas para Claude Code

1. **Una tarea por vez.** Antes de escribir código en cada prompt, devuelve un plan corto (archivos que vas a crear o tocar).
2. Tras cada tarea, `npm run build` y las pruebas deben pasar. Un commit de Git por tarea.
3. Respeta la convención de carpetas de la sección 4.
4. **Nunca** escribas API keys en el código ni las subas al repositorio. `.env` va en `.gitignore`.
5. No adivines cómo responde un proveedor: si no conoces su respuesta real, implementa de forma tolerante (por ejemplo `b64_json` o `url`) y dime qué debo probar.
6. **Adaptador de Flow:** nunca inventes selectores de la página. Pide primero la información del DOM (ver el prompt correspondiente).
7. Lo marcado como **"diseño propio"** no se vio en la referencia: impleméntalo con criterio sencillo y déjalo fácil de cambiar.
8. Para probar el respaldo sin gastar dinero, usa siempre el proveedor Mock con cuotas simuladas.
