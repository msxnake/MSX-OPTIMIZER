---
nombre: Scroll vertical con la tabla de nombres en un buffer circular en RAM
categoria: video
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 9A79h-9AE2h (llamada desde la ISR)
ciclos: ~53 T por byte + 24 SETWRT; 576 bytes ≈ 33.000 T por actualización
tamano: ~60 bytes
etiquetas: [scroll, tabla de nombres, SCREEN 2, buffer circular, VRAM]
sustituye_bios: LDIRVM
---

# Scroll con buffer circular de la tabla de nombres

## Descripción
El área de juego de Zanac son 24 columnas × 24 filas de la tabla de nombres
(VRAM 3800h); las 8 columnas restantes son el marcador. En RAM hay una copia de
esa zona (E800h, 576 bytes) tratada como **buffer circular de filas**. Para
avanzar el scroll no se mueve ni un byte en RAM: el juego escribe la fila nueva
encima de la más antigua y adelanta un puntero de inicio (E715h) y un
contador de filas (E714h). La ISR vuelca el buffer a VRAM en dos tramos: desde
el puntero hasta el final del buffer y luego desde el principio.

El volcado solo se hace en los cuadros en que el juego lo pide (bit 0 de
E700h), así la ISR no gasta tiempo cuando no hay cambio.

## Rutina
```asm
FILAS   equ 24
ANCHO   equ 24              ; columnas del área de juego
NOMBRES equ 3800h
BUFFER  equ 0E800h          ; 24*24 bytes

VolcarScroll:
        ld      hl,FLAGS
        bit     0,(hl)          ; ¿el juego ha preparado una fila nueva?
        ret     z
        res     0,(hl)
        ld      bc,(0007h)      ; C = puerto de datos del VDP
        ld      de,(INICIO)     ; DE = fila más antigua del buffer
        ld      hl,NOMBRES
        ld      a,(OFFSET)      ; filas que ya han dado la vuelta (0..23)
        cpl
        add     a,FILAS+1       ; A = 24 - OFFSET filas en el primer tramo
        call    Tramo
        ld      a,(OFFSET)
        and     a
        ret     z               ; sin vuelta: ya está
        ld      de,BUFFER       ; segundo tramo: desde el principio
Tramo:  ld      b,a
.fila:  call    0053h           ; SETWRT HL (cada fila empieza en otra
        push    bc              ;  columna 0 de la tabla de nombres)
        ld      b,ANCHO
.byte:  ld      a,(de)
        out     (c),a
        inc     de
        djnz    .byte
        ld      bc,32
        add     hl,bc           ; siguiente fila de la pantalla
        pop     bc
        djnz    .fila
        ret
```

## Explicación
- `CPL` + `ADD A,25` calcula `24 - OFFSET` sin necesidad de `NEG`/`SUB` con
  registro libre.
- Cada fila requiere un SETWRT porque solo se escriben 24 de las 32 columnas:
  el marcador de la derecha no se toca.
- El original envuelve cada `OUT` en `DI`/`EI` porque la misma rutina se usa
  fuera de la ISR; dentro de la ISR sobra (se quitan 10 T por byte).
- El original además admite, por fila, un corte en dos piezas (tabla en
  E180h) para dejar huecos sin redibujar; se ha omitido para simplificar.

## Coste
- Por byte: `LD A,(DE)` 8 + `OUT (C),A` 14 + `INC DE` 7 + `DJNZ` 14 = 43 T
  (53 T con DI/EI como en el original).
- 576 bytes ≈ 25.000-30.500 T más 24 llamadas a SETWRT. Es más que el borrado
  vertical, pero el espaciado de más de 29 T entre escrituras lo hace seguro
  en pantalla activa del TMS9918.

## Excepciones
- Scroll por caracteres (8 píxeles). Si el juego necesita aspecto de scroll
  fino tiene que combinarlo con patrones desplazados o redefinir caracteres.
- Debe terminar antes de que el haz llegue a las filas que se están escribiendo
  para evitar tearing; Zanac lo hace desde la ISR, al principio del cuadro.

## A favor
- Avanzar el scroll cuesta O(1) en RAM: una fila nueva y un puntero.
- El marcador nunca se redibuja.
- Solo vuelca cuando hay cambio.

## En contra
- Reescribe los 576 bytes aunque solo haya entrado una fila nueva: es el
  precio de mover la imagen entera en una tabla de nombres sin registro de
  scroll (MSX1).
- Las 24 llamadas a SETWRT de la BIOS añaden coste; con escritura directa en
  99h se ahorra la llamada.

## Alternativas
- MSX2: registro R#23 (scroll vertical por hardware) y solo escribir la fila
  nueva.
- MSX2+: R#26/R#27 para scroll horizontal.
- Bucle desenrollado con 24 `OUTI` por fila desde un buffer lineal.

## Referencias
- Desensamblado propio de Zanac (9A79h-9AE2h y lectura inicial en 9AE4h).
- https://map.grauw.nl/articles/vdp_tut.php
