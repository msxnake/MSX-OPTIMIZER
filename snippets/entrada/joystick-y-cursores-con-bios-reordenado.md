---
nombre: Joystick 1 y cursores+espacio en un byte, con BIOS y reordenado barato
categoria: entrada
sistemas: [MSX1, MSX2, MSX2+]
origen: Pippols (Konami, 1985), 43CEh
ciclos: ~110 T propios + WRTPSG, RDPSG y SNSMAT de la BIOS
tamano: 49 bytes
etiquetas: [joystick, teclado, psg, snsmat, wrtpsg, rdpsg]
sustituye_bios: GTSTCK (00D5h) y GTTRIG (00D8h)
---

# Joystick 1 y cursores+espacio en un byte, con BIOS

## Descripción
Pippols lee el joystick del puerto 1 y la fila 8 del teclado y lo combina en
un único byte con el formato del joystick (bits activos a 1). No usa GTSTCK ni
GTTRIG, que devuelven una dirección numerada (1-8) y hay que llamar varias
veces; usa las primitivas de la BIOS (WRTPSG, RDPSG, SNSMAT) y reordena los
bits del teclado con solo tres máscaras.

Es la versión "con BIOS" de
`snippets/entrada/joystick-y-cursores-sin-bios.md` (HYPE, PR 1): misma idea,
pero sin tocar puertos directamente y solo con el joystick 1.

## Rutina
```asm
WRTPSG  equ 0093h
RDPSG   equ 0096h
SNSMAT  equ 0141h

; Salida:   A = b0 arriba, b1 abajo, b2 izquierda, b3 derecha,
;               b4 disparo A / espacio, b5 disparo B   (1 = pulsado)
; Modifica: AF, BC, E
LeeControles:
        ld   e,8Fh           ; R15: pines 6/7 en alto, puerto de joystick 1
        ld   a,15
        call WRTPSG
        ld   a,14
        di                   ; que nadie cambie el registro del PSG
        call RDPSG           ; entre seleccionar R14 y leerlo
        ei
        cpl
        and  3Fh             ; joystick ya en formato final
        push af
        ld   a,8
        call SNSMAT          ; fila 8: DER ABJ ARR IZQ SUP INS HOME ESP
        cpl                  ; activo a 1
        rrca
        rrca                 ; HOME ESP DER ABJ ARR IZQ SUP INS
        ld   b,a
        and  04h             ; IZQ ya está en b2
        ld   c,a
        ld   a,b
        rrca
        rrca                 ; SUP INS HOME ESP DER ABJ ARR IZQ
        ld   b,a
        and  18h             ; DER en b3, ESP en b4
        or   c
        ld   c,a
        ld   a,b
        rrca                 ; IZQ SUP INS HOME ESP DER ABJ ARR
        and  03h             ; ARR en b0, ABJ en b1
        or   c
        pop  bc              ; B = joystick
        or   b               ; juntar joystick y teclado
        ret
```

## Explicación
- R15 del PSG elige qué puerto de joystick se ve en R14 (bit 6 = 0 → puerto
  1) y controla las salidas de los pines 6, 7 y 8. 8Fh deja los pines de
  disparo en alto para poder leerlos.
- El truco está en el reordenado: la fila 8 tiene los cursores en el orden
  DER-ABJ-ARR-IZQ (b7-b4) y el joystick los quiere en DER-IZQ-ABJ-ARR
  (b3-b0). En vez de mover bit a bit, rota el byte entero y saca con `AND`
  los bits que en ese momento ya caen en su sitio:
  1. Tras 2 rotaciones: IZQ en b2.
  2. Tras 4: DER en b3 y ESPACIO en b4 (que pasa a ser el disparo A).
  3. Tras 5: ARR en b0 y ABJ en b1.
- `RDPSG` de la BIOS no corta interrupciones: si una interrupción toca el PSG
  (la música) entre la selección de R14 y la lectura, se lee otro registro.
  Por eso el `DI`/`EI` alrededor.
- El resultado se combina con `OR`: el jugador puede usar joystick o teclado
  sin elegir.

## Coste
Unos 110 T de código propio. A eso se suman las tres llamadas a la BIOS
(entran directas a la página 0, sin cambio de slot), que según la máquina
cuestan del orden de 50-100 T cada una. GTSTCK + GTTRIG, en cambio, recorren
tablas y llaman varias veces a SNSMAT y RDPSG.

## Excepciones
- Escribe R15 entero (8Fh): pisa los bits 4-5 (pin 8) y el bit 7 (LED Kana en
  máquinas japonesas). Si algún periférico usa esos pines, hay que leer R15 y
  cambiar solo el bit 6, como hace HYPE.
- Solo lee el joystick 1. Para el 2 basta con poner el bit 6 de R15 a 1 y
  repetir.
- El disparo B solo existe en el joystick: en el teclado no hay tecla
  equivalente (la versión de HYPE usa la fila de la tecla M/GRAPH).
- Con interrupciones cortadas (dentro de una ISR) el `EI` las vuelve a
  activar: quitarlo si se llama desde la interrupción y no se quiere
  reentrada.

## A favor
- Corta y legible; compatible con cualquier MSX porque usa la BIOS.
- Reordenado de bits con 3 máscaras, sin tabla.
- Un único byte para joystick y teclado.

## En contra
- Depende de que la BIOS esté en la página 0.
- Más lento que leer los puertos A0h-A2h y AAh/A9h directamente.

## Alternativas
- Versión sin BIOS de HYPE (lectura directa del PSG y del PPI).
- Tabla de 256 bytes para traducir la fila 8: más rápida, pero ocupa mucho
  en un cartucho de 16 KB.

## Referencias
- MSX Assembly Page, matrices de teclado:
  https://map.grauw.nl/articles/keymatrix.php
- Wiki de msx.org, matriz del teclado (fila 8):
  https://www.msx.org/wiki/Keyboard_Matrices
- MSX2 Technical Handbook, BIOS (WRTPSG, RDPSG, SNSMAT, GTSTCK):
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Appendix1.md
