# Intro al iniciar

Lee `INTRO_LEEME.txt`. El video original incluido en `resources/Intro.mp4`
se reproduce al abrir el juego en Windows y se salta con una tecla o boton.

# Source con temporizacion base

Lee primero `LEEME_FRAME_ORIGINAL.txt`. Esta version elimina los modos de FPS,
la interpolacion y las velocidades variables asociadas.

# Renderizado OBJ y cámara cercana

Lee `RENDER_OBJ_CAMARA.md`: perspectiva de texturas, profundidad por píxel para
modelos externos y recorte geométrico al acercar la cámara.

# Sonidos propios por auto

Lee `SONIDOS_AUTOS.md`. Copia WAV a `mods/NGTR33/audio/NGTR33/`:
`engine.wav` para el motor y `announce.wav` para la presentación.
Los efectos se asignan con claves que muestra `HW_CAR_AUDIO_LOG=1`.

# Ruedas de modelos externos

Lee `LLANTAS_OBJ.md`: los centros visuales se calculan desde el OBJ y la
miniatura automática tiene prioridad sobre imágenes antiguas del mod.

# Corrección del bloqueo de arranque

Lee `FIX_OBJ_ARRANQUE.md`. Se corrigieron las lecturas del estado del directorio
y la segunda ruta de búsqueda para entradas posteriores a la 399.

# Modelos externos OBJ

Lee `OBJ_MODS.md`: ésta es la guía vigente. El Skyline incluido carga el OBJ
original desde su carpeta y hereda los recursos del Deora automáticamente.
Las secciones siguientes describen versiones anteriores.

# Skyline compatible y directorio ampliado

Lee primero `SKYLINE_COMPAT.md`: corrige el límite de 400 archivos y el bloque
auxiliar CAR omitido. NGTR33 ahora usa una variante reducida sobre DEORA.

# Corrección de arranque

Lee `FIX_ARRANQUE.md`: corrige los incrementos de puntero durante la carga
de miniaturas. Ejecuta `make gen` y fuerza la recompilación con `-B`.

# Importador comunitario y modelo base

Lee `COMMUNITY_IMPORTER.md` para importar otros modelos, configurar piezas/ejes
y usar el exportador de Blender. `NGTR33_LEEME.md` explica el mod incluido y
la corrección de las miniaturas.

# Actualización NGTR33 y miniaturas

Lee primero `NGTR33_LEEME.md`: incluye el Skyline adaptado (ID 42) y corrige
la tabla de previsualización. `MODS_AUTOS.md` documenta la primera versión.

# Actualización: autos adicionales

Ver `MODS_AUTOS.md` para instrucciones, demo, importación OBJ/FBX y limitaciones.
La documentación histórica que sigue contiene supuestos anteriores; la guía nueva
es la referencia para este cambio.

# Hot Wheels Turbo Racing (PS1) - base de recompilación v0

Generado a partir de `CCCPSX_EXE.c` (export de Ghidra de CCCPSX.EXE).

## Qué hay aquí
- `src/funcs/mod_*.c`  El código del juego: 1,004 funciones en 41 módulos (por rango de direcciones).
- `src/shim.h`         Compatibilidad con la salida de Ghidra (tipos `undefined4`, `CONCAT`, `trap`, etc.).
- `src/globals.h`      2,200+ variables globales, cada una en su dirección original de PS1.
- `src/protos.h`       Prototipos. Las funciones del juego se declaran SIN lista de argumentos (estilo K&R),
                       igual que el original, porque Ghidra no recuperó todos los parámetros.
- `src/gte_protos.h`   Las 47 intrínsecas del GTE (cálculo 3D) que habrá que implementar por software.
- `sdk_pendiente.txt`  Las 153 funciones externas (SDK de Sony) que el juego necesita y que hay que escribir.
- `tools/`             `split_export.py` regenera todo desde el export; `check.sh` compila y cuenta errores.

## Estado
- Los 41 módulos compilan sin errores (32 bits, GCC, modo gnu11), y también juntos como una sola unidad.
- Aún NO enlaza ni se ejecuta el juego completo: faltan las funciones de `sdk_pendiente.txt` (91 ahora).

## Decisiones de diseño (provisionales)
1. Compilación en **32 bits**: el código guarda direcciones de PS1 en enteros de 32 bits.
2. Cada global es una macro que apunta a su dirección original (`#define DAT_x (*(T *)0x800d...)`),
   así que la memoria de PS1 tendrá que estar mapeada en esas direcciones al ejecutar.
3. Los valores iniciales de tablas y cadenas vendrán del ejecutable original, no del código C.

