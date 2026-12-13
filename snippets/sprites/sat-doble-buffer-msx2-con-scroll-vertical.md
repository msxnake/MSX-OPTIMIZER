---
nombre: Doble búfer de la SAT en MSX2 (sprites modo 2) con rotación, compensación del scroll vertical y sin Y=216
categoria: sprites
sistemas: [MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), cambio 4B4Dh, volcado 4B7Ah-4BDFh, llamadas en 5C3Fh y 5CA5h
ciclos: ~4.500 T la SAT (32 sprites) + ~11.000 T la tabla de colores (512 bytes)
tamano: ~110 bytes
etiquetas: [sprites, SAT, msx2, doble-bufer, parpadeo, scroll, r23, r5, outi]
sustituye_bios: LDIRVM (005Ch) para la SAT
---

# Doble búfer de la SAT en MSX2 con rotación y scroll vertical

## Descripción
En sprites modo 2 (SCREEN 4 en adelante) cada sprite tiene 4 bytes en la
tabla de atributos (SAT) y 16 bytes de color en la tabla de colores, que
está siempre 512 bytes antes. Firebird tiene **dos juegos de tablas** en
VRAM y cambia cuál se ve escribiendo R#5. El juego escribe en la que no se
ve y la muestra al principio de la siguiente pasada, a la vez que cambia el
scroll (R#23). Al copiar:

- **Rota el orden** de los sprites por parejas en cada pasada, para que el
  parpadeo por más de 8 sprites en una línea se reparta (como Zanac en
  MSX1, [volcado-sat-con-rotacion-5o-sprite](volcado-sat-con-rotacion-5o-sprite.md),
  pero siempre, no solo cuando hay 5º sprite).
- **Suma el scroll vertical** a la Y de cada sprite: en el V9938 R#23 también
  desplaza los sprites, y así se quedan quietos en pantalla.
- **Evita Y = 216 (D8h)**: en modo 2 ese valor oculta ese sprite y todos los
  siguientes. Si la suma da D8h, pone D9h.

## Rutina
```asm
SCROLL  equ 0C385h      ; valor de R#23 de esta pasada
ROT     equ 0C10Fh      ; desplazamiento de rotación (múltiplo de 8)
DST_SAT equ 0C132h      ; dirección VRAM de la SAT oculta
DST_COL equ 0C134h      ; dirección VRAM de su tabla de colores
ATR_RAM equ 0E600h      ; 32 sprites x 4 bytes (Y, X, patrón, sin uso)
COL_RAM equ 0E400h      ; 32 sprites x 16 bytes de color

; --- Al principio de la pasada: mostrar la SAT escrita en la anterior ---
CambiaSAT:
        ld   hl,(DST_COL)
        bit  2,h              ; ¿escribíamos en F400h/F600h?
        jr   z,.otra
        ld   hl,0F200h        ; ahora se escribirá en F200h/F000h...
        ld   (DST_SAT),hl
        ld   hl,0F000h
        ld   (DST_COL),hl
        ld   bc,0EF05h        ; ...y se muestra F600h: R#5 = EFh
        jp   0047h            ; WRTVDP (actualiza RG5SAV)
.otra:  ld   hl,0F600h
        ld   (DST_SAT),hl
        ld   hl,0F400h
        ld   (DST_COL),hl
        ld   bc,0E705h        ; se muestra F200h: R#5 = E7h
        jp   0047h

; --- Al final de la pasada: copiar colores y atributos a la tabla oculta ---
VuelcaSAT:
        ld   hl,ROT
        ld   a,(hl)
        add  a,68h            ; avanzar 13 parejas cada pasada
        and  78h              ; 16 parejas de 8 bytes
        ld   (hl),a
        ld   a,(0007h)
        ld   c,a              ; C = puerto de datos del VDP
        call VuelcaColores
        ld   hl,(DST_SAT)
        call PonDirEscritura  ; R#14 + dirección (con DI/EI)
        ld   a,(ROT)
        ld   d,16             ; 16 parejas = 32 sprites
        ld   h,0E6h           ; parte alta de ATR_RAM
.par:   ld   l,a
        ex   af,af'
        ld   a,(SCROLL)
        ld   e,a
        add  a,(hl)           ; Y + scroll
        cp   0D8h
        jr   nz,.y1
        inc  a                ; nunca 216
.y1:    out  (c),a
        inc  hl
        outi                  ; X
        outi                  ; patrón
        outi                  ; 4º byte
        ld   a,e
        add  a,(hl)           ; segundo sprite de la pareja
        cp   0D8h
        jr   nz,.y2
        inc  a
.y2:    out  (c),a
        inc  hl
        outi
        outi
        outi
        ex   af,af'
        add  a,48h            ; siguiente pareja: +9 (impar: recorre las 16)
        and  78h
        dec  d
        jr   nz,.par
        ret

VuelcaColores:
        ld   hl,(DST_COL)
        call PonDirEscritura
        ld   a,(ROT)
        ld   d,16
        add  a,a              ; ROT*2
.par:   ld   h,72h            ; (E400h / 2) >> 8
        ld   l,a
        add  hl,hl            ; HL = E400h + ROT*4 = 32 bytes por pareja
        ld   b,32
        otir
        add  a,90h            ; misma permutación que los atributos (48h*2)
        dec  d
        jr   nz,.par
        ret
```

## Explicación
- **R#5 en modo 2**: la SAT está en `R#5 × 80h` con los bits 9-7 forzados a
  1, más R#11 para los bits altos (aquí R#11 = 1, A15 = 1). EFh da F600h y
  E7h da F200h; las tablas de colores van 200h antes (F400h y F000h).
- **El bit 2 de H** distingue F4xxh de F0xxh: una sola comprobación para
  saber qué juego de tablas toca.
- **Rotación**: las 16 parejas son posiciones 0, 8, ..., 78h dentro de
  ATR_RAM. Empieza en ROT y avanza 48h (9 parejas) con `AND 78h`. Como 9 es
  impar y 16 potencia de 2, recorre las 16 sin repetir. ROT avanza 68h (13
  parejas) cada pasada, así el sprite que va primero cambia siempre.
- Los colores se copian **con la misma permutación** (el doble de
  desplazamiento porque cada pareja tiene 32 bytes de color): en modo 2 el
  color del sprite n está en la posición n de la tabla de colores.
- `H = 72h; L = ROT*2; ADD HL,HL` calcula E400h + ROT×4 sin multiplicar:
  el `ADD HL,HL` dobla a la vez la base (72h → E4h) y el desplazamiento.
- Se rota por parejas, no sprite a sprite. Lo más probable es que cada
  personaje sean dos sprites superpuestos (en MSX2 es la forma habitual de
  tener más colores, con el bit CC). Rotar por parejas mantiene juntas las
  dos capas en el orden de prioridad.

## Coste
- Atributos: ~281 T por pareja, ~4.500 T las 32 entradas (incluye la suma
  del scroll y la comprobación de D8h).
- Colores: 16 × OTIR de 32 bytes ≈ 16 × (32 × 23) ≈ 11.800 T.
- Como el juego corre a medio ritmo ([juego-en-h-timi-logica-a-30hz-musica-a-60hz](../bios/juego-en-h-timi-logica-a-30hz-musica-a-60hz.md)),
  esto se paga una vez cada dos cuadros.

## Excepciones
- `OUTI` seguidos (18 T) y `OTIR` (23 T por byte) son seguros en el
  V9938 en casi todos los modos, pero **no** en un TMS9918 (MSX1) durante
  la imagen visible, que pide ~29 T entre escrituras.
- La tabla de colores de 512 bytes se copia entera en cada pasada aunque
  no cambie: es lo que más cuesta.
- El scroll se escribe con una rutina propia que actualiza a mano la
  sombra RG23SA (FFF6h); el cambio de SAT usa WRTVDP. Los dos se escriben
  juntos al principio de la pasada, justo después de la interrupción, para
  que el VDP no muestre un cuadro con scroll nuevo y sprites viejos.

## A favor
- Nunca se ve una SAT a medio escribir: se puede tardar lo que haga falta.
- Reparto del parpadeo sin coste extra (la permutación sale gratis del
  índice).
- Sprites estables con scroll vertical por hardware.

## En contra
- Gasta el doble de VRAM para sprites (2 × 640 bytes).
- Copia los colores siempre, aunque no hayan cambiado.

## Alternativas
- Copiar solo las parejas cuyo color cambió (marcas "sucio") y ahorrarse
  la mayor parte de los 11.800 T.
- Una sola SAT escrita durante el borrado vertical, si cabe en el tiempo.

## Referencias
- V9938 Technical Data Book (sprites modo 2, R#5/R#11, Y = 216):
  https://map.grauw.nl/resources/video/v9938/v9938.xhtml
- MSX2 Technical Handbook, capítulo 4 (sprites en MSX2):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Chapter4b.html
