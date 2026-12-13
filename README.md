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
  general/        Lo que no encaja en las anteriores
juegos/
  <juego>.md      Ficha del juego estudiado con enlaces a sus snippets
plantillas/
  snippet.md      Plantilla para crear un snippet nuevo
  juego.md        Plantilla para la ficha de un juego
```

Nombre de archivo de un snippet: `snippets/<categoria>/<nombre-en-kebab>.md`.

## Sistemas

Cada snippet indica en qué máquinas funciona: `MSX1`, `MSX2`, `MSX2+`, `turbo R`.