## Pendiente conocido (marcado con TODO en el código)
- Argumentos de pila no recuperados (`in_stack_*`) y variables de pila sin nombre (`stack0x*`).
- 11 funciones libres de SDK con prototipo relajado (`tools/relax_lib.txt`).
- 463 globales que Ghidra tipó de varias formas: se eligió un tipo y puede haber diferencias de signo.
- Los casos raros del código están en `PATCHES` dentro de `tools/split_export.py`.

## Capa de compatibilidad (`compat/`) - v1
- `psx_mem`   Reserva la RAM de PS1 (2 MB en 0x80000000), el scratchpad y los registros E/S en sus direcciones
              originales y carga un PS-X EXE (para los valores iniciales de tablas y cadenas).
              Pendiente de probar con el CCCPSX.EXE real.
- `psx_cd`    Emulación de alto nivel del CD: el "disco" es el archivo CCCPSX.BIG del PC. Implementa
              CdInit, CdSearchFile, CdControl(B), CdRead, CdReadSync, CdSync, CdIntToPos, CdPosToInt.
- `psx_libc`  memcpy/memset/bzero/strcmp/strcpy/strcat/rand/srand/printf/sprintf/puts (rand igual que el original).
- `psx_sys`   VSync simulado (sin esperar al retrazo todavía).
- `replace_map.h` conecta las funciones del juego con estas versiones. `tools/replaced.txt` lista las funciones
              del SDK cuyo código descompilado se omite al compilar.

## Pruebas
`tests/run_tests.sh` ejecuta el código ORIGINAL del juego (buscar, abrir y leer archivos, con verificación de
checksum) sobre un BIG de prueba a través de la emulación del CD. Estado: todas pasan.
Nota: la prueba corre en 64 bits con pila y buffers en memoria baja, porque el código del juego guarda
punteros en enteros de 32 bits. El build final debe ser de 32 bits.

## Parte 3D (GTE) - v2
**Hallazgo:** en las 34 funciones que usan el GTE, el C de Ghidra pierde información (por ejemplo, a dónde
va cada `swc2`, y si un `gte_ldVXY0(x)` recibe una dirección o un valor). Por eso esas funciones NO se
compilan desde el C de Ghidra: se TRADUCEN directamente del código máquina.
- `tools/mips2c.py`      Traductor MIPS R3000 -> C (retardo de salto y de carga incluidos). Genera `src/asm/asm_funcs.c`.
- `tools/gte_functions.txt` Funciones que se traducen (34 del GTE + 10 pequeñas de biblioteca que llaman).
- `tools/mipsdis.py`     Desensamblador de MIPS con COP2/GTE (para inspeccionar el código original).
- `compat/psx_gte.*`     GTE por software (RTPS, RTPT, NCLIP, AVSZ3/4, GPF, MVMVA y registros). Incluye
                         `gte_set_widescreen(x)`: escala horizontal de la proyeccion para pantalla 16:9.
- `compat/psx_cpu.*`     Soporte para el codigo traducido (memoria, `psx_callp` para llamadas por puntero).
- `tools/gen_functable.py` Tabla direccion-de-PS1 -> funcion (para punteros a funcion guardados en memoria).
- `tools/build_all.sh`   Regenera todo: `tools/build_all.sh CCCPSX_EXE.c CCCPSX.EXE`.

### Pruebas
- `tests/test_gte.c`        Pruebas numericas del GTE (proyeccion, FIFO, NCLIP, AVSZ, MVMVA, registros, ensanche).
- `tests/fuzz_mips2c.py`    Verificacion del traductor: programas MIPS aleatorios ejecutados con un interprete
                            independiente (`tests/mips_interp.c`) y con el C traducido; se compara v0, memoria y
                            registros del GTE. Uso: `python3 tests/fuzz_mips2c.py 60 <semilla>`.
                            Estado: ~90,000 comparaciones, 0 diferencias.
- `tests/run_tests.sh`      Capa de archivos/CD con el codigo original del juego.

### Limites conocidos
- La exactitud bit a bit del GTE frente al hardware real NO esta verificada (se basa en la documentacion
  publica); el fuzzing solo demuestra que el codigo traducido hace lo mismo que el original sobre ESTE GTE.
- El fuzzing no cubre llamadas entre funciones (jal/jalr); eso se revisara con pruebas del juego real.
- El codigo del juego aun llama por puntero con `(*(code *)DAT_x)()` sin pasar por `psx_callp`.
- Pendiente: funciones GTE de la biblioteca (`ApplyMatrixLV`, `SetBackColor`, `SetColorMatrix`, ...).

## Musica personalizada: hasta 255 canciones y volumen nivelado
- Canciones: `music/NNN - ...mp3|wav` con NNN de 02 a 257 (cancion s = pista s+2). `hle_SongPlay` (spu.c, hook de
  `FUN_80014804` en `tools/recomp/hle.txt`) ya no usa la TOC de 100 entradas del juego: la pista t se codifica como
  la posicion de t segundos (minuto*60+segundo), asi que no hay tope de 99 pistas. Tras cambiar `hle.txt` hay que
  regenerar con `make gen`.
