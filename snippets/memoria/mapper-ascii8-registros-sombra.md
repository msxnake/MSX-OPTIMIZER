---
nombre: Mapper ASCII8 con registros sombra en RAM y cambio de banco desde la ISR
categoria: memoria
sistemas: [MSX1, MSX2, MSX2+]
origen: Bubble Bobble (Taito, 1987, MSX2), INIT 406Bh-4113h, ISR 42E8h-4305h
ciclos: cambiar banco 26 T (13 + 13); restaurar dos páginas 52 T
tamano: 6 bytes por cambio, 12 bytes para restaurar
etiquetas: [mapper, ascii8, megarom, bancos, interrupciones]
sustituye_bios:
---

# Mapper ASCII8 con registros sombra en RAM

## Descripción
Bubble Bobble es una MegaROM de 128 KB con mapper ASCII8 (16 bancos de 8 KB).
Deja fijo el banco 0 en 4000h-5FFFh (código común y tabla de saltos) y cambia
las otras tres ventanas. Cada vez que escribe en un registro del mapper
guarda también el número de banco en una variable de RAM. Los registros del
mapper no se pueden leer, así que esas copias ("sombras") son la única forma
de saber qué hay mapeado. La ISR las usa para poner los bancos de la música,
llamar al reproductor y **dejar los bancos como estaban**.

## Rutina
```asm
; Registros ASCII8 (el juego escribe al final de cada zona):
MAP6000 equ 6FF8h   ; zona 6800h-6FFFh -> ventana 6000h-7FFFh
MAP8000 equ 77F8h   ; zona 7000h-77FFh -> ventana 8000h-9FFFh
MAPA000 equ 7FF8h   ; zona 7800h-7FFFh -> ventana A000h-BFFFh
SOM6000 equ 0E488h
SOM8000 equ 0E489h
SOMA000 equ 0E48Ah

; --- Cambio de banco en el código normal ---
; Entrada: A = banco
PonBancoA000:
        ld   (SOMA000),a      ; primero la sombra (ver Excepciones)
        ld   (MAPA000),a
        ret

; --- En la ISR: música en bancos 14/15 y vuelta atrás ---
        ld   a,14
        ld   (MAP8000),a      ; sin tocar la sombra
        ld   a,15
        ld   (MAPA000),a
        call Reproductor      ; código y datos de música en 8000h-BFFFh
        ld   a,(SOM8000)
        ld   (MAP8000),a      ; restaurar lo que tenía el juego
        ld   a,(SOMA000)
        ld   (MAPA000),a
```

## Explicación
- En la ISR los bancos de música se ponen **sin** actualizar la sombra: la
  sombra sigue diciendo lo que quiere el código interrumpido, y al acabar
  basta con copiarla de vuelta al mapper.
- Las llamadas entre bancos pasan por la ventana fija: el juego pone en
  4010h un `JR` al INIT seguido de una tabla de `JP` (4012h-4053h) con las
  rutinas comunes (efectos de sonido, VRAM, paleta), de modo que cualquier
  banco las llama en una dirección fija.
- Escribir en 6FF8h, 77F8h y 7FF8h (y no en 6800h/7000h/7800h) da igual en un
  ASCII8 real porque decodifica toda la zona de 2 KB.

## Coste
Un cambio con sombra: `ld (nn),a` 14 × 2 = 28 T y 6 bytes. Restaurar dos
ventanas: 2 × (`ld a,(nn)` 14 + `ld (nn),a` 14) = 56 T.

## Excepciones
- **Orden sombra/mapper**: el juego escribe primero el mapper y después la
  sombra. Si la interrupción llegara entre las dos instrucciones, la ISR
  restauraría el banco viejo. En Bubble Bobble no pasa porque todo el código
  que cambia bancos corre dentro de la ISR con la bandera anti-reentrada
  puesta (ver
  [juego-dentro-de-h-keyi-con-anti-reentrada](../bios/juego-dentro-de-h-keyi-con-anti-reentrada.md)).
  En un juego con bucle principal normal hay que escribir **primero la
  sombra**, o hacerlo con `DI`.
- La ISR debe restaurar los bancos antes de cualquier `EI`.
- ASCII8 en 4000h-5FFFh también es conmutable (6000h-67FFh); si se cambia,
  la ISR del juego (que está en esa ventana) desaparece.

## A favor
- Barato y sin `DI/EI` en el código normal.
- La ISR puede usar 16 KB de ROM propios (música) sin coordinarse con el
  código interrumpido.

## En contra
- Hay que acordarse de actualizar la sombra en todos los cambios.
- Un error deja el juego con el banco equivocado de forma intermitente.

## Alternativas
- Guardar la sombra en la pila dentro de la ISR (`ld a,(SOM) / push af`) si
  la ISR anida cambios de banco.
- En mappers Konami (sin SCC) la ventana 4000h es fija por hardware, lo que
  evita perder la ISR por error.

## Referencias
- Descripción de los mappers ASCII8/ASCII16/Konami (wiki de MSX Resource
  Center): https://www.msx.org/wiki/MegaROM_Mappers
