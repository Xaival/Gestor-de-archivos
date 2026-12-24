# Gestor de archivos

Go selecciona automáticamente plataforma_windows.go o plataforma_linux.go al compilar. La interfaz consulta el sistema a Go y adapta las rutas y los nombres. Cada sistema necesita su propio ejecutable.

- Windows usa WebView2 y GestorArchivos.exe. FFmpeg queda integrado en el ejecutable de Windows. Para 7Z, tar.exe de Windows comprime los datos y el gestor escribe el índice, de modo que se admiten nombres en cualquier alfabeto.
- Linux usa GTK 3 y WebKitGTK. Busca `funcionalidades/ffmpeg` junto al gestor o en PATH. Para 7Z usa 7zz, 7z o bsdtar. Distingue mayúsculas y trata los nombres que empiezan por punto como ocultos. Si el disco no informa de la fecha de creación, se usa la última modificación.
- En Linux, la limpieza solo procesa archivos propios de /tmp con más de siete días sin modificar y se desactiva con privilegios de root. El inicio automático usa XDG Autostart. El apagado usa systemctl o shutdown según el sistema. Host Block pide permiso con pkexec para respaldar y actualizar /etc/hosts.

## Estructura de carpetas

- `Proyecto/` reúne los tres archivos Go, `go.mod` y `go.sum`. Los scripts compilan desde esta carpeta y guardan el ejecutable en la raíz, junto al README y los instaladores que se añadan.
- `Proyecto/interfaz/` se integra en el ejecutable al compilar.
- `Proyecto/icono_windows_amd64.syso` contiene el logo de `iconos/Logo.svg`. Go lo integra al compilar para Windows como icono del ejecutable y de la ventana.
- `Proyecto/iconos/` contiene los originales de diseño. `Respaldos/` guarda la copia anterior a Go en la raíz, fuera de Proyecto. Ambas carpetas quedan fuera del ejecutable.
- `Proyecto/funcionalidades/ffmpeg.exe` es el binario que Go incorpora al compilar para Windows.

## Uso

1. Elige la carpeta en la herramienta o pega su ruta, con o sin comillas. La carpeta se mantiene al cambiar de herramienta. El botón del ojo muestra datos del disco. La vista permanece desplegada al cambiar entre herramientas compatibles. Al estrechar la ventana, el menú se reduce a iconos y después la vista pasa debajo del formulario, y se llega a ella desplazando el contenido. Con el menú reducido, desplegarlo lo muestra flotando sobre el contenido.
2. Comprueba los destinos. Cada fila muestra la ruta relativa al origen. Al pasar el ratón se iluminan sus correspondencias.
3. Pulsa el botón de la operación. Se ejecuta directamente. Solo Eliminación selectiva, Comprimidos con la opción Borrar y Limpiar ahora piden confirmación, en una ventana de la propia interfaz. Si el inventario ha cambiado, actualiza la vista previa. Cada operación puede dejar cambios parciales si se cancela o se produce un error. No hay deshacer global.

## Herramientas

