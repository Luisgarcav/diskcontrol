# diskcontrol

Qué ocupa tu disco, dibujado como un mosaico. Es una app como [disktree](https://github.com/tobi/disktree), escrita en [Blood](https://blood-lang.org/) con su interfaz nativa y el aspecto de su portada.

![El mapa de /usr](docs/captura.png)

Cada pieza es una carpeta o un archivo y su área es lo que ocupa. Las rayadas son recuperables: cachés, dependencias y resultados de compilación. Las de rojo macizo están marcadas para quitar. Se marcan varias cosas, se revisan juntas y se mandan a la papelera o se borran.

## Frente a disktree

Para escanear, diskcontrol es más rápido. disktree lo hace con mucha menos memoria y, como guarda el escaneo, reabre una carpeta enorme en una fracción del tiempo.

**Abrir la ventana**, desde que se lanza hasta que el mapa está completo y la app en reposo:

| Carpeta | diskcontrol | disktree, primera vez | disktree, con su caché |
|---|---:|---:|---:|
| `/usr`, 340 mil archivos | **0.20 s** | 1.14 s | 0.36 s |
| `~/.local`, 1.7 millones | **0.55 s** | 6.89 s | 1.31 s |

La primera vez de disktree incluye guardar su caché, y mientras tanto ya enseña un mapa parcial. Con la ventana abierta los dos ocupan casi lo mismo: unos 155 MiB en `/usr` y 370 MiB en `~/.local`.

**Solo escanear**, sin ventana (`diskcontrol --resumen` y `disktree-cli`), tiempo y pico de memoria:

| Carpeta | diskcontrol | disktree, sin caché | disktree, con su caché |
|---|---:|---:|---:|
| `/usr`, 340 mil archivos | 97 ms, 71 MiB | 122 ms, **21 MiB** | **74 ms**, 24 MiB |
| `~/.local`, 1.7 millones | **0.54 s**, 478 MiB | 1.43 s, **134 MiB** | 0.94 s, 331 MiB |
| Carpeta personal, 8.7 millones | 22.3 s, 1158 MiB | 26.0 s, **312 MiB** | **2.7 s**, 450 MiB |

En la carpeta personal, la ventaja sobre disktree sin caché es pequeña: los tiempos de uno y otro se solapan (21.3–24.1 s y 23.3–30.4 s).

Cómo se midió:

- disktree 1.6.0, commit `8bc10da`, compilado en modo release. Portátil con Ryzen 9 8945HS de 16 hilos, 16 GB de memoria y NVMe con btrfs cifrado, el 26 de diciembre de 2026.
- Medianas de 5 rondas con ventana y 9 sin ella; en la carpeta personal, 4 sin caché y 3 con ella. Siempre con los datos del disco ya en la memoria del sistema, salvo lo que no cabe en la carpeta personal. No se midió recién encendido el equipo.
- Los dos suman los mismos bytes en `/usr` y en `~/.local`. diskcontrol cuenta además los enlaces simbólicos como archivos.
- disktree usa 8 hilos por omisión y diskcontrol 16. Con 16, disktree tardó casi lo mismo.
- En un portátil con una NVIDIA dormida, abrir cualquiera de los dos tarda casi 2 s más. La prueba la mantiene despierta.

Se repite con [`scripts/bench`](scripts/bench) y [`scripts/bench-ventana`](scripts/bench-ventana). disktree también hace cosas que diskcontrol no: macOS y Windows, equipos remotos por SSH, terminal interactiva y zoom continuo.

## Empezar

Hace falta Linux x86_64 con Vulkan, [Blood](https://blood-lang.org/) 0.0.21 en `~/.blood/bin` y `clang`, `git`, `curl` y `bsdtar`.

```sh
git clone https://github.com/Luisgarcav/diskcontrol && cd diskcontrol
scripts/setup              # una vez: descarga la interfaz de Blood y wgpu-native
scripts/run                # compila y abre tu carpeta personal
scripts/run ~/Descargas    # u otra carpeta
scripts/install            # lo pone en el lanzador de aplicaciones; con --quitar lo saca
```

El programa queda en `out/diskcontrol` y usa `vendor/` y `assets/` de esta carpeta. Si la mueves, repite `scripts/install`.

```sh
out/diskcontrol --resumen ~/Descargas    # lo mismo en texto, sin ventana
```

## Teclas

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| clic | elegir | `espacio`, `x`, `ctrl`+clic | marcar o desmarcar |
| doble clic, `enter` | entrar | `c` | revisar lo marcado |
| `retroceso`, `u` | subir | `!` | desmarcar todo |
| rueda | entrar o salir | `/` | filtrar por nombre |
| `alt`+`←` `→` | atrás y adelante | `t` | tamaño, archivos o antigüedad |
| flechas, `hjkl` | moverse | `d` | espacio ocupado o contenido |
| `tab` | siguiente por tamaño | `i` | contar ocultos |
| `[` `]`, `-` `+` | niveles | `r` / `g` | reescanear / disco entero |
| `o` | abrir en el gestor de archivos | `?` | ayuda |

## Borrado

- La papelera es la opción normal. Usa la estándar del escritorio, así que se recupera desde el gestor de archivos.
- Borrar para siempre pide confirmación en otra pantalla, donde `enter` no confirma: hay que pulsar el botón rojo.
- No se puede marcar `/`, tu carpeta personal, la carpeta escaneada, carpetas del sistema, puntos de montaje ni nada a lo que se llegue por un enlace simbólico. Se comprueba al marcar y otra vez justo antes de borrar.
- Si un archivo cambió por otro desde que lo marcaste, no se toca.

## Límites

- Un árbol muy grande ocupa memoria: con 8.5 millones de archivos el pico fue de 1.4 GB.
- No guarda el escaneo entre sesiones: cada vez que se abre, escanea de nuevo.
- Solo Linux. Lo que no se copió de disktree está al final del [mapa](docs/mapa-disktree.md).

## Licencia

[MIT](LICENSE). Lo que viene de otros conserva la suya.

Las tablas de clasificación siguen las de disktree, con [licencia MIT](docs/LICENSE-disktree.txt). diskcontrol no es un proyecto oficial de disktree ni de Blood.

En `assets/fonts` van las tipografías de blood-lang.org: [OpenMono](https://github.com/anomalyco/openmono) y [Anton](https://github.com/googlefonts/AntonFont). Las dos son libres (SIL OFL 1.1) y su licencia está al lado.

## Desarrollo

`core/` sabe del disco y no de la interfaz; `app/` es la ventana. Los detalles están en [AGENTS.md](AGENTS.md).

```sh
scripts/check    # pruebas y lint
```
