# Kilo

Un editor de texto minimalista para terminal, escrito en C (versión 0.0.1). Sin dependencias externas: usa solo la librería estándar y llamadas POSIX (`termios`, `ioctl`).

![Captura de Kilo](screenshots/screenshot-2026-12-18_15-09-07-foot.png)

## Origen

Este proyecto lo he sacado del tutorial
[Build Your Own Text Editor](https://viewsourcecode.org/snaptoken/kilo/index.html),
y en un par de horas estaba listo.

## Características

- **Modo raw del terminal**: lee cada tecla al instante, sin esperar a Enter, y restaura el terminal al salir.
- **Abrir, editar y guardar** archivos de texto.
- **Navegación**: flechas, Inicio/Fin, Re Pág/Av Pág.
- **Edición**: insertar caracteres, saltos de línea, Backspace y Supr.
- **Tabuladores** renderizados con un ancho de 8 columnas.
- **Barra de estado** con el nombre del archivo, número de líneas, tipo de archivo y posición actual; y **barra de mensajes** con ayuda temporal.
- **Aviso de cambios sin guardar**: hay que pulsar Ctrl-Q varias veces para salir sin guardar.
- **Búsqueda incremental**: resalta las coincidencias mientras escribes y permite moverse entre ellas con las flechas.
- **Resaltado de sintaxis** para C y C++ (`.c`, `.h`, `.cpp`): palabras clave, tipos, comentarios de línea y multilínea, cadenas y números, cada uno con su color.
- **Pantalla sin parpadeo**: el dibujado se acumula en un buffer y se escribe de una sola vez.

## Compilar y ejecutar

Necesitas un compilador de C (gcc o clang) y `make`.

```sh
make
./kilo            # editor vacío
./kilo archivo.c  # abrir un archivo
```

El `Makefile` compila con `-Wall -Wextra -pedantic -std=c99`.

## Atajos de teclado

| Tecla | Acción |
|-------|--------|
| `Ctrl-S` | Guardar (pide nombre si el archivo es nuevo) |
| `Ctrl-Q` | Salir (pide confirmación si hay cambios sin guardar) |
| `Ctrl-F` | Buscar (`Esc` cancela, `Enter` acepta, flechas para siguiente/anterior) |
| `Ctrl-H` / `Backspace` | Borrar carácter a la izquierda |
| `Supr` | Borrar carácter a la derecha |
| Flechas | Mover el cursor |
| `Inicio` / `Fin` | Principio / final de la línea |
| `Re Pág` / `Av Pág` | Subir / bajar una pantalla |

## Estructura del código

Todo el editor está en un único archivo, `kilo.c`, dividido en secciones:

- **includes / defines / data**: constantes (`KILO_VERSION`, `KILO_TAB_STOP`, `KILO_QUIT_TIMES`), estado global del editor y definición de la sintaxis.
- **terminal**: modo raw, lectura de teclas y secuencias de escape, tamaño de la ventana.
- **syntax highlighting**: detección de comentarios, cadenas, números y palabras clave.
- **row / editor operations**: gestión de filas, tabuladores e inserción y borrado de texto.
- **file i/o**: abrir y guardar archivos.
- **find**: búsqueda incremental.
- **output**: buffer de dibujado, barras de estado y de mensajes.
- **input**: procesado de teclas y movimiento del cursor.

## Reflexión

Creo que seguir un tutorial y escribir el código uno mismo es mucho mejor que
programar con IA: así he aprendido mucho más.