- Ordenar procesa archivos de la raíz y, con extracción activada, los de las subcarpetas. Permite agrupar por inicial, fecha o tipo. Retira solo las carpetas que quedan vacías y conserva las que contienen enlaces. Si el destino ya tiene un archivo con el mismo nombre, añade un sufijo.
- Creación de carpetas admite numeración y letras, relleno, prefijo y sufijo. Los números pueden empezar en 0. Con dos letras se empieza en AA y se continúa con AB… ZZ, AAA.
- Mapeo muestra el árbol con los filtros activos. Guardar crea un TXT UTF-8 nuevo. Si el nombre existe, elige otro.
- Eliminación selectiva retira archivos por extensión, en la raíz o también en subcarpetas. Para recuperarlos abre .Gestor-recuperacion dentro de la carpeta de origen y busca la subcarpeta con la fecha de la operación. Se conserva la estructura de rutas. La retirada no libera espacio.
- Archivos temporales vacía la carpeta Temp del usuario de forma definitiva, con sus subcarpetas, y conserva siempre la carpeta raíz. Omite enlaces y archivos en uso o inaccesibles. El modo automático se activa sin confirmación, registra el ejecutable en el inicio de sesión del usuario y omite lo creado en los dos últimos minutos. Desactívalo antes de mover el programa. No vacía la papelera ni interviene en Prefetch o Windows Temp.
- Abductor traslada archivos a la raíz según la profundidad. En modo ZIP extrae los archivos sin reproducir sus subdirectorios. Conserva el ZIP. No admite archivos cifrados.
- Comprimidos crea un ZIP o 7Z por subcarpeta inmediata, incluido su contenido. Borrar traslada los originales a .Gestor-recuperacion después de leer y verificar cada archivo generado.
- Renombrado aplica los filtros también dentro de subcarpetas. Procesa los hijos antes que sus padres. Primero reemplaza texto en el orden indicado, después extrae y finalmente compone. Usa la primera coincidencia inicial y la última final. Borrar cadena de búsqueda retira ambos marcadores del título. Las posiciones empiezan en 1 y el final es inclusivo. Un final de -1 omite el último carácter.
- Programar apagado permite indicar duración u hora local. Es necesario mantener abierto el gestor. Si lo cierras, el apagado se cancela. No se fuerza el cierre de aplicaciones con documentos abiertos.
- Host Block consulta el estado de hosts. Activar y Actualizar descargan la lista pública de Xaival/JSON desde GitHub y usan únicamente los nombres de dominio, dirigidos a 0.0.0.0. Desactivar retira las entradas AntiSpam gestionadas. Si faltan permisos, el sistema pide autorización de administrador una vez: una copia del gestor sin ventana aplica los cambios de hosts y se cierra junto con el gestor. Se guarda un respaldo hosts.gestor-*.bak en el mismo directorio. Revisa la procedencia de la lista antes de activarla.
- Comprimir vídeo procesa un archivo o los vídeos compatibles de la raíz de la carpeta. Crea una copia con sufijo _comprimido. MP4 y MKV usan HEVC y AAC, con intento NVIDIA y alternativa por CPU. WebM usa VP9 y Opus. Las dimensiones personalizadas deben ser pares. Los cambios de proporción recortan la imagen.

## Vista previa de archivos reales

El botón del ojo consulta App.Vista. Sin carpeta seleccionada se indica que falta el origen. Los botones de la interfaz se ejecutan desde la aplicación compilada.

La lectura y la ejecución usan crearPlan en Proyecto/main.go. Cada fila registra su origen, destino y operación. Se comparan la configuración, las rutas, el tamaño y las marcas de tiempo de los archivos entre la vista previa y la ejecución. La comprobación no bloquea la carpeta ni sustituye una copia de seguridad.

En Renombrado la vista reconstruye las rutas finales de los padres y la ejecución mueve primero los hijos. Si un origen produce varias salidas, el resaltado permite seguirlas. Los mapas se exportan con la misma selección de filtros. Al guardar se vuelve a leer la carpeta.

La interfaz limita la representación a 2 000 filas para no saturar el navegador. El total se refiere a toda la selección. Los movimientos ya completados permanecen si se cancela. Para las operaciones de retirada se conserva una copia recuperable en `.Gestor-recuperacion`.

## Límites

Usa rutas locales absolutas. No se permiten cambios en las carpetas del sistema ni en su contenido. En Windows son Windows, Archivos de programa y ProgramData. Se excluyen enlaces y puntos de reanálisis. El inventario admite hasta 150 000 elementos y se pueden solicitar hasta 100 000 carpetas de una vez. La vista muestra las primeras 2 000 filas. La operación y el TXT usan el conjunto completo. La vista de eliminación muestra solo las coincidencias. Las operaciones no sustituyen destinos existentes. Se añaden sufijos (1), (2) antes de la extensión. Se reservan los nombres originales, incluso durante intercambios de nombres.

## Los tres archivos de Go

- main.go contiene las funciones comunes de las once herramientas y conecta la interfaz con Go.
- plataforma_windows.go contiene las funciones que dependen de Windows.
- plataforma_linux.go contiene las funciones que dependen de Linux.

Go elige el archivo de plataforma al compilar. Compila el paquete completo con el punto final de los comandos.

## Desarrollo

El frontend integrado está en Proyecto/interfaz/index.html, Proyecto/interfaz/style.css y un único Proyecto/interfaz/app.js. La ejecución y la vista previa utilizan el plan de Go. Cambiar los archivos de interfaz requiere recompilar.

## Compilar en Windows

Instala Go 1.27.4 y comprueba que WebView2 esté disponible para ejecutar el gestor. Haz doble clic en `compilar-windows.bat` o ejecuta `.\compilar-windows.bat` desde PowerShell. El script comprueba el código con `go vet` y genera `GestorArchivos.exe` en la raíz del proyecto. Cierra el gestor antes de volver a compilar.

