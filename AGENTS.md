# Para agentes

App en Blood 0.0.21. Lee primero la skill `blood` en `.claude/skills/blood/SKILL.md`: el lenguaje es nuevo y no se parece a Rust tanto como aparenta. Las firmas exactas están en `std.sig` y, para la interfaz, en `pkg/ui/`.

## Órdenes

- `scripts/setup`: descarga `pkg/` y `vendor/` y copia la skill. Nada de eso va en el repositorio ni se edita.
- `scripts/build`, `scripts/run [RUTA]`, `scripts/check`.
- `scripts/bench` y `scripts/bench-ventana`: las cifras de `docs/rendimiento.md`. Con la máquina en reposo.
- `scripts/graficas`: dibuja las gráficas desde `docs/graficas/cifras.json`. Si cambia una cifra, cámbiala ahí, en `docs/rendimiento.md` y en el README, textos alternativos incluidos.
- `scripts/install [--quitar]`: entrada e icono en `~/.local/share`. Apunta a `out/diskcontrol` de esta carpeta.
- Si llamas a `blood` a mano, exporta antes `PATH=$HOME/.blood/bin:$PATH` y `BLOOD_CC=$PWD/scripts/cc`.

## Mapa

| Archivo | Qué hay |
|---|---|
| `core/scan.blood` | Escaneo en paralelo con `getdents64` y `statx` |
| `core/room.blood` | El tope de memoria del kernel durante un escaneo enorme |
| `core/chunk.blood` | Un tramo de hasta 65 536 entradas, en columnas; lo llena un solo hilo |
| `core/names.blood` | Compresión de nombres con un diccionario fijo |
| `core/tree.blood` | El árbol: tramos más una fila por carpeta; totales, rutas, `forget` |
| `core/treemap.blood` | Reparto del área |
| `core/classify.blood` | Tipos, recuperables y sugerencias |
| `core/removal.blood` | Papelera, borrado y sus protecciones |
| `app/state.blood` | Estado, mensajes y `update` |
| `app/worker.blood` | La tarea de fondo; recibe `Job` y contesta `Report` |
| `app/gpu.blood` | Deja dormida la NVIDIA si la pantalla es de otra gráfica |
| `app/palette.blood` | Colores y tipografías |
| `app/print.blood` | La imprenta: el mosaico en semitono, subido como imagen |
| `app/widgets.blood` | Sellos, pestañas, botones, barras, marca |
| `app/mosaic.blood`, `app/views.blood` | Rótulos y contornos del mapa; las pantallas |
| `app/gallery.blood` | Pantallas de muestra para capturas |

`update` no hace trabajo largo: lo deja en `outbox` y `main` lo pasa a la tarea de fondo.

## Memoria y velocidad

- Un identificador es `tramo << 16 | posición`. `Node` no se guarda: `t.node(id)` lo calcula. La madre es `t.parent(id)`; el tipo, `t.kind(id)`.
- Los tramos no se copian nunca. Si algo necesita un dato por archivo, cuesta 8.7 MB por byte en una carpeta personal grande.
- Sin caché en disco, por decisión de quien lleva el proyecto. La velocidad tiene que salir del escaneo.
- Lo que tarda es el kernel, no este código: en `~/.local`, un programa mínimo en C con las mismas llamadas tarda 0.34–0.39 s y esto 0.47 s.
- Ordenar las carpetas por inodo no ayuda; se probó. Un tope duro (`memory.max`) mata el proceso; `memory.high`, no.
- Un escaneo de millones de archivos carga mucho el equipo. No los encadenes para medir.

## Aspecto

Es el de la portada de blood-lang.org. Para no salirse:

- Fondo casi negro sin cajas. Se separa con espacio, no con líneas ni marcos.
- Letra OpenMono. Títulos condensados en mayúsculas; pestañas y botones, en mayúsculas; datos, en minúsculas.
- Rojo macizo en el mapa: marcado. Botón rojo en las pantallas de borrado: no tiene vuelta atrás. El que sí la tiene va en hueso.
- Las tramas van a la rejilla de puntos de `print.blood`. Sobre una trama el texto necesita un hueco liso.

## Reglas

- **Borrado.** Todo pasa por `disk.remove`, que vuelve a comprobar las protecciones. Las pruebas usan `FakeEraser`, que solo anota; no pongas `DiskEraser` en una prueba.
- **Capturas.** `--headless-render` hace que `pkg/ui` envíe un guion de teclas, espacio incluido, y aquí el espacio marca. Por eso las capturas pasan por `run_still`, que ignora toda entrada y no declara `Eraser`. No lo cambies.
- **Un `enter` por pantalla.** Cada pantalla manda su propio mensaje. Con uno compartido, una pulsación tardía del mapa confirmaba en la revisión.
- **La lámina.** `App.develop` graba solo si cambia la huella de lo que se ve. Señalar o elegir se dibuja aparte y no graba. Si añades algo que cambie el color de una pieza, tiene que pasar por `swatches`.
- **Pruebas.** Escriben siempre en las mismas carpetas de `/tmp/diskcontrol-pruebas` y no limpian.

## Ver una pantalla sin abrir ventana

```sh
out/diskcontrol RUTA --pantalla revisar --headless-render salida.png --frames 3
```

Pantallas: `espera`, `fallo`, `archivos`, `antiguedad`, `ayuda`, `marcas`, `revisar`, `confirmar`, `curso`, `hecho`. Sin `--pantalla`, el mapa. Otro texto se usa como filtro.

## Tropiezos conocidos

- `std.os.args()` no incluye el nombre del programa.
- En Wayland `pkg/ui` solo entrega el botón izquierdo del ratón.
- Una función propia que recibe un cierre con otros cierres dentro no compila: usa `open_col`/`end`.
- `DirFd.statx_in` necesita un byte cero después del nombre.
