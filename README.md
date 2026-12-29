# Gestor de archivos

Aplicación portable para Windows que reúne once herramientas para ordenar, renombrar, comprimir y limpiar archivos y carpetas.

- **Sin instalación:** es un único archivo `.exe`.
- **Vista previa:** en las herramientas que trabajan con carpetas, el botón del ojo muestra el resultado antes de aplicarlo.
- **Sin sobrescribir:** si ya existe un archivo con el mismo nombre, se añade un sufijo como `(1)`.

## Descargar

1. Entra en [Releases](https://github.com/Xaival/Gestor-de-archivos/releases).
2. Descarga el archivo `.exe` de la versión más reciente.
3. Ábrelo. No hace falta instalar nada más.

Necesita WebView2, que ya viene incluido en Windows 11 y en la mayoría de equipos con Windows 10. Como el programa no tiene firma digital, Windows puede avisar de que el editor es desconocido.

Cuando haya una versión nueva, el propio gestor mostrará **Actualizar** al final del menú.

## Herramientas

| Herramienta | Para qué sirve |
|---|---|
| [Ordenar](#ordenar) | Organiza los archivos en carpetas por inicial, fecha o tipo |
| [Creación de carpetas](#creación-de-carpetas) | Crea muchas carpetas numeradas de una vez |
| [Mapeo](#mapeo) | Guarda el árbol de una carpeta en un archivo de texto |
| [Eliminación selectiva](#eliminación-selectiva) | Retira archivos según su tipo |
| [Archivos temporales](#archivos-temporales) | Vacía la carpeta de temporales, a mano o en cada inicio |
| [Abductor](#abductor) | Saca los archivos de las subcarpetas o de los ZIP |
| [Comprimidos](#comprimidos) | Crea un ZIP o 7Z por cada subcarpeta |
| [Renombrado](#renombrado) | Cambia el nombre de muchos archivos y carpetas a la vez |
| [Programar apagado](#programar-apagado) | Apaga el equipo tras un tiempo o a una hora |
| [Host Block](#host-block) | Bloquea dominios no deseados en todo el equipo |
| [Comprimir vídeo](#comprimir-vídeo) | Reduce el tamaño de tus vídeos |

### Ordenar

Organiza los archivos en carpetas por inicial, fecha o tipo. También puede incluir los archivos de las subcarpetas y componer el nombre final con título, fecha, numeración o texto.

<!-- Captura 1 -->
<img width="800" alt="Herramienta Ordenar" src="https://github.com/user-attachments/assets/0f2137f7-33cb-45e9-8b04-a11a39975dc1" />

### Creación de carpetas

Crea un grupo de carpetas con números o letras. Puedes elegir dónde empieza y termina la numeración, rellenar con ceros y añadir un texto delante o detrás.

<!-- Captura 2 -->
<img width="800" alt="Herramienta Creación de carpetas" src="https://github.com/user-attachments/assets/6ec93cc1-b748-4c8f-85da-9b7fa0332a73" />

### Mapeo

Recorre una carpeta, muestra su árbol de archivos y lo guarda en un archivo de texto. Los filtros permiten elegir qué aparece.

<!-- Captura 3 -->
<img width="800" alt="Herramienta Mapeo" src="https://github.com/user-attachments/assets/900897e4-aa5a-4648-af4b-be85e135959a" />

### Eliminación selectiva

Retira los archivos del tipo que elijas, solo en la carpeta o también en sus subcarpetas. Pide confirmación y no los borra del todo: los guarda en `.Gestor-recuperacion`, dentro de la misma carpeta, por si quieres recuperarlos. Por eso no libera espacio hasta que borres esa carpeta.

<!-- Captura 4 -->
<img width="800" alt="Herramienta Eliminación selectiva" src="https://github.com/user-attachments/assets/0f5b017f-6854-444a-9d72-c6cea77849ad" />

### Archivos temporales

Vacía la carpeta de temporales de tu usuario, ahora mismo o cada vez que inicies sesión. Se salta los archivos en uso y conserva la carpeta principal. La limpieza automática queda como una tarea de Windows, así que sigue funcionando aunque muevas o borres el programa. Para quitarla, desactívala antes desde el gestor.

> [!WARNING]
> Esta limpieza es definitiva. Cierra antes tus programas y termina las instalaciones que tengas a medias.

<!-- Captura 5 -->
<img width="800" alt="Herramienta Archivos temporales" src="https://github.com/user-attachments/assets/a654e513-3cf5-4c15-b083-af1128040be8" />

### Abductor

Lleva a la carpeta principal los archivos repartidos en subcarpetas, hasta la profundidad que indiques. También puede extraer el contenido de archivos ZIP sin contraseña.

<!-- Captura 6 -->
<img width="800" alt="Herramienta Abductor" src="https://github.com/user-attachments/assets/2a49fed9-ef22-4eb8-b3e0-a80d21a08989" />

### Comprimidos

Crea un ZIP o 7Z por cada subcarpeta. Puedes mantener las carpetas originales o retirarlas a `.Gestor-recuperacion` una vez comprobado cada archivo comprimido.

<!-- Capturas 7 y 8 -->
<img width="800" alt="Herramienta Comprimidos" src="https://github.com/user-attachments/assets/f352bc3a-a5d3-4e5f-bc26-f00f167cd8f1" />
<img width="800" alt="Más opciones de Comprimidos" src="https://github.com/user-attachments/assets/63de41d6-e2f3-4287-bd83-774432fa5f0e" />

### Renombrado

Renombra archivos y carpetas en grupo, también dentro de subcarpetas. Permite reemplazar texto, quedarse con una parte del nombre y componer uno nuevo.

<!-- Capturas 9 y 10 -->
<img width="800" alt="Herramienta Renombrado" src="https://github.com/user-attachments/assets/6a33df48-b5d6-40cf-ae5f-f8f13f267beb" />
<img width="800" alt="Más opciones de Renombrado" src="https://github.com/user-attachments/assets/c122e894-9e27-4437-bc7d-aa54d75f447b" />

### Programar apagado

Apaga el equipo cuando pase el tiempo que indiques o a una hora concreta. Mantén el gestor abierto: si lo cierras, el apagado se cancela.

<!-- Captura 11 -->
<img width="800" alt="Herramienta Programar apagado" src="https://github.com/user-attachments/assets/e0684f41-ae23-4162-8bf3-a61c3a87d525" />

### Host Block

Bloquea una lista de dominios no deseados mediante el archivo `hosts` de Windows. **Actualizar** bloquea los dominios en el momento y deja una tarea de Windows que renueva la lista cada vez que inicias sesión. **Desactivar** quita los dominios y la tarea. Se guarda un respaldo de tus líneas originales y Windows pedirá permiso de administrador una vez mientras el gestor siga abierto.

La tarea usa una copia del programa guardada en `Archivos de programa\GestorArchivos`, así que sigue funcionando aunque muevas o borres el original. Desactívala desde el gestor antes de borrarlo. Al cambiar de versión, pulsa **Actualizar** para renovar también esa copia.

<!-- Captura 12 -->
<img width="800" alt="Herramienta Host Block" src="https://github.com/user-attachments/assets/7ecc865c-589e-4371-b075-235bc91e54a9" />

### Comprimir vídeo

Reduce el tamaño de un vídeo o de todos los de una carpeta, en MP4, MKV o WebM, y permite cambiar la resolución. Crea una copia terminada en `_comprimido` y conserva el original. En MP4 y MKV aprovecha la tarjeta gráfica NVIDIA si es compatible.

<!-- Capturas 13 y 14 -->
<img width="800" alt="Herramienta Comprimir vídeo" src="https://github.com/user-attachments/assets/7692cabb-1a98-441f-b34a-1390f9e083ab" />
<img width="800" alt="Más opciones de Comprimir vídeo" src="https://github.com/user-attachments/assets/ceaa2d0b-1189-4139-8fdc-30d6c21a5793" />

## Antes de empezar

- Revisa la vista previa antes de aplicar los cambios: no hay un botón para deshacer.
- Si detienes una operación, los cambios ya hechos se mantienen.
- Las carpetas del sistema están protegidas y no se pueden modificar.

## Compilar

1. Instala [Go](https://go.dev/dl/) 1.27.4 o posterior.
2. Descarga `GestorArchivos-codigo.zip` desde [Releases](https://github.com/Xaival/Gestor-de-archivos/releases) y descomprímelo.
3. En Windows, ejecuta `compilar-windows.bat`: comprueba el código y genera `GestorArchivos.exe` en esa misma carpeta.

El código también incluye una versión para Linux, `compilar-linux.sh`, que todavía no se ha probado en marcha.

## Licencias

El gestor incluye [FFmpeg](https://ffmpeg.org), con licencia GPL versión 3, para comprimir vídeo. Su código fuente y los avisos de las demás bibliotecas están en [AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).
