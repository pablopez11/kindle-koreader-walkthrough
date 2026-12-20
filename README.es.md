# KOReader en Kindle Paperwhite de 7.ª generación

[English](README.md)

Walkthrough de mi personalización de un Kindle Paperwhite 7.ª generación (PW3) en diciembre de 2026: jailbreak mediante LanguageBreak, instalación de KOReader y configuración del ecosistema de lectura sincronizada.

No es un jailbreak propio; es documentación de instalación e integración de herramientas de terceros. No redistribuyo sus binarios ni datos del dispositivo.

## Resultado

- Jailbreak LanguageBreak e instalación del hotfix.
- Comprobación del estado del bloqueo de actualizaciones OTA.
- Arranque de KOReader tras resolver un error.
- Inicio de sesión en el servicio de sincronización de progreso tras problemas de conexión y autenticación.
- Los metadatos seguían presentando diferencias entre lectores.

## Walkthrough

### 1. Compatibilidad y copia de seguridad

Identifica modelo exacto y firmware. En mi caso no conservé el número exacto de firmware; no presupongas que cualquier PW3 es compatible. LanguageBreak se limita a versiones elegibles hasta 5.16.2.1.1. Puede borrar el contenido o dejar inutilizable el dispositivo si se aplica mal. Guarda libros, notas y configuración, carga el Kindle y lee las instrucciones completas antes de modificarlo.

### 2. Jailbreak

Revisa [Kindle Modding](https://kindlemodding.org/) y sigue las instrucciones de [LanguageBreak](https://github.com/notmarek/LanguageBreak) para tu firmware. Mi instalación pasó por modo demo y selección de idioma. No mezcles métodos ni paquetes. Si el dispositivo muestra una pantalla diferente a la prevista, detente y consulta la documentación original.

### 3. Hotfix, paquetes y OTA

Aplica el hotfix correspondiente y los pasos post-jailbreak. Los paquetes instalables por MRPI deben ponerse en `mrpackages/` cuando su documentación lo indique; no confundas un hotfix con un paquete de ese instalador. En mi caso, un paquete no se reconocía por estar en la raíz USB.

Comprueba el estado de la protección OTA según la guía de tu dispositivo antes de conectarlo. En mi comprobación, los ejecutables originales de actualización no aparecían y sí sus copias de seguridad. No es una garantía universal; bloquear OTA también retrasa correcciones de seguridad.

### 4. KOReader

Consulta la [guía de instalación en Kindle](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices), elige la variante de archivo correcta en [releases](https://github.com/koreader/koreader/releases) y usa el método de lanzador legado que corresponda a LanguageBreak. Para firmwares antiguos del PW3, usa la variante Kindle/PW2 que indique la tabla oficial. Extrae `koreader/` y `extensions/` a la raíz USB, completa la instalación del lanzador compatible, expulsa la unidad con seguridad y abre KOReader. Prueba con un EPUB sin DRM.

### 5. Sincronización

Abre un libro, localiza el plugin Progress Sync e inicia sesión en el mismo servicio y cuenta que en los otros lectores. En mi ecosistema, cambiar la identificación del libro de binario a nombre de archivo había solucionado la coincidencia entre dispositivos. Usa nombres idénticos y únicos; el modo por binario suele ser mejor si todos tienen exactamente el mismo fichero.

Avanza varias páginas en un dispositivo, sincroniza y confirma la posición en el otro. WebDAV aloja los ebooks; KOSync sincroniza el progreso independientemente.

### 6. Personalización

Explora la vista de cuadrícula y portada del gestor de archivos y el fondo de suspensión con portada del libro. Las opciones dependen de la versión; no las doy por verificadas en todos los dispositivos.

## Incidencias

| Incidencia | Diagnóstico |
|---|---|
| Paquete no reconocido | Revisa tipo de paquete y ubicación según la guía. |
| Código de salida 127 | Comprueba versión del binario, estructura y lanzador; la causa concreta no se registró. |
| HTTP 522 | Comprueba conexión y disponibilidad del servicio. |
| Unauthorized | Revisa credenciales y endpoint de sincronización. |
| Metadatos distintos | Comprueba archivos, nombres, versión y extracción de metadatos. |

[Checklist de comprobación (EN/ES)](docs/verification.md)

## Competencias

Compatibilidad de firmware, instalación de software en dispositivos de tinta electrónica, diagnóstico de fallos, sincronización entre dispositivos y documentación técnica.
