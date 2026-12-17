# UR-MX — Asistente para solicitudes de actualización en Waze Map Editor

**UR-MX** ayuda a los editores de Waze a gestionar solicitudes de actualización del mapa (UR) mediante respuestas rápidas, mensajes iniciales, plantillas y etapas de seguimiento configurables.

**Autor:** Jorge Orlando — GWM_  
**Licencia:** MIT

## Funciones principales

- **Interfaz en español e inglés:** detección del idioma de WME o selección manual.
- **Respuestas rápidas personalizadas:** títulos, iconos, emojis, imágenes y colores; presentación como menú, botones o iconos compactos.
- **Acciones después de enviar:** mantener/reabrir, marcar Resuelto o No identificado; conservar, activar o quitar la estrella.
- **Mensajes iniciales por tipo de reporte:** reglas configurables por código o palabras clave. Incluye códigos como `SCHOOL_ZONE`, `SPEED_BUMP`, `TOLL_BOOTH`, `MISSING_TRAFFIC_LIGHT` y `MISSING_STATIC_SPEED_CAMERA`.
- **Plantillas de seguimiento:** mensaje inicial, días, etapas manuales o automáticas y estado posterior.
- **Descripciones vacías:** usar la plantilla activa, una plantilla alternativa u omitir estos reportes.
- **Usuarios y bloqueos:** excepciones por nombre de usuario para permitir, omitir o aplicar una acción configurada.
- **País y área:** selección de países, área visible o geometría personalizada, con zona horaria configurable.
- **Procesamiento por lotes:** página actual o todas las páginas disponibles en el rastreador.
- **Navegación manual:** botones **UR anterior** y **UR siguiente** justo encima de Resuelto.
- **Modo simulación:** vista previa en el campo de comentarios sin publicar ni cambiar estados.
- **Traducción de comentarios:** idioma base, idioma del conductor o formato bilingüe.
- **Importación/exportación JSON** y registro de actividad reciente.

## Instalación y configuración inicial

1. Instala **Tampermonkey** en tu navegador.
2. Instala UR-MX y recarga [Waze Map Editor](https://www.waze.com/editor).
3. Abre la pestaña **UR-MX** del panel lateral.
4. En **País y área**, revisa el alcance, la zona horaria y el idioma base de tus textos.
5. Configura los mensajes iniciales, respuestas rápidas y plantillas que utilice tu comunidad.
6. Revisa las acciones después de enviar y la política para UR con estrella.
7. Haz una primera prueba con **Modo simulación** antes de habilitar publicaciones.

La configuración de cada editor determina qué se envía y cuándo. Las palabras clave, textos, enlaces y plazos deben revisarse para la comunidad donde se utilizará el script.

## Idioma de la interfaz y de los mensajes

En **Automatización → Idioma de la interfaz** puedes elegir **Automático**, **Español** o **English**.

Automático utiliza el idioma de WME. Reconoce variantes como `es-MX`, `es-419`, `es-ES`, `en-US` y `en-GB`; los idiomas sin traducción propia usan inglés.

**Cambiar el idioma de interfaz no traduce ni sobrescribe tus mensajes, títulos, nombres de plantillas o palabras clave.** Los mensajes predeterminados están en español y son editables. El idioma base de redacción y el idioma del conductor se gestionan por separado.

## Cómo funcionan las etapas

Puedes configurar, por ejemplo:

| Día desde el mensaje inicial | Acción de ejemplo |
| --- | --- |
| 0 | Solicitar la información que falte |
| 1 | Enviar un recordatorio |
| 3 | Enviar el mensaje final y marcar No identificado |

Este flujo es solo un ejemplo: puedes ajustar los días, textos, modos y estados.

Los plazos se calculan por **días calendario en la zona horaria configurada**. El día cambia a las 00:00 locales; no es necesario esperar periodos completos de 24 horas. Las etapas se ejecutan cuando el script procesa las UR: no son una tarea en segundo plano que funcione con WME cerrado.

El script revisa la conversación antes de actuar. Puede omitir una UR si el conductor respondió, la descripción aporta información útil, la autoría no se puede verificar o una regla de usuario/estrella impide la acción. Los códigos con reglas específicas activas tienen su propio tratamiento.

Los mensajes reconocidos de otros editores, incluidos **Map_Team** y **MapRaidMX**, pueden servir como inicio del seguimiento. Una etapa manual requiere intervención del editor. Si el cierre final ya venció, puede tener prioridad sobre recordatorios omitidos.

## Navegar entre reportes

Los botones **◀ UR anterior** y **UR siguiente ▶** aparecen justo encima de **Resuelto**. Siguen el orden del rastreador y pueden pasar a la página contigua cuando corresponde.

- No envían comentarios, cambian estados ni guardan ediciones.
- Si tienes un borrador, piden confirmación antes de cambiar de UR.
- Se bloquean durante envíos, automatización, lotes u otra navegación.
- Se desactivan al alcanzar el límite disponible o si no se identifica una tarjeta seleccionada.
- La fila nativa inferior que solo ofrece Siguiente se oculta mientras está disponible la nueva navegación.

**Las UR abiertas con estos botones quedan para revisión manual en esa apertura.** No se dispara la automatización de «al abrir UR» ni la recuperación automática de estados. Puedes responder manualmente, utilizar respuestas rápidas o iniciar un procesamiento explícito. Abrir otra UR desde el rastreador devuelve el comportamiento habitual.

## Publicación de comentarios y guardado

El script comprueba que el comentario se haya publicado antes de aplicar las acciones posteriores de estado o estrella.

Durante un lote puede marcar varias UR y continuar con las siguientes. **El guardado final es manual: revisa las ediciones pendientes y pulsa Guardar en WME al terminar.**

## Traducción y datos

La traducción de la interfaz está incluida en el archivo y no requiere un servicio externo.

La traducción de comentarios utiliza `translate.googleapis.com`: el texto solicitado se envía a ese servicio de Google. Puede devolver errores o límites como **HTTP 429**. Si falla una traducción necesaria, el borrador se conserva y no se publica automáticamente sin traducir.

La configuración, actividad y datos de recuperación se guardan localmente en el navegador. Los respaldos pueden contener mensajes y nombres de usuario configurados: revísalos antes de compartirlos.

Los límites geográficos incluidos son orientativos y no conceden permisos de edición ni determinan fronteras legales. Los permisos de WME siguen aplicándose.

## Compatibilidad y soporte

Diseñado para WME de producción y beta con Tampermonkey. Los cambios de WME pueden requerir actualizaciones. La validación automatizada usa SDK y DOM simulados y no sustituye las pruebas en una sesión real de WME.

Para reportar un problema en la sección de comentarios de este script, incluye:

- Versión de UR-MX, navegador y gestor de scripts.
- Acción realizada, resultado esperado y resultado obtenido.
- Actividad relacionada o captura sin datos personales.
- Configuración de ejemplo, si hace falta, eliminando información sensible.

UR-MX es una herramienta de apoyo para editores voluntarios. **No es un producto oficial de Waze** ni sustituye la revisión del reporte y las prácticas de cada comunidad.
