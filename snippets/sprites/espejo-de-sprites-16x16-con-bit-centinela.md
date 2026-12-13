---
nombre: Generar sprites 16×16 mirando al otro lado (espejo horizontal) con un bit centinela
categoria: sprites
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), 4ADAh-4B4Ch
ciclos: ~275 T por byte invertido (~8.800 T por patrón de 16×16) más leer y escribir VRAM
tamano: 19 bytes invertir 16 bytes + 32 bytes recorrer patrones
etiquetas: [sprites, espejo, invertir-bits, centinela, exx, ahorro-rom]
sustituye_bios:
---

# Sprites 16×16 en espejo con bit centinela

## Descripción
Para no guardar en la ROM los sprites mirando a izquierda y a derecha,
Firebird lee de VRAM los patrones ya cargados, los invierte en RAM y
escribe la versión espejo en otra zona de la tabla de patrones. Invertir un
byte (bit 7 ↔ bit 0, etc.) lo hace con un **bit centinela**: un 1 en A que
sale por el acarreo justo después del octavo bit, así el bucle no necesita
contador.

Un sprite de 16×16 son 32 bytes: 16 de la columna izquierda y 16 de la
derecha. Para el espejo, cada columna se invierte y además se **intercambian
las columnas**.

## Rutina
```asm
; Invertir los bits de B bytes: (HL) -> (DE)
; Entrada: HL = origen, DE = destino
; Modifica: AF, B, HL, DE, C' (usa EXX para no tocar B)
Invierte16:
        ld   b,16
.byte:  ld   a,(hl)
        inc  hl
        exx
        ld   c,a              ; byte a invertir
        ld   a,1              ; centinela
.bit:   rr   c                ; bit 0 de C -> acarreo
        rla                   ; acarreo -> bit 0 de A; bit 7 de A -> acarreo
        jp   nc,.bit          ; el centinela sale tras 8 vueltas
        exx
        ld   (de),a
        inc  de
        djnz .byte
        ret

; Espejo de C patrones de 16×16: E800h -> EC00h
Espejo:
        ld   hl,0E800h
        ld   de,0EC10h        ; columna derecha del primer destino
.pat:   call Invierte16       ; izquierda del original -> derecha del espejo
        ld   a,0E0h
        add  a,e
        ld   e,a
        jr   c,.nc
        dec  d                ; DE -= 20h (vuelve a la columna izquierda)
.nc:    call Invierte16       ; derecha del original -> izquierda del espejo
        ld   a,20h
        add  a,e
        ld   e,a
        jr   nc,.ok
        inc  d                ; DE += 20h: columna derecha del siguiente
.ok:    dec  c
        jp   nz,.pat
        ret
```

En el juego, una rutina previa lee de VRAM `C × 32` bytes a E800h (con
`INIR`), llama a `Espejo` y escribe EC00h en la nueva posición de VRAM (con
`OTIR`). Los parámetros vienen de una lista de órdenes de carga de
gráficos.

## Explicación
- **Centinela**: A empieza en 00000001b. Cada `RLA` mete por la derecha un
  bit de C (sacado con `RR C`, del bit 0 hacia arriba) y saca por la
  izquierda el bit 7 de A. Los siete primeros `RLA` sacan ceros; el octavo
  saca el 1 inicial y el `JP NC` deja de saltar. Al terminar, A tiene los 8
  bits de C en orden inverso.
- `EXX` deja B (contador de bytes) y HL/DE intactos mientras usa C'. Sale
  más barato que `PUSH BC / POP BC` (5 + 5 T frente a 12 + 11 T).
- `DE -= 20h` con `ADD A,E0h`: sumar E0h al byte bajo y, si **no** hay
  acarreo, restar 1 al alto. Evita `SBC HL,DE` y no necesita otro par de
  registros.

## Coste
- Por bit: `RR C` 10 T + `RLA` 5 T + `JP NC` 11 T = 26 T. Por byte, con la
  carga y el guardado, ~275 T. Un patrón de 16×16 cuesta ~8.800 T.
- Es lento, pero se hace al cargar una fase, con la pantalla parada.

## Excepciones
- Usa los registros alternativos: si la ISR (o la BIOS con algún gancho)
  usa `EXX` sin guardarlos, hay que hacerlo con interrupciones
  desactivadas. La ISR de la BIOS sí los guarda.
- Solo vale para sprites de 16×16 en la disposición estándar (cuatro
  bloques de 8×8: arriba-izquierda, abajo-izquierda, arriba-derecha,
  abajo-derecha). Para 8×8 basta con `Invierte16` sin intercambiar.
- En sprites modo 2 hay que copiar también las líneas de color, que no
  cambian con el espejo (son por línea, no por columna).

## A favor
- Ahorra en ROM la mitad de los patrones de personajes que miran a los dos
  lados.
- Rutina de inversión de 19 bytes, sin tablas.

## En contra
- ~20 veces más lenta que con una tabla.
- Gasta 2 KB de RAM de trabajo (E800h-EFFFh) mientras dura la carga.

## Alternativas
- **Tabla de 256 bytes** alineada: `LD L,A / LD A,(HL)` invierte un byte en
  13 T. Merece la pena si se hace en tiempo de juego.
- Inversión sin bucle con rotaciones y máscaras (intercambiar nibbles,
  luego parejas, luego bits): ~80 T y unos 25 bytes.
- Guardar los dos sentidos en ROM si sobra espacio: cero coste de CPU.

## Referencias
- MSX2 Technical Handbook, capítulo 4 (formato de patrones de 16×16):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Chapter4b.html
