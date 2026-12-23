# NuAnda Nexus

**Cliente SFTP para gestionar webs.** NuAnda Nexus es un cliente SFTP, FTPS y FTP para Windows y Mac, hecho para quien lleva muchas webs a la vez. Clientes, sitios y servidores están en una sola ventana. Antes de sustituir un archivo guarda una copia, así que si una publicación sale mal puedes volver a la versión anterior.

[Página del programa y prueba gratis de 3 días](https://nuanda.es/software/nuanda-nexus/) · En catalán: [README.ca.md](README.ca.md) · En italiano: [README.it.md](README.it.md)

> En este repositorio está la documentación de NuAnda Nexus: qué hace, preguntas frecuentes y avisos de errores. Aquí no se descarga el programa.

![NuAnda Nexus](https://nuanda.es/img/nuanda-nexus-portada.webp)

## Qué es un cliente SFTP

Un cliente SFTP es el programa que conecta tu ordenador con el servidor donde está tu web. Con él ves las carpetas del servidor, subes archivos nuevos, descargas los que ya hay y cambias sus permisos.

Casi todos los clientes SFTP hacen bien esa parte. Lo difícil empieza cuando llevas veinte o treinta webs: encontrar la conexión correcta, no confundir la copia de pruebas con la web real y saber qué había en un archivo antes de cambiarlo. NuAnda Nexus nació para eso.

## Todos tus clientes y servidores en una ventana

A la izquierda tienes la lista de clientes. Dentro de cada uno, sus sitios y sus servidores, que puedes agrupar en carpetas: hoteles, restaurantes o lo que te sirva. Escribes unas letras en el buscador y llegas al sitio que buscas.

![Cliente SFTP NuAnda Nexus con la lista de clientes, los archivos del ordenador, los del servidor y las transferencias](https://nuanda.es/img/nuanda-nexus-paneles.webp)

Las etiquetas de color evitan muchos sustos. Una web marcada «En desarrollo» se distingue de un vistazo de la que está «En producción», y puedes crear las tuyas, por ejemplo «Renovar en marzo». Cada servidor se abre en su propia pestaña.

## SFTP, FTPS o FTP: qué conexión elegir

Depende de lo que ofrezca tu hosting. NuAnda Nexus trabaja con las tres:

- **SFTP**: va cifrado y es el que Nexus propone por defecto. La primera vez te muestra la huella del servidor, y si un día cambia, se detiene y te avisa. Puedes entrar con contraseña o con clave SSH.
- **FTPS**: es FTP con cifrado. Nexus comprueba el certificado del servidor.
- **FTP**: no cifra nada, ni la contraseña. Úsalo solo si tu hosting no ofrece otra cosa. Nexus te pide que lo autorices.

## Editar un archivo del servidor sin descargarlo

Para corregir un teléfono o una línea de código no hace falta abrir otro programa. Seleccionas el archivo, lo cambias en el panel de al lado y lo guardas con Ctrl+S (⌘S en Mac).

![Edición de un archivo PHP del servidor en NuAnda Nexus, con el botón Versiones anteriores](https://nuanda.es/img/nuanda-nexus-editor.webp)

Si otra persona ha modificado el mismo archivo mientras lo tenías abierto, Nexus lo detecta antes de guardar. Y cuando el trabajo es más largo, el botón «Abrir en Orbita» lo abre en NuAnda Orbita, nuestro editor web.

## Comparar versiones antes de volver atrás

Cuando algo deja de funcionar, lo primero es saber qué ha cambiado. NuAnda Nexus pone la versión guardada a la izquierda y la del servidor a la derecha, con las diferencias en color.

![Comparación en dos columnas de la versión guardada de un archivo y la del servidor en NuAnda Nexus](https://nuanda.es/img/nuanda-nexus-comparar.webp)

Desde ahí recuperas el archivo entero o solo el bloque que falla, y el resto de tus cambios se queda como está.

## Time Machine: deshacer una publicación completa

Las tres copias por archivo funcionan siempre. Time Machine va más allá y es opcional: está apagada hasta que la enciendes en un sitio.

![Time Machine de NuAnda Nexus con las publicaciones guardadas y los archivos que se pueden restaurar](https://nuanda.es/img/nuanda-nexus-time-machine.webp)

Desde ese momento guarda cada publicación que haces con Nexus: archivos subidos, modificados, borrados o movidos. Si subes siete archivos y la web se rompe, los devuelves todos a su estado anterior a la vez, o eliges solo algunos. También puedes exportar una copia en ZIP.

Time Machine guarda lo que cambias desde Nexus, no la web entera ni la base de datos. Para eso sigue haciendo falta una copia de seguridad completa, como la que incluye nuestro mantenimiento de páginas web.

## Una alternativa a FileZilla para quien lleva muchos sitios

Si ya usas FileZilla no tienes que volver a escribir tus conexiones: NuAnda Nexus importa los sitios guardados, también cuando están protegidos con contraseña maestra.

Las contraseñas pasan a un archivo cifrado en tu ordenador. Al crearlo puedes guardar aparte una clave de recuperación, por si cambias de equipo.

## Cómo subir archivos por SFTP paso a paso

1. **Crea el sitio.** Pulsa «Nuevo» y escribe el servidor, el usuario y la contraseña o la clave que te dio tu hosting.
2. **Comprueba la huella.** La primera vez que te conectas, Nexus te la muestra para que la confirmes.
3. **Busca la carpeta.** A la izquierda están tus archivos y a la derecha los del servidor.
4. **Arrastra los archivos** al panel del servidor. Si alguno ya existe, eliges si lo sustituyes, lo omites o te quedas con los dos.
5. **Mira la web.** Si algo no va bien, recupera la versión anterior.



## Qué hace

- **Dos paneles, ordenador y servidor.** Tus archivos a un lado y los del servidor al otro. Los pasas arrastrando o con las flechas, y puedes quedarte con un solo panel cuando quieras ver el archivo al lado.
- **Agenda de clientes y sitios.** Cada cliente con sus sitios y servidores, en carpetas y con colores. Las etiquetas dicen si una web está en producción o en desarrollo, y también puedes escribir las tuyas.
- **Edición con vista previa.** Abres un archivo del servidor, lo corriges y lo guardas con Ctrl+S (⌘S en Mac). Las imágenes se ven sin descargarlas a mano.
- **Comparación entre versiones.** La versión guardada y la del servidor, en dos columnas y con los cambios marcados. Puedes recuperar un solo bloque de código.
- **Tres copias de cada archivo.** Antes de sustituir un archivo, Nexus guarda la versión anterior en tu ordenador. Conserva las tres últimas.
- **Accesos cifrados.** Contraseñas y claves se guardan en un archivo cifrado dentro de tu ordenador, protegido por Windows o por el Llavero de macOS.

## Para quién es

Para agencias, desarrolladores y técnicos que cuidan webs de varios clientes y necesitan encontrar el servidor correcto a la primera. También para quien lleva una sola web y quiere poder deshacer un cambio.

## Sistemas

Windows, macOS

## Instalación

**Windows.** El instalador no lleva certificado de firma de código: si Windows SmartScreen lo detiene, pulsa «Más información» › «Ejecutar de todas formas».

**Mac.** El instalador no lleva certificado de Apple: si macOS lo bloquea la primera vez, haz clic con el botón derecho en el archivo y elige «Abrir».

Después abre el programa y ve a **Ajustes › Introducir código** para activar el código que recibes por correo.

## Preguntas frecuentes

**¿Qué diferencia hay entre SFTP y FTP?**  
El SFTP cifra la conexión, también la contraseña y los archivos. El FTP no cifra nada. Si tu hosting ofrece los dos, usa SFTP.

**¿Puedo importar mis sitios de FileZilla?**  
Sí. NuAnda Nexus importa los sitios guardados en FileZilla, incluso si usas contraseña maestra.

**¿Dónde se guardan mis contraseñas?**  
En tu ordenador, en un archivo cifrado que protege Windows o, en Mac, el Llavero. No se envían a NuAnda.

**¿Qué diferencia hay con NuAnda Orbita?**  
Orbita es un editor de páginas web con conexión al servidor. Nexus sirve para organizar muchos sitios, mover archivos y volver a una versión anterior. Se pueden usar juntos: desde Nexus abres un archivo en Orbita.

**¿Time Machine sustituye a la copia de seguridad?**  
No. Guarda los archivos que cambias desde Nexus, pero no la web completa ni la base de datos. Sigue necesitando una copia de seguridad aparte.

**¿Funciona en Mac?**  
Sí. Hay un instalador para Windows y otro para Mac con chip Apple (M1 o posterior) y macOS 13 o posterior.

**¿Qué hago si el Mac no abre el instalador?**  
El instalador para Mac no lleva certificado de Apple: se firma en tu propio Mac durante la instalación. La primera vez, haz doble clic en el archivo .pkg y cierra el aviso de macOS. Después ve a Ajustes del Sistema › Privacidad y seguridad, pulsa «Abrir igualmente» y confirma con la contraseña del Mac.

**¿En qué idiomas está el programa?**  
En español, catalán e italiano. Lo eliges al instalarlo y puedes cambiarlo después en los ajustes.

**¿Cuánto cuesta?**  
39,90 € al año, IVA no incluido. Antes puedes probarlo gratis durante 3 días, sin tarjeta.

## Novedades

**Versión actual: 0.7.4** (23/12/2026). Todas las versiones: [CHANGELOG.md](CHANGELOG.md).

### 0.7.4 · 23/12/2026

- Doble clic en el nombre del dominio para conectarte.
- Si la conexión falla, el motivo queda visible.
- Si empezaste con una agenda vacía, puedes recuperar los sitios de antes.

### 0.7.3 · 23/12/2026

- En Mac los sitios siguen accesibles también después de las actualizaciones.
- Si el Mac niega la clave, Nexus explica qué hacer y permite reintentarlo.

### 0.7.2 · 22/12/2026

- Puedes exportar un solo sitio, o solo los que elijas, en un archivo cifrado para abrirlo con NuAnda SFTP Bridge o con Nexus en otro ordenador.

## ¿Has encontrado un error o quieres una función?

Abre un aviso en [Issues](../../issues) indicando versión del programa, sistema y qué ha pasado. No pongas contraseñas ni datos de acceso.

---

© NuAnda SEO Consulting S.L. · [nuanda.es](https://nuanda.es)