- Volumen: la musica se nivela con los efectos de sonido. Al abrir cada cancion se mide su RMS (primeros 60 s); mientras
  se juega se mide el RMS de la mezcla de efectos del SPU (media movil lenta, solo con sonido continuo) y la ganancia de la
  musica la deja en ese nivel + `HW_MUSICOFFSET` dB (0 por defecto; -3 = mas suave). La ganancia cambia ~1 dB/s y hay un
  limitador suave. Antes de oir efectos se usa `HW_MUSICLEVEL` (dBFS RMS, -26 por defecto).
  `HW_MUSICMATCH=0` = nivel fijo `HW_MUSICLEVEL`; `HW_MUSICNORM=0` = sin ajuste. El slider MUSIC del juego se aplica encima.

## Mods (mods/ + menu F1 > MODS)
`runtime/mods.c` reconstruye el CCCPSX.BIG en memoria al arrancar con los archivos de `mods/<mod>/` (ver `mods/README.txt`):
cambia offsets, tamanos y checksums de los paquetes anidados; no se toca el disco ni el codigo del juego. `psx_disc_open`
(compat/psx_cd.c) lo llama justo tras cargar el BIG. `tools/bigtool.py list|extract` muestra/extrae las entradas con los
nombres que usa la carpeta mods. Probado contra el BIG real: 0 errores de checksum y solo cambian los archivos reemplazados.

## Diagnostico de las animaciones (autos y assets de los niveles a 30 FPS)
`FUN_80068874(dt_ms)` (con el contador "%2d FPS" del juego) resulto ser codigo muerto: nadie la llama en el EXE ni en el BIG,
asi que el gancho que habia puesto ahi nunca se ejecutaba. Ahora cada funcion traducida cuenta sus llamadas
(`psx_prof[]`, ver recomp.py) y `runtime/hooks.c` imprime con `HW_FUNCPROFILE=1` (hotwheels.ini), cada 600 cuadros, que funciones
se llamaron una vez por cuadro (60 Hz), una cada 2 cuadros (30 Hz), etc. en hotwheels.log (lineas `funcprofile:`).
`tools/recomp/hooks.txt` sigue permitiendo ganchos al entrar en una funcion (vacio por ahora). Hace falta `make gen`.

## Shaders de posprocesado (shaders/ + menu F1 > GRAPHICS > Shader)
`runtime/hwr.c` (bloque "shaders de posprocesado", antes de `blit_out`): si hay un shader elegido, en lugar de
`glBlitFramebuffer` la imagen final (textura del FBO, a la resolucion interna) se dibuja a pantalla con el fragment shader
`shaders/<nombre>.glsl`; el menu F1 se dibuja despues, encima. La cabecera GLSL 3.30 (uv, fragColor, Source, SourceSize,
OutputSize, Params) la antepone el juego (ver `shaders/README.txt`); el numero de linea de los errores coincide con el
del archivo. Recarga en caliente al guardar el archivo. Eleccion guardada en `shaders/current.txt`.
Probado: el codigo de carga/seleccion/compilacion y los 4 shaders incluidos (crt, sharpen, vivid, fxaa) se ejecutaron
contra un contexto OpenGL 4.5 por software (Mesa llvmpipe) y se comprobo visualmente la salida y la orientacion.

## Bloom (menu F1 > GRAPHICS > Bloom)
`post_process()` en hwr.c: brillo -> reduccion a 320 px de ancho -> desenfoque gaussiano separable (3 vueltas) -> mezcla "screen".
Niveles Off/Low/Medium/High (umbral y fuerza en `thr[]`/`str[]`), guardado en shaders/bloom.txt. Si hay un shader de shaders/,
recibe la imagen ya con bloom. Probado con OpenGL por software (Mesa llvmpipe), con y sin shader.

## Atmosfera (godrays.glsl, haze.glsl, atmosphere.glsl)
Shaders de un paso: rayos de luz por barrido radial (48 muestras) hacia LIGHT usando solo los pixeles brillantes, y niebla con
ruido fbm animado concentrada alrededor de HORIZON. Sin profundidad real. Una niebla/DoF volumetrica de verdad necesitaria una
profundidad por primitiva: la tabla de ordenacion (OT) del PS1 la codifica (el hueco de la OT por el que cuelga cada paquete
= z>>n), asi que se podria capturar en la DMA de la lista enlazada de la GPU y llevarla al renderizador (idea, sin implementar).
Sello de version: la primera linea de hotwheels.log ("hotwheels: compilado ...") indica la fecha del .exe y si el .ini se leyo.