Para usar la aplicación en un equipo Windows con WebView2 basta con copiar `GestorArchivos.exe`. No hace falta instalar FFmpeg. La compilación requiere `Proyecto/funcionalidades/ffmpeg.exe`.

Al comprimir vídeo, el gestor extrae FFmpeg una vez por lote en una carpeta temporal del usuario. Necesita unos 196 MB libres adicionales en el disco de temporales. Al terminar o cancelar, intenta eliminar esa copia. Un cierre forzado podría dejar archivos temporales. El binario de Windows no se incluye en la compilación de Linux.

## Compilar en Linux

Copia el proyecto a Linux. Necesitas Go 1.27.4, compilador de C, pkg-config y los paquetes de desarrollo de GTK 3 y WebKitGTK 4.1 o 4.0. Ejecuta como usuario normal desde la raíz del proyecto.

~~~sh
sh compilar-linux.sh
./GestorArchivos
~~~

El script selecciona la versión de WebKitGTK instalada y comprueba el código con go vet antes de compilar. Para probar vídeo y 7Z instala también FFmpeg y una de las herramientas de compresión indicadas arriba.

## Pruebas automáticas

Las pruebas se distribuyen aparte en GestorArchivos-pruebas.zip. Para ejecutarlas, extrae el ZIP dentro de la carpeta Proyecto y usa `go -C Proyecto test '-overlay=pruebas/overlay.json' -count=1 ./...`. Las pruebas de sistema utilizan archivos temporales. La descarga de Host Block solo se prueba si se define GESTOR_PROBAR_LISTA=1.

## Estado de la migración

### Implementado

- [x] Conectar las once herramientas al backend de Go y mantener un único app.js.
- [x] Sustituir la maqueta por una vista previa del disco. Mantener el panel entre pestañas, los iconos y las relaciones entre nombres.
- [x] Validar nombres y resolver colisiones sin sobrescribir. Detectar cambios antes de ejecutar.
- [x] Crear, ordenar, mapear, retirar, extraer, comprimir y renombrar con opciones dinámicas.
- [x] Añadir selección nativa de vídeo y compresión mediante FFmpeg. Mantener los originales.
- [x] Conectar temporales, inicio de sesión, temporizador de apagado y Host Block.
- [x] Añadir pruebas aisladas, estado de operación, interrupción y mensajes de error.
- [x] Seleccionar automáticamente Windows o Linux en Go y adaptar las rutas de la interfaz.

### Verificaciones pendientes en un entorno desechable

- [ ] Ejecutar sh compilar-linux.sh en Linux y validar los diálogos de GTK, el inicio automático XDG, los permisos, la limpieza y las herramientas externas.
- [ ] Probar un apagado real y la suspensión del equipo durante una cuenta atrás en una máquina virtual.
- [ ] Verificar el inicio de sesión con limpieza automática en una cuenta de prueba y su desactivación.
- [ ] Comprobar la escritura y restauración en el hosts del sistema con permisos de administrador y verificar la resolución de dominios.
- [ ] Probar conjuntos muy grandes, archivos bloqueados y unidades con poco espacio. La cancelación no deshace las operaciones anteriores.
- [x] Verificar la aceleración NVENC en un equipo compatible. Comprobada con una RTX 5070 Ti en MP4.

### Mejoras opcionales

- [ ] Paginación de vistas de más de 2 000 filas y progreso por bytes.
- [ ] Restauración de retiradas desde la propia interfaz. Actualmente los archivos se recuperan desde .Gestor-recuperacion.

## Publicar una versión

Al abrirse, el gestor lee `version.txt` del repositorio Xaival/Gestor-de-archivos. Si anuncia una versión posterior a la suya, el cuadro del logo del menú pasa a ser Actualizar y abre https://github.com/Xaival/Gestor-de-archivos/tree/main. No descarga ni instala nada. Sin conexión lo reintenta durante unos minutos y no muestra errores.

1. Cambia `version` en `Proyecto/main.go`, con el formato `v2026.12.24`, y compila.
2. Publica `GestorArchivos.exe` en Releases. Supera el límite de 100 MB por archivo del repositorio.
3. Cambia `version.txt` al final, para no anunciar una versión que aún no se puede descargar.
