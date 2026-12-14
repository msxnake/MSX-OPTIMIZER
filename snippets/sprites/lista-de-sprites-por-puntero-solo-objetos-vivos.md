---
nombre: SAT reconstruida cada cuadro con un puntero de escritura (solo objetos vivos)
categoria: sprites
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 445Fh (bucle de objetos), 48B8h (emisión), 772Fh (variante)
ciclos: ~220 T por sprite emitido (con CALL); 0 T de SAT por ranura vacía
tamano: ~25 bytes la emisión, ~6 el cierre
etiquetas: [sprites, SAT, objetos, balas, ldir, puntero, alineado-256]
sustituye_bios: ""
---

# SAT reconstruida cada cuadro con un puntero de escritura

## Descripción
Zanac no tiene sprites "asignados" a cada objeto. Cada cuadro, al empezar el
bucle de objetos, pone un puntero al principio de la copia de la SAT en RAM
(E000h). Cada objeto vivo que se dibuja **añade** sus 4 bytes en la posición
del puntero y lo avanza. Al acabar, el byte bajo del puntero es directamente
el número de bytes de SAT en uso, y la ISR envía solo esos bytes y un D0h.
Una bala muerta no cuesta nada en la SAT ni en el volcado a VRAM.

## Rutina
```asm
; RAM:  SATRAM  = E000h (alineada a 256: el byte bajo del puntero es el tamaño)
;       SATPTR  = E122h (puntero de escritura, 2 bytes)
;       SATLEN  = E11Fh (bytes en uso, lo lee la ISR)
; Ranura de objeto (32 bytes): +0 tipo, +1 Y, +2 X, +3 patrón, +4 color, ...
;   El orden Y,X,patrón,color es el mismo que el de la SAT: se copia tal cual.

ActualizarObjetos:
        ld      hl,SATRAM
        ld      (SATPTR),hl     ; SAT vacía al empezar el cuadro
        ld      b,26            ; ranuras
        ld      ix,OBJETOS      ; E300h
.bucle: push    bc
        ld      a,(ix+0)
        or      a
        jp      z,.sig          ; ranura libre: ni lógica ni sprite
        ; ... despacho por tipo (tabla de saltos); la rutina del tipo
        ;     termina saltando a EmitirSprite ...
.sig:   ld      bc,32
        add     ix,bc
        pop     bc
        djnz    .bucle
        ld      a,(SATPTR)      ; byte bajo = nº de bytes escritos
        ld      (SATLEN),a
        ret

; Añade el sprite del objeto IX a la SAT en RAM
EmitirSprite:
        ld      hl,(SATPTR)
        push    ix
        pop     de
        inc     de              ; DE -> +1 (Y)
        ld      a,(de)
        sub     17              ; ajuste de Y (línea -1 del VDP y sprite 16x16)
        ld      (hl),a
        ex      de,hl
        inc     hl              ; HL -> +2 (X) en el objeto
        inc     de              ; DE -> siguiente byte de la SAT
        ld      bc,3
        ldir                    ; X, patrón, color
        ld      (SATPTR),de
        ret
```

Variante de 772Fh para un objeto de dos sprites: escribe el segundo a mano
(Y-15, X, patrón fijo 3Ch, color 81h con bit EC) sin `LDIR`.

## Explicación
- **Puntero que avanza**: no hay índice de sprite por objeto. El orden de la
  SAT es el orden de las ranuras, así que el jugador (ranura 0) siempre es
  el sprite 0 y tiene prioridad sobre balas y enemigos.
- **Tamaño gratis**: como SATRAM empieza en una dirección múltiplo de 256,
  `ld a,(SATPTR)` da el número de bytes sin restar nada. La ISR hace
  `ld b,a` y envía B bytes con `OUTI` (ver el snippet de volcado con
  rotación del 5º sprite).
- **Mismo orden que la SAT**: los bytes +1..+4 del objeto son Y, X, patrón y
  color. La emisión es un `LDIR` de 3 bytes, sin reordenar nada.
- **Terminador**: tras los bytes en uso la ISR envía D0h. Los sprites que
  sobran no hay que ocultarlos uno a uno.

## Coste
Emisión (T-states con la espera M1 del MSX): `CALL` 18 + `LD HL,(nn)` 17 +
`PUSH IX` 17 + `POP DE` 11 + `INC DE` 7 + `LD A,(DE)` 8 + `SUB n` 8 +
`LD (HL),A` 8 + `EX DE,HL` 5 + 2×`INC` 14 + `LD BC,nn` 11 + `LDIR` de 3
bytes 23+23+18 + `LD (nn),DE` 22 + `RET` 11 ≈ **220 T** por sprite.
Se puede bajar a ~150 T (ver Alternativas). Lo que importa: una
ranura vacía no gasta SAT ni `OUTI`, y la ISR envía 4 bytes por sprite vivo
en vez de los 128 de la SAT completa.

## Excepciones
- La ISR no debe enviar la SAT mientras el bucle la está escribiendo: Zanac
  lo evita copiando SATLEN solo al final del bucle (la ISR lee SATLEN, no
  SATPTR). Si la ISR llega a mitad, envía la SAT anterior con su longitud,
  aunque algunos bytes ya sean del cuadro nuevo. Para evitarlo del todo,
  usar doble búfer (dos SATRAM).
- Máximo 32 sprites (128 bytes). En el código de emisión de Zanac no hay
  comprobación de desbordamiento: confía en que 26 ranuras (alguna con dos
  sprites) no llenen la tabla. Si tu juego puede pasar de 32, compara el
  byte bajo del puntero con 128 antes de escribir.
- En MSX2 (sprites modo 2) el terminador es D8h, no D0h.

## A favor
- El coste de la SAT es proporcional a lo que hay en pantalla, no al tamaño
  de la tabla.
- Sin gestión de sprites libres: no hay que reservar ni liberar nada.
- La prioridad sale sola del orden de las ranuras.

## En contra
- El índice de sprite de un objeto cambia de un cuadro a otro: no sirve si
  el juego usa la colisión de sprites del VDP (S#0 bit 5) para saber quién
  chocó, ni para sprites de dos capas en MSX2 con bit CC, que tienen que
  ir juntos y en orden.
- La SAT se reescribe entera cada cuadro aunque nada se mueva.

## Alternativas
- Cambiar `LD BC,3` + `LDIR` (75 T) por tres `LDI` (3×18 = 54 T) y guardar
  el puntero en un registro que el bucle no use (DE' con `EXX`, o IY) en
  vez de en memoria (ahorra `LD HL,(nn)` + `LD (nn),DE`, 39 T): ~150 T.
- [SAT como pool persistente](sat-pool-persistente-con-marcador-en-y.md)
  (Firebird): cada objeto tiene sus sprites fijos; mejor para MSX2 y
  sprites de dos capas.