## Aumento de efectos de sonido (F1 > AUDIO > Sound effects boost, HW_SFXBOOST)
`mix_one` (spu.c) multiplica la mezcla de efectos (voces del SPU, ya con los volumenes del juego) por +0..24 dB (pasos de 3) y
pasa el resultado por el limitador suave de la musica (sin recortes bruscos). Se aplica despues de medir el nivel de los efectos
para la nivelacion de la musica, de modo que subir los efectos NO sube la musica.

## Reinicio de efectos personalizados (sounds/restart.txt)
`sfx_rules_load` / `sfx_retrigger` (spu.c): al activarse una voz (keyon) se aplican las reglas de `sounds/restart.txt`:
`restart NOMBRE...` corta la voz anterior del mismo efecto (mismo hash del index) y `on DISPARADOR... -> OBJETIVO...` pone
`rpos = 0` en las voces WAV objetivo que esten sonando. `HW_SFXLOG=2` escribe cada efecto con su hora para descubrir los nombres.

## Diagnostico de animaciones (actualizado)
En carrera `FUN_80068874(dt)` (update+dibujo del cuadro) y `FUN_80068540` (dibujo por jugador/ventana) se ejecutan 600 veces por
cada 300 vblanks (2 por vblank) segun el perfil. `HW_ANIMTRACE=1` (hook_FrameUpdate) imprime cuantas llamadas hay por segundo REAL,
los vblanks transcurridos y el dt que recibe el juego; `HW_FUNCPROFILE=1` imprime tambien los segundos reales de cada ventana.

## Musica personalizada al terminar una cancion (F1 > AUDIO > Custom music: when a song ends, HW_MUSICEND)
`music_next` / `music_tell_game` (spu.c): 0 = repetir (antes), 1 = aleatoria (bolsa: no se repite ninguna hasta que sonaron todas,
y la ultima no se repite al empezar bolsa nueva), 2 = siguiente. Al cambiar de cancion se escriben en la RAM del juego SONG_IDX
(0x800d11a0), la cancion actual (0x800d2484) y las posiciones inicio/fin (0x800d2470/74) para que el juego sepa cual suena (sin
llamar a funciones del juego desde el mezclador). Por defecto: aleatoria.

## Resultado del perfil de carrera (log del usuario)
`FUN_80068874` se llama 2 veces por vblank (120/s reales): una con dt = 0 ms y otra con dt ~ 17 ms; nunca dt = 33 ms. La logica
avanza a 60 Hz de verdad (dt de 17 ms cada vblank); las llamadas con dt = 0 son pasadas extra (CPU 4x) que solo redibujan.
Por tanto las animaciones a 30 FPS de autos/niveles son datos con fotogramas a 30 Hz (o un reloj propio de animacion), no el bucle
del juego. La logica de la carrera cuelga de punteros en 0x8012fd40.. (hook_FrameUpdate los anota en el log al cambiar).

## Coches: formato <NOMBRE>CAR y tools/cartool.py
Ver la cabecera de `tools/cartool.py` (formato deducido y validado leyendo los 41 coches sin errores). Resumen: un cuerpo + 4 partes
de rueda rigidas (sin esqueleto ni pesos), vertices int16 (x ancho, y largo, z alto) de 8 bytes, poligonos de 20 bytes (quads;
los triangulos repiten el ultimo vertice) con indices de 1 byte (max. 256 vertices por parte) y UV en bytes sobre la textura de
256x128 con paleta de 256 colores (<NOMBRE>TIM). `<NOMBRE>BMF` = cabecera de 5 secciones (la primera es el CAR completo, mas 4
secciones sin descifrar), `<NOMBRE>SHD` = 2112 bytes (sombra). Presupuesto real de los coches originales: 181-281 vertices y
208-416 poligonos en total (cuerpo 77-167 vertices / 112-288 poligonos).
`python tools/cartool.py info gamedata/CCCPSX.BIG` y `... obj gamedata/CCCPSX.BIG DEORA deora.obj`.
Pistas (WLD, GLM, SCP, BLD, GLB, WLB, DLW por nivel) y la tabla de coches del EXE: sin analizar todavia.

Fuente incorporada y nombres dinámicos: [FUENTE_INTEGRADA.md](FUENTE_INTEGRADA.md).

Fuente HD en mayúsculas: [FUENTE_HD.md](FUENTE_HD.md).

Bitmap HD estilizado: [BITMAP_ESTILIZADO.md](BITMAP_ESTILIZADO.md).

Corrección de proporciones de la fuente: [CORRECCION_ESTILO_FUENTE.md](CORRECCION_ESTILO_FUENTE.md).

## Mapas convertidos: continuación

Consulta MAPAS_OPTIMIZADOS.md para la precarga completa, GLB, corrección de profundidad por origen y mediciones. Incluye los cambios de autos/IA, fuentes e ítems de la entrega anterior.
