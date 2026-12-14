# MSX-OPTIMIZER

Colección de rutinas en ensamblador Z80 para MSX, MSX2 y MSX2+ descubiertas
estudiando el desensamblado de juegos comerciales en formato `.rom`.

Cada rutina se documenta como un **snippet**: nombre, descripción, código asm,
explicación línea a línea, excepciones y pros/contras.

## Regla importante

**Este repositorio nunca contiene ROMs ni desensamblados completos.**
Las ROMs se estudian fuera del repo y se borran al terminar. Aquí solo hay
fragmentos cortos, comentados y reescritos con fines de estudio.
El `.gitignore` bloquea `*.rom`, imágenes de disco/cinta y carpetas de trabajo.

## Estructura

```
snippets/
  video/          VDP: VRAM, paletas, scroll, modos de pantalla
  sprites/        Tabla de atributos, multiplexado, colisiones
  sonido/         PSG (AY-3-8910), SCC, FM
  entrada/        Teclado, joystick, ratón
  memoria/        Mappers, slots, copias de bloques
  matematicas/    Multiplicación, división, aleatorios, tablas
  descompresion/  RLE, LZ y otros formatos de datos
  bios/           Sustitutos rápidos de la BIOS y uso de la página 0
                  (0000h-3FFFh) con RAM o con la propia ROM
  general/        Lo que no encaja en las anteriores
juegos/
  <juego>.md      Ficha del juego estudiado con enlaces a sus snippets
guias/
  <tema>.md       Guías que comparan técnicas de varios juegos
                  (p. ej. coste por sprite y por bala)
plantillas/
  snippet.md      Plantilla para crear un snippet nuevo
  juego.md        Plantilla para la ficha de un juego
```

Nombre de archivo de un snippet: `snippets/<categoria>/<nombre-en-kebab>.md`.

## Sistemas

Cada snippet indica en qué máquinas funciona: `MSX1`, `MSX2`, `MSX2+`, `turbo R`.

## Sin BIOS

Muchos juegos evitan la BIOS (llamadas lentas, cambios de slot, `EI` implícitos)
y escriben sus propias rutinas. Algunos además conmutan la página 0
(0000h-3FFFh) a RAM o a la propia ROM para tener ahí su vector de interrupción
`RST 38h` y sus rutinas. Los snippets de `snippets/bios/` documentan qué rutina
de la BIOS sustituyen, cuánto ganan y qué hay que preparar (slots, `H.TIMI`,
vuelta a la BIOS si hace falta).

## Fuentes de referencia

Cada snippet se contrasta, cuando existe, con:

- Foro de desarrollo de MSX Resource Center: https://www.msx.org/forum/msx-talk/development
- MSX Assembly Page de Grauw: https://map.grauw.nl/ (VDP, I/O, BIOS, rutinas rápidas)
- Wiki de msx.org (BIOS, variables de sistema, hooks): https://www.msx.org/wiki/
- Servidores de Discord de la comunidad MSX (desarrollo y ensamblador).
  Se citan por nombre de servidor y canal, ya que sus mensajes no tienen enlace público.
