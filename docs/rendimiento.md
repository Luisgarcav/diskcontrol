# Rendimiento

diskcontrol frente a [disktree](https://github.com/tobi/disktree), la app en la que se inspira. diskcontrol escanea siempre desde cero y no guarda nada en el disco; disktree guarda el escaneo y lo reutiliza.

En resumen: desde cero gana diskcontrol en todo, en tiempo y en memoria. Con su caché ya guardada, disktree reabre antes las carpetas enormes y escanea `/usr` un poco más rápido.

## Abrir la ventana

![Abrir la ventana. En /usr: diskcontrol 0.14 s, disktree la primera vez 1.14 s, con caché 0.36 s. En ~/.local: 0.49 s, 6.89 s y 1.31 s.](graficas/abrir.png)

Desde que se lanza hasta que el mapa está completo y la app en reposo. La primera vez de disktree incluye guardar su caché, y mientras tanto ya enseña un mapa parcial.

| Memoria con la ventana abierta | diskcontrol | disktree |
|---|---:|---:|
| `/usr` | **75 MiB** | 155 MiB |
| `~/.local` | **148 MiB** | 370 MiB |

Con la carpeta personal, 8.7 millones de archivos, la ventana de diskcontrol tarda 17.2 s y ocupa 312 MiB.

## Solo escanear

![Solo escanear. En /usr: diskcontrol 96 ms, disktree sin caché 122 ms, con caché 74 ms. En ~/.local: 0.47 s, 1.43 s y 0.94 s. En la carpeta personal: 16.6 s, 26.0 s y 2.7 s.](graficas/escanear.png)

Sin ventana: `diskcontrol --resumen` y `disktree-cli`. En la carpeta personal los tiempos varían de una vez a otra: 15.9–18.3 s en diskcontrol y 23.3–30.4 s en disktree sin caché.

## Memoria al escanear

![Pico de memoria al escanear. En /usr: diskcontrol 20 MiB, disktree sin caché 21 MiB, con caché 24 MiB. En ~/.local: 99, 134 y 331 MiB. En la carpeta personal: 262, 312 y 450 MiB.](graficas/memoria.png)

## Las cifras

| Tiempo y pico de memoria | diskcontrol | disktree, sin caché | disktree, con su caché |
|---|---:|---:|---:|
| `/usr`, 340 mil archivos | 96 ms, **20 MiB** | 122 ms, 21 MiB | **74 ms**, 24 MiB |
| `~/.local`, 1.7 millones | **0.47 s**, **99 MiB** | 1.43 s, 134 MiB | 0.94 s, 331 MiB |
| Carpeta personal, 8.7 millones | 16.6 s, **262 MiB** | 26.0 s, 312 MiB | **2.7 s**, 450 MiB |

## De dónde sale

- **Memoria.** Cada archivo son 10 bytes más su nombre comprimido. Los hilos escriben directamente en el árbol final, sin copias intermedias.
- **Carpetas enormes.** El kernel guarda más de 1 KB por cada archivo mirado y, cuando llena la memoria, expulsa datos del disco que hay que releer. diskcontrol se pone un tope mientras escanea (`memory.high` de su cgroup), así que no relee tanto ni les quita la memoria a las demás apps.
- **El resto del equipo.** Los hilos del escaneo van con prioridad baja. Durante el de 8.7 millones, un proceso normal nunca esperó más de 5 ms.
- **Dos gráficas.** Si la pantalla la lleva otra, no despierta a la NVIDIA. Eso ahorra casi 2 s al abrir y unos 70 MiB.

## Cómo se midió

- disktree 1.6.0, commit `8bc10da`, compilado en modo release. Portátil con Ryzen 9 8945HS de 16 hilos, 16 GB de memoria y NVMe con btrfs cifrado, el 26 de diciembre de 2026.
- Son medianas. disktree: 5 rondas con ventana y 9 sin ella; en la carpeta personal, 4 sin caché y 3 con ella. diskcontrol: 3 con ventana, 5 sin ella y 4 en la carpeta personal. Se midieron el mismo día, pero aparte.
- Las 4 de la carpeta personal son de justo antes de bajar la prioridad de los hilos. Los 17.2 s de la ventana ya son de la versión final, y de una sola pasada.
- Siempre con los datos del disco ya en la memoria del sistema, salvo lo que no cabe en la carpeta personal. No se midió recién encendido el equipo.
- Las cifras de disktree son con la NVIDIA despierta. Dormida, tarda casi 2 s más en abrir. A diskcontrol le da igual.
- Los dos suman los mismos bytes en `/usr` y en `~/.local`. diskcontrol cuenta además los enlaces simbólicos como archivos.

## Repetirlo

```sh
scripts/bench --disktree RUTA/disktree-cli /usr ~/.local          # solo escanear
scripts/bench-ventana --disktree RUTA/disktree /usr               # con ventana
scripts/graficas                                                  # dibuja docs/graficas/cifras.json
```

Escanear millones de archivos seguidos carga mucho el equipo: mejor con carpetas medianas. Las gráficas se graban con la misma trama que el mapa de la app y solo necesitan ImageMagick.
