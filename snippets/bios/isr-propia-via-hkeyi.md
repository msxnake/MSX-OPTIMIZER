---
nombre: Rutina de interrupción propia saltándose la BIOS desde H.KEYI
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x443E (instalación) y ~0x4413 (salida)
ciclos: ahorra el resto del manejador de la BIOS (lectura de teclado, JIFFY, PLAY...)
tamano: 25 bytes (instalación) + 25 bytes (salida)
etiquetas: [interrupciones, hkeyi, isr, rst38]
sustituye_bios: manejador de interrupción en 0038h (KEYINT)
---

# Rutina de interrupción propia saltándose la BIOS desde H.KEYI

## Descripción
HYPE pone un `JP` en el gancho H.KEYI (FD9Ah). La BIOS llama a ese gancho
al principio de la interrupción, después de guardar todos los registros.
El juego lee el estado del VDP, hace todo su trabajo del fotograma y, en
vez de volver a la BIOS, quita la dirección de retorno de la pila, restaura
los registros él mismo y vuelve al programa interrumpido. Así se salta el
resto del manejador de la BIOS (H.TIMI, teclado, contadores, música BASIC).

## Rutina
```asm
H_KEYI  equ 0FD9Ah
STATFL  equ 0F3E7h

InstalaISR:
        di
        ld   hl,MiISR
        ld   (H_KEYI+1),hl
        ld   a,0C3h          ; JP
        ld   (H_KEYI),a
        im   1
        ret                  ; HYPE hace EI más tarde

QuitaISR:
        ld   a,0C9h          ; RET: el gancho vuelve a no hacer nada
        ld   (H_KEYI),a
        ret

MiISR:
        in   a,(99h)         ; leer S#0: borra la petición de interrupción
        ld   (STATFL),a      ; dejarlo donde lo dejaría la BIOS
        pop  af              ; tirar el retorno a la BIOS
        call TrabajoFotograma
        ; Deshacer lo que la BIOS apiló en 0038h, en orden inverso
        pop  ix
        pop  iy
        pop  af
        pop  bc
        pop  de
        pop  hl
        ex   af,af'
        exx
        pop  af
        pop  bc
        pop  de
        pop  hl
        ei
        ret
```

## Explicación
- En 0038h la BIOS apila HL, DE, BC, AF, luego `EXX / EX AF,AF'`, otra vez
  HL, DE, BC, AF, y finalmente IY e IX, y hace `CALL H.KEYI`. Por eso en el
  gancho la pila tiene: retorno a la BIOS, IX, IY, AF', BC', DE', HL', AF,
  BC, DE, HL.
- `pop af` descarta el retorno a la BIOS. Desde ese momento la rutina es la
  dueña de la interrupción y tiene que restaurar los registros igual que lo
  haría la BIOS.
- Leer S#0 es obligatorio: el VDP no baja la línea de interrupción hasta que
  se lee, y con IM 1 la interrupción se repetiría sin fin.
- Guardar el estado en STATFL mantiene compatible a cualquier código que lo
  consulte (por ejemplo la detección de colisión de sprites).

## Coste
Con esta técnica el coste fijo es el apilado inicial de la BIOS (unos 160 T)
más esta salida (unos 145 T). Todo lo que la BIOS haría después (H.TIMI,
contadores, exploración del teclado cada dos interrupciones) se ahorra; ese
trabajo varía según la máquina y no lo he medido.

## Excepciones
- H.KEYI se llama en todas las interrupciones, no solo en las del VDP.
  Si hay otro hardware que interrumpe (MSX-MIDI, RS-232, algunos cartuchos),
  esta rutina se las come y lee S#0 sin que sea del VDP. En un MSX básico
  solo interrumpe el VDP.
- No se actualizan JIFFY, el búfer del teclado, NEWKEY, ni se ejecuta H.TIMI.
  El juego tiene que leer el teclado y los joysticks por su cuenta (ver
  `snippets/entrada/joystick-y-cursores-sin-bios.md`).
- Hay que mantener R#15 = 0 en MSX2 o leer S#0 seleccionándolo antes.
- Las unidades de disco usan H.TIMI para apagar el motor; si se arranca desde
  disco y se usa esta técnica, el motor puede quedar encendido.
- Termina con `RET` en vez de `RETI`: en MSX no hay periféricos Z80 en
  cadena que necesiten `RETI`, así que funciona igual.

## A favor
- Todo el tiempo del fotograma es para el juego.
- No hace falta tocar la página 0 ni cambiar slots.
- Fácil de quitar (`RET` en el gancho) para volver al comportamiento normal.

## En contra
- La BIOS sigue haciendo el apilado inicial: más lento que tener RAM en la
  página 0 con tu propio vector en 0038h.
- Rompe todo lo que dependa del manejador de la BIOS (JIFFY, PLAY, teclado).

## Alternativas
- Gancho H.TIMI: más limpio y compatible, pero la BIOS sigue haciendo todo
  su trabajo.
- RAM en la página 0 y vector propio en 0038h: lo más rápido, pero exige
  gestionar slots y no poder llamar a la BIOS sin volver a ponerla.

## Referencias
- MSX Assembly Page, "Interrupts": https://map.grauw.nl/articles/interrupts.php
- MSX2 Technical Handbook, BIOS y ganchos:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Appendix1.md
