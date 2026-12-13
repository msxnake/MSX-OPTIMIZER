---
nombre: Comandos del VDP MSX2 (HMMV, HMMM, LINE) con R#17 en autoincremento, sin SUBROM
categoria: video
sistemas: [MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), espera 4D4Dh, LINE 4D76h/4DA9h, rectángulo 4DDDh, HMMV 4E0Bh, HMMM 4E47h
ciclos: ~330 T por comando enviado (+ espera de CE si hay otro en marcha)
tamano: 43 bytes HMMV, 61 bytes HMMM, 41 bytes LINE, 34 bytes espera CE
etiquetas: [vdp, msx2, v9938, comandos, r17, hmmv, hmmm, line, screen5]
sustituye_bios: rutinas de la SUBROM (BLTVV, LINE/BOX de BASIC) y BIGFIL para limpiar pantalla
---

# Comandos del VDP MSX2 con R#17 en autoincremento

## Descripción
Firebird funciona en SCREEN 5 (pone el modo con CHGMOD). Para borrar
pantalla y rellenar zonas usa el comando **HMMV**, para mover bloques de una
página de VRAM a otra **HMMM** y para dibujar marcos **LINE** (cuatro líneas,
dos horizontales y dos verticales). Todos los manda igual:

1. Espera a que termine el comando anterior (S#2 bit 0, CE).
2. Escribe en **R#17** el número del primer registro (R#32 o R#36) **con el
   autoincremento activado**.
3. Manda todos los parámetros seguidos al puerto de registros indirectos
   (9Bh, el de escritura + 3), terminando con R#46 (código del comando).

No espera a que el comando acabe: el VDP trabaja solo mientras el Z80
sigue con el juego. La espera se hace antes del siguiente comando.

## Rutina
```asm
; Puertos: (0007h) = escritura de datos (98h), +1 = control (99h),
;          +3 = registros indirectos (9Bh). (0006h) = lectura (98h).

; --- Esperar a que el VDP termine (CE = S#2 bit 0) ---
EsperaCE:
        ld   a,2
        call LeeEstado
        rra                   ; CE -> acarreo
        jr   c,EsperaCE
        ret

; Lee S#A y deja R#15 = 0. Devuelve A = estado.
LeeEstado:
        push bc
        push hl
        ld   hl,(0006h)       ; L = lectura, H = escritura
        inc  h                ; H = control (99h)
        inc  l                ; L = estado  (99h)
        ld   c,h
        di
        out  (c),a
        ld   a,80h+15
        out  (c),a            ; R#15 = número de estado
        ld   c,l
        in   a,(c)
        push af
        xor  a
        ld   c,h
        out  (c),a
        ld   a,80h+15
        out  (c),a            ; R#15 = 0 otra vez
        pop  af
        pop  hl
        pop  bc
        ei
        ret

; --- HMMV: rellenar un rectángulo con un byte (2 píxeles en SCREEN 5) ---
; Entrada: H = X, L = Y (bits 0-7), D = Y alta (página), B = ancho, C = alto
;          (0 = 256 en ambos), A = byte de color
HMMV:
        ex   af,af'
        call EsperaCE
        push bc
        ld   a,(0007h)
        inc  a
        ld   c,a              ; C = 99h
        ld   a,36             ; primer registro: R#36 (DX)
        di
        out  (c),a
        ld   a,80h+17
        out  (c),a            ; R#17 = 36, bit 7 = 0: autoincremento
        inc  c
        inc  c                ; C = 9Bh
        out  (c),h            ; R#36 DX bajo
        xor  a
        out  (c),a            ; R#37 DX alto = 0
        out  (c),l            ; R#38 DY bajo
        out  (c),d            ; R#39 DY alto (página)
        pop  hl               ; H = ancho, L = alto
        out  (c),h            ; R#40 NX bajo
        cp   h
        jr   nz,.nx
        inc  a                ; ancho 0 -> NX = 256
.nx:    out  (c),a            ; R#41 NX alto
        xor  a
        out  (c),l            ; R#42 NY bajo
        cp   l
        jr   nz,.ny
        inc  a
.ny:    out  (c),a            ; R#43 NY alto
        ex   af,af'
        out  (c),a            ; R#44 CLR
        xor  a
        out  (c),a            ; R#45 ARG = 0
        ld   a,0C0h
        out  (c),a            ; R#46 = HMMV: arranca
        ei
        ret

; --- HMMM: copiar un rectángulo de VRAM a VRAM ---
; Entrada: H = SX, L = SY, D = DX, E = DY, B = ancho, C = alto,
;          A = páginas: bits 1-0 origen, bits 3-2 destino
HMMM:
        ex   af,af'
        call EsperaCE
        push bc
        ld   a,(0007h)
        inc  a
        ld   c,a
        ld   a,32             ; primer registro: R#32 (SX)
        di
        out  (c),a
        ld   a,80h+17
        out  (c),a
        inc  c
        inc  c
        out  (c),h            ; R#32 SX
        xor  a
        out  (c),a            ; R#33
        out  (c),l            ; R#34 SY bajo
        ex   af,af'
        ld   l,a
        and  3
        out  (c),a            ; R#35 SY alto = página origen
        out  (c),d            ; R#36 DX
        xor  a
        out  (c),a            ; R#37
        out  (c),e            ; R#38 DY bajo
        ld   a,l
        rra
        rra
        and  3
        out  (c),a            ; R#39 DY alto = página destino
        pop  hl
        out  (c),h            ; R#40 NX
        xor  a
        out  (c),a            ; R#41
        out  (c),l            ; R#42 NY
        out  (c),a            ; R#43
        out  (c),a            ; R#44 (CLR, no se usa)
        out  (c),a            ; R#45 ARG = 0
        ld   a,0D0h
        out  (c),a            ; R#46 = HMMM
        ei
        ret

; --- LINE horizontal (o vertical con ARG = 1) ---
; Entrada: H = X, L = Y, B = longitud, C = color
LineaH:
        call EsperaCE
        push bc
        ld   a,(0007h)
        inc  a
        ld   c,a
        ld   a,36
        di
        out  (c),a
        ld   a,80h+17
        out  (c),a
        inc  c
        inc  c
        out  (c),h            ; R#36 DX
        xor  a
        out  (c),a
        out  (c),l            ; R#38 DY
        out  (c),a
        pop  hl
        dec  h
        out  (c),h            ; R#40 MAJ = longitud - 1
        xor  a
        out  (c),a
        out  (c),a            ; R#42 MIN = 0: línea recta
        out  (c),a
        out  (c),l            ; R#44 color
        out  (c),a            ; R#45 ARG: bit 0 = 0 eje mayor X (1 = vertical)
        ld   a,70h
        out  (c),a            ; R#46 = LINE, operación IMP
        ei
        ret
```

## Explicación
- **R#17**: su valor es el registro al que irá el siguiente byte del puerto
  9Bh. Con el bit 7 a 0 el VDP incrementa R#17 tras cada byte, así una sola
  selección vale para los 11-15 registros del comando.
- `HL = (0006h)` carga a la vez los dos puertos de la BIOS (lectura en L,
  escritura en H) para sacar el de control y el de estado.
- **Ancho/alto 0 = 256**: `XOR A / CP H / JR NZ / INC A` pone a 1 el byte
  alto solo cuando el bajo es 0. Permite borrar una página entera (256×256)
  con B = C = 0. Firebird borra así la pantalla: HL = 0, BC = 0, A = 00h o
  FFh.
- HMMM empaqueta las dos páginas en A (2 bits cada una): con 4 páginas en
  SCREEN 5 (128 KB de VRAM) basta.
- **R#15 = 0 al salir de LeeEstado**: el juego corre dentro de la
  interrupción con `EI` ([juego-en-h-timi-logica-a-30hz-musica-a-60hz](../bios/juego-en-h-timi-logica-a-30hz-musica-a-60hz.md)),
  y la ISR de la BIOS lee el estado que marque R#15. Si se quedara en 2,
  la BIOS leería S#2 en lugar de S#0 y no borraría la interrupción.
- **Todo entre `DI` y `EI`**: una interrupción entre dos `OUT` al puerto 99h
  desordenaría el par valor/registro.

## Coste
- Unos 15 `OUT (C),r` (14 T cada uno) más la preparación: ~330 T por
  comando, de los que el Z80 vuelve enseguida.
- Una página entera de SCREEN 5 (32 KB) la borra el VDP con HMMV sin usar
  la CPU. Desde el Z80, con un bucle `OUT (C),A` + `DJNZ` (~28 T por
  byte), serían ~900.000 T: unos 15 cuadros con la CPU ocupada.
- Frente a la SUBROM (BLTVV, rutinas de BASIC): se evita CALSLT/EXTROM,
  que cuesta cientos de T solo en el cambio de slot.

## Excepciones
- Se espera CE **antes** de mandar, no después: si justo después se lee o
  escribe VRAM desde el Z80 hay que saber que un comando puede estar en
  marcha (el V9938 lo permite, pero ambos se ralentizan).
- Las coordenadas de HMMV/HMMM en SCREEN 5 se redondean a píxeles pares
  (se trabaja por bytes).
- LINE con MIN = 0 solo dibuja rectas horizontales o verticales; para
  diagonales hay que calcular MAJ/MIN y los bits DIX/DIY de ARG.
- MSX1 no tiene comandos de VDP.

## A favor
- La CPU queda libre mientras el VDP rellena o copia.
- Sin SUBROM ni cambios de slot.
- La misma plantilla vale para cualquier comando (LMMV, YMMM, PSET...).

## En contra
- El tiempo del comando depende del modo, de los sprites y de si la
  pantalla está activa: no es fijo.
- Hay que tener en cuenta R#15 y las interrupciones en todas las rutinas.

## Alternativas
- Mandar los parámetros desde una tabla en RAM con `OTIR` de 15 bytes
  (como en las rutinas de Grauw): más corto si los parámetros ya están
  preparados; Firebird los saca de registros, que es más cómodo para
  llamadas sueltas.
- Esperar CE con el sondeo de S#2 en un bucle sin `CALL` (ver
  [paleta-msx2-r16-y-espera-ce](paleta-msx2-r16-y-espera-ce.md), de
  Bubble Bobble, que hace lo mismo).

## Referencias
- V9938 Technical Data Book (registros R#32-R#46, comandos):
  https://map.grauw.nl/resources/video/v9938/v9938.xhtml
- MSX Assembly Page, tutorial del VDP:
  https://map.grauw.nl/articles/vdp_tut.php
- MSX2 Technical Handbook, capítulo 4, segunda parte (comandos del VDP):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Chapter4b.html
