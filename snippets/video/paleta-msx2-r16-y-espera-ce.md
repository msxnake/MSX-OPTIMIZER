---
nombre: Cargar la paleta MSX2 con R#16 y esperar al VDP leyendo S#2
categoria: video
sistemas: [MSX2, MSX2+]
origen: Bubble Bobble (Taito, 1987, MSX2), banco 4 (en 6000h): paleta 685Ch, espera 690Bh, leer S#n 68FBh
ciclos: ~1.400 T las 16 entradas (+ espera de CE)
tamano: 36 bytes paleta + 31 bytes espera/lectura de estado
etiquetas: [paleta, vdp, msx2, r16, s2, estado-vdp]
sustituye_bios: SETPLT (SUBROM 014Dh) y VDPSTA (0131h)
---

# Cargar la paleta MSX2 con R#16 y esperar al VDP leyendo S#2

## Descripción
Casi todo Bubble Bobble usa la BIOS para la VRAM, pero las operaciones solo
de MSX2 (paleta, direcciones de 17 bits con R#14) las hace a mano. Para la
paleta pone R#16 = 0 y escribe los 16 colores seguidos (2 bytes cada uno) en
el puerto de paleta: el VDP incrementa solo el índice. Antes de tocar el VDP
espera a que termine cualquier comando en curso leyendo S#2, y después
**deja R#15 = 0** para que la ISR de la BIOS siga leyendo S#0.

Los puertos salen de los bytes 0006h/0007h de la BIOS, como en
[puertos-vdp-desde-bios](../bios/puertos-vdp-desde-bios.md) (HYPE).

## Rutina
```asm
; Entrada: HL = 32 bytes de paleta (0RRR0BBB, 00000GGG por color)
; Modifica: AF, BC, HL
CargaPaleta:
        di
        call EsperaCE
        ld   a,(0007h)        ; puerto de escritura VDP (98h)
        inc  a
        ld   c,a              ; C = 99h
        xor  a
        ld   b,a              ; B = índice = 0
        out  (c),a            ; dato: 0
        ld   a,80h+16
        out  (c),a            ; -> R#16 = 0
        inc  c                ; C = 9Ah, puerto de paleta
.color: ld   a,(hl)
        out  (c),a            ; rojo/azul
        inc  hl
        ld   a,(hl)
        out  (c),a            ; verde (el índice avanza solo)
        inc  hl
        inc  b
        ld   a,b
        cp   16
        jp   nz,.color
        ei
        ret

; Espera a que el VDP termine un comando (S#2 bit 0 = CE).
EsperaCE:
        ld   a,2
        call LeeEstado
        and  1
        jp   nz,EsperaCE
        xor  a                ; volver a R#15 = 0
        jp   LeeEstado

; Lee S#n. Entrada: A = n. Salida: A = estado. Con interrupciones cortadas.
LeeEstado:
        push bc
        ld   bc,(0006h)       ; C = puerto de lectura (98h)
        inc  c                ; 99h
        out  (c),a
        ld   a,80h+15
        out  (c),a            ; R#15 = n
        in   a,(c)
        pop  bc
        ret
```

## Explicación
- Escribir en R#16 fija el índice de paleta; cada dos escrituras en el puerto
  de paleta (9Ah) el índice sube solo, así que se cargan los 16 colores sin
  volver a tocar R#16.
- `ld bc,(0006h)` carga a la vez el puerto de lectura (C) y el de escritura
  (B). `OUT (C)` permite usar un puerto que no se conoce al ensamblar.
- `EsperaCE` es reutilizada por todas las rutinas de VDP del juego. Cuando
  termina vuelve a poner R#15 = 0: la ISR de la BIOS lee el puerto 99h
  suponiendo que da S#0.

## Coste
Bucle por color: `ld a,(hl)` 8 + `out (c),a` 14 + `inc hl` 7 + lo mismo otra
vez + `inc b` 5 + `ld a,b` 5 + `cp` 8 + `jp` 11 ≈ 87 T; 16 colores ≈ 1.400 T.
Con `OTIR` (B = 32, C = 9Ah) serían 32 × 23 ≈ 740 T y 5 bytes. SETPLT de la
SUBROM escribe un solo color por llamada y además cambia de slot.

## Excepciones
- `LeeEstado` con A = 0 lee S#0 y **borra el indicador de interrupción de
  cuadro**. Si el VBlank llega con las interrupciones cortadas justo antes,
  esa interrupción se pierde. Mejor dejar R#15 = 0 sin leer:
  escribir solo el `out` de R#15.
- No hace falta esperar a CE para cambiar la paleta; el juego lo hace porque
  usa la misma entrada para todas sus rutinas de VDP.
- Solo MSX2 o superior: en MSX1 los puertos 9Ah y R#16 no existen.

## A favor
- Sin SUBROM ni cambios de slot.
- Portable a VDPs en otros puertos gracias a 0006h/0007h.

## En contra
- Bucle con contador en B y `cp` cuando bastaría `OTIR`.
- La lectura final de S#0 puede comerse una interrupción.

## Alternativas
```asm
        ; misma carga con OTIR (C = puerto de paleta, B = 32 bytes)
        ld   b,32
        otir
```
`OTIR` es seguro aquí: el puerto de paleta no tiene límite de velocidad como
la VRAM en MSX1.

## Referencias
- Registros R#15, R#16 y puerto de paleta, MSX2 Technical Handbook, capítulo 4:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter4a.md
