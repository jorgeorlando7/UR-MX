# Cómo rellenar Greasy Fork — UR-MX

Estos textos corresponden a UR-MX **2026.12.17.004**. Preparar la ficha no publica el script: el botón Publicar lo acciona el autor en Greasy Fork.

## Pendiente antes de subir el código

El archivo actual mide **5,301,607 bytes**, aproximadamente 5.30 MB. Greasy Fork limita los scripts a **2 MB** y no permite minimizar el código para encajar. La mayor parte del tamaño de UR-MX corresponde a la base geográfica incluida.

Antes de subirlo hay que separar esos datos del código y asignarles una URL pública estable. No se debe eliminar la función de países ni comprimir/ofuscar la lógica para eludir el límite. Subir un ZIP o pegar el mismo código en el editor no evita el límite.

Esta entrega contiene los textos de publicación; **no contiene una adaptación del código al límite de tamaño**. No requiere cambiar la versión solo por redactar la ficha. Si se modifica el código para separar los datos, deberá incrementarse y sincronizarse la versión antes de entregar el nuevo instalable.

## Campos del formulario

| Campo | Qué seleccionar o pegar |
| --- | --- |
| Tipo de script | **Script de usuario público**, si deseas que aparezca en las búsquedas. |
| Código / O súbelo | El userscript completo adaptado al límite, no los Markdown, el ZIP ni el archivo que solo contiene metadatos. Pendiente mientras mida más de 2 MB. |
| Información adicional | Marca **Markdown**. Abre UR-MX-GreasyFork-ES.md como texto y pega todo su contenido. |
| Información en otros idiomas | Pulsa **Añadir información adicional en otros idiomas**, selecciona inglés y pega UR-MX-GreasyFork-EN.md. |
| Imágenes | Opcionales. Puedes mostrar Automatización, Plantillas, Respuestas rápidas y la navegación encima de Resuelto. |
| Contenido para adultos | Déjalo desmarcado. |
| Idioma principal | Selecciona **Español**, coherente con @description y la primera explicación. |
| Publicar script | Úsalo cuando el código ya cumpla el límite y hayas revisado la vista previa. |

El nombre, descripción corta, autor, licencia, versión y páginas compatibles se leen del encabezado del código; no hace falta crear otra publicación para el inglés.

## Nombre y descripciones cortas

Nombre: **UR-MX**.

Descripción predeterminada actual:

> Respuestas rápidas, traducción y atención inicial de UR MapMate en Waze Map Editor.

Descripción localizada en español que ya incluye el código:

> Respuestas rápidas, mensajes iniciales y seguimientos configurables para solicitudes de Waze Map Editor.

Descripción localizada en inglés que ya incluye el código:

> Quick replies, initial messages and configurable follow-ups for Waze Map Editor update requests.

El archivo METADATOS-REFERENCIA.txt copia el encabezado actual para consulta. **No es un script instalable y no sustituye al código completo.** Mantén @namespace GWM_, @author Jorge Orlando y @license MIT.

## Idiomas: qué hace cada parte

- @name:es/@name:en y @description:es/@description:en: traducen el nombre y la descripción corta de la ficha.
- Información adicional por idioma: contiene la explicación extensa y las instrucciones.
- Automático/Español/English dentro de UR-MX: cambia la interfaz de WME.
- Idioma base/idioma del conductor: controla los comentarios y su traducción, independientemente de la ficha y la interfaz.

## Notas de versión

Usa UR-MX-Notas-version.md si Greasy Fork muestra un campo de resumen de cambios o si quieres añadir las novedades al final de la descripción. Para la primera publicación puedes conservar la numeración por fecha; no hace falta reiniciar en 0 o 1.

Las notas distinguen las pruebas de esta revisión de las baterías anteriores: la versión 004 tiene sintaxis validada y **51 pruebas focalizadas simuladas** aprobadas. No se debe presentar como probada integralmente en WME real.

## Imágenes y vista previa

Usa capturas de tu instalación real, preferiblemente sin conversaciones o nombres de otros usuarios. Si utilizas el formulario de la captura aportada, permite hasta cinco imágenes de hasta 1 MB cada una; respeta siempre los límites que muestre tu formulario al subirlas.

En la vista previa comprueba que se vean las tablas y listas y que el enlace a WME funcione. Los Markdown no dependen de imágenes, HTML ni enlaces de descarga alternativos.

## Soporte

La descripción dirige los problemas a los comentarios de la ficha. No se ha inventado un correo, repositorio ni @supportURL. Cuando tengas un canal público de soporte, podrás añadir su URL real en otra revisión.

## Referencias oficiales consultadas

- [Reglas de código y límite de tamaño](https://greasyfork.org/es/help/code-rules).
- [Claves de metadatos](https://greasyfork.org/es/help/meta-keys).
- [Política de código externo](https://greasyfork.org/es/help/external-scripts).
