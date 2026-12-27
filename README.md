# diskcontrol

Qué ocupa tu disco, dibujado como un mosaico. Es una app como [disktree](https://github.com/tobi/disktree), escrita en [Blood](https://blood-lang.org/) con su interfaz nativa y el aspecto de su portada.

![El mapa de /usr](docs/captura.png)

Cada pieza es una carpeta o un archivo y su área es lo que ocupa. Las rayadas son recuperables: cachés, dependencias y resultados de compilación. Las de rojo macizo están marcadas para quitar. Se marcan varias cosas, se revisan juntas y se mandan a la papelera o se borran.

## Frente a disktree

Escanea más rápido y con menos memoria, siempre desde cero y sin guardar nada en el disco.

![Abrir la ventana. En /usr: diskcontrol 0.14 s, disktree la primera vez 1.14 s, con caché 0.36 s. En ~/.local: 0.49 s, 6.89 s y 1.31 s.](docs/graficas/abrir.png)

![Pico de memoria al escanear. En /usr: diskcontrol 20 MiB, disktree sin caché 21 MiB, con caché 24 MiB. En ~/.local: 99, 134 y 331 MiB. En la carpeta personal: 262, 312 y 450 MiB.](docs/graficas/memoria.png)

disktree guarda el escaneo, y con eso gana al reabrir una carpeta enorme: con 8.7 millones de archivos tarda 2.7 s, y diskcontrol, desde cero, 16.6 s. Sin esa caché, disktree tarda 26 s.

En [Rendimiento](docs/rendimiento.md) están todas las cifras, cómo se midieron y de dónde sale la diferencia. disktree también hace cosas que diskcontrol no: macOS y Windows, equipos remotos por SSH, terminal interactiva y zoom continuo.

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

- No guarda el escaneo entre sesiones, a propósito: cada vez que se abre, escanea de nuevo.
- El tope de memoria del escaneo necesita systemd y cgroup v2. Sin ellos funciona igual, pero una carpeta enorme tarda más.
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
