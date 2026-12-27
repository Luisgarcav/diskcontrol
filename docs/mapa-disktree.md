# Cómo funciona disktree

Mapa de [disktree](https://github.com/tobi/disktree) (Rust + GPUI, licencia MIT), leído de su código en el commit `8bc10da`. Es la referencia de diskcontrol. La última sección dice qué se copia y qué no.

## La idea

Muestra el disco como un mosaico (*treemap*): cada carpeta es un rectángulo cuya área es lo que ocupa. Encima clasifica por nombre lo que probablemente se puede regenerar (`node_modules`, cachés, `target`) y permite marcar varias cosas, revisarlas juntas y borrarlas.

```
escaneo ──► árbol ──► clasificación ──► mosaico ──► pantalla
 (hilos)   (totales)  (por nombre)     (squarify)      │
    ▲                                                  ▼
    └──────── reescaneo ◄── borrado ◄── revisión ◄── marcas
```

## Partes

| Crate | Qué hace |
|---|---|
| `disktree-scanner` | Recorre el disco. Caché en SQLite, puntos de montaje, backends de Linux, macOS y Windows |
| `disktree-core` | Árbol, mosaico, clasificación, sugerencias, filtro, borrado y espacio libre. Sin interfaz |
| `disktree-app` | Ventana en GPUI: acciones y teclas (`state.rs`), pantallas (`views.rs`), dibujo (`treemap_view.rs`), colores (`palette.rs`) |
| `disktree-cli` | Versión de terminal y salida JSON |

## 1. Escaneo

- Una tarea por carpeta en un grupo de hilos. Cada carpeta lleva un contador de pendientes y se cierra cuando terminan su propio listado y todas sus subcarpetas.
- En Linux usa `openat`, `getdents64` con búfer de 64 KiB y `statx` relativo a la carpeta, sin seguir enlaces simbólicos.
- **Tamaño en disco** = `st_blocks × 512`. **Tamaño aparente** = `st_size`. Guarda los dos, así cambiar de uno a otro no obliga a reescanear.
- Los archivos ocultos se marcan, no se descartan.
- Un archivo con varios enlaces duros se cuenta una sola vez, por `(dispositivo, inodo)`.
- No sale del volumen: consulta `/proc/self/mountinfo` y se salta otros montajes. En btrfs sí entra en los subvolúmenes del mismo disco. Nunca escanea `/proc`, `/sys` ni `/dev`.
- Informa en vivo de archivos, carpetas, bytes y errores, y se puede cancelar.

## 2. Mosaico

Algoritmo *squarified*: ordena de mayor a menor y va llenando filas mientras la proporción de las piezas no empeore. La fila se coloca a lo largo del lado corto.

| Parámetro | Valor |
|---|---|
| Niveles visibles | 4 (de 1 a 6) |
| Separación exterior / interior | 3 px / 1 px |
| Pieza mínima | 5 px |
| Hijos por carpeta | 96; el resto se junta en una pieza «otros» |
| Cabecera de carpeta | 20 px en el primer nivel, 15 px en los demás |
| Cuándo hay cabecera | ancho ≥ 44 px y espacio para tres piezas mínimas debajo |
| Etiquetas | 150 como máximo; pieza de al menos 54 × 15 px |

El clic va a la última pieza dibujada que contiene el punto, es decir, a la más profunda.

## 3. Clasificación

Por el nombre en minúsculas. Si el nombre no dice nada, hereda el tipo de la carpeta que lo contiene. Las carpetas de primer nivel toman el de su mayor subcarpeta con nombre conocido, aunque sea pequeña: por eso `/usr/lib` sale como caché, por `ccache`.

- **Tipos:** código, trabajo de agentes, herramientas, sincronizado, git, multimedia, documentos, caché y otros. Cada uno tiene un tono.
- **Recuperable** (se dibuja rayado y lo heredan los hijos): cachés, `node_modules` junto a un `package.json`, `target` junto a un `Cargo.toml`, salidas de compilación, almacenes de paquetes, papelera, temporales e historial de sincronización.
- **«Vale la pena mirar»:** las 6 carpetas recuperables más grandes de al menos 64 MiB, sin repetir una dentro de otra. También worktrees de agentes y experimentos sin tocar en 30 días.

## 4. Pantallas

1. **Explorar:** ruta, modos Tamaño / Archivos / Antigüedad, mosaico y panel lateral con selección, sugerencias, marcas y disco.
2. **Revisar:** lista de marcas y total. Se elige papelera o borrado definitivo.
3. **En curso** y **Hecho:** progreso, espacio liberado medido con `statvfs` y reescaneo.

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| `espacio` / `x` | marcar | `/` | filtrar |
| `enter` | entrar | `t` | cambiar de modo |
| `retroceso` / `u` | subir | `d` | disco / aparente |
| flechas, `hjkl` | moverse | `i` | ocultos |
| `tab` | siguiente hermano | `r` | reescanear |
| `[` `]` | niveles | `c` | revisar |
| `alt` + `←` `→` | historial | `g` | disco entero |

## 5. Borrado

Lo que más cuida. Se niega a tocar:

- la raíz `/`, la carpeta escaneada, tu carpeta personal y cualquier carpeta que la contenga;
- lo que esté fuera de lo escaneado;
- carpetas del sistema (`/usr`, `/etc`, `/boot`, `/var/lib`, `/nix/store`…) y las que las contengan;
- puntos de montaje y carpetas que tengan uno dentro;
- rutas a las que se llega por un enlace simbólico.

Lo comprueba al marcar y otra vez justo antes de borrar. La papelera es la opción normal. El borrado definitivo siempre pide confirmación, abre cada carpeta sin seguir enlaces y nunca pasa por una shell.

Marcar una carpeta absorbe las marcas que haya dentro, así nada se cuenta dos veces.

## Qué lleva diskcontrol

| De disktree | En diskcontrol |
|---|---|
| Escaneo paralelo, enlaces duros, un solo volumen, disco y aparente | Sí |
| Subvolúmenes btrfs dentro del mismo disco | Sí, por origen del montaje |
| Mosaico, niveles, ocultos, modos y filtro | Sí |
| Clasificación, recuperables y sugerencias | Sí, sin el análisis de worktrees de agentes. Una carpeta ya no pasa a ser «Caché» por tener una caché dentro |
| Marcas, revisión, papelera, borrado definitivo y sus protecciones | Sí |
| Caché del escaneo entre sesiones | No, a propósito |
| Zoom continuo con la rueda | No; la rueda entra y sale de carpetas |
| Marcar con el botón central y abrir en el gestor de archivos con el derecho | No; en Wayland la interfaz de Blood solo recibe el izquierdo. Se marca con `ctrl` + clic y se abre con `o` |
| Información de git en el panel | No |
| Versión de terminal | Solo un resumen en texto, `--resumen` |
| macOS y Windows | No |
