---
nombre: Volcado de un búfer de registros al PSG en cada fotograma
categoria: sonido
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x6AD0
ciclos: ~700 T para 11 registros
tamano: 13 bytes
etiquetas: [psg, ay-3-8910, musica, wrtpsg]
sustituye_bios: WRTPSG (0093h)
---

# Volcado de un búfer de registros al PSG en cada fotograma

## Descripción
El reproductor de música y efectos de HYPE no escribe en el PSG mientras
calcula: rellena una copia de los registros en RAM y, al final, la vuelca
entera con un bucle mínimo. Así los tres canales cambian a la vez y la
música y los efectos pueden mezclarse en el búfer antes de sonar.

## Rutina
```asm
; Vuelca R10..R0 desde el búfer PSGBUF (11 bytes) al PSG.
; Modifica: AF, B, HL
VuelcaPSG:
        ld   hl,PSGBUF+10    ; empezar por el último (R10)
        ld   b,11
.bucle: ld   a,b
        dec  a               ; número de registro = B - 1
        out  (0A0h),a        ; seleccionar registro
        ld   a,(hl)
        dec  hl
        out  (0A1h),a        ; escribir valor
        djnz .bucle
        ret
```

## Explicación
- El bucle va hacia atrás para que B sirva a la vez de contador y de número
  de registro (`B - 1`), sin un segundo registro.
- R0..R5 son los tonos, R6 el ruido, R7 el mezclador y R8..R10 los
  volúmenes. Se dejan fuera R11..R13 (envolvente) porque escribir R13
  reinicia la envolvente aunque se escriba el mismo valor, y R14/R15 son los
  puertos de joystick.

## Coste
Por registro: `LD A,B` 5 + `DEC A` 5 + `OUT` 12 + `LD A,(HL)` 8 + `DEC HL` 7
+ `OUT` 12 + `DJNZ` 14 = 63 T; 11 registros, unos 690 T con la llamada.
WRTPSG de la BIOS hace `DI/EI` y guarda registros en cada llamada.

## Excepciones
- R7: los bits 6 y 7 configuran los puertos de E/S del PSG. En MSX deben ser
  bit 7 = 1 y bit 6 = 0; si el búfer los pone mal puede haber un conflicto eléctrico en los puertos
  de joystick en algunas máquinas. Conviene forzarlos (`and 3Fh / or 80h`)
  antes de escribir R7.
- Si la ISR también lee joysticks (R14/R15) hay que hacerlo en la misma ISR o
  con `DI`, porque el registro seleccionado en A0h es compartido.

## A favor
- Muy corto y sin BIOS.
- Escritura "atómica" de todos los canales una vez por fotograma.
- Permite mezclar música y efectos en RAM.

## En contra
- Escribe los 11 registros aunque no hayan cambiado.
- No gestiona la envolvente.

## Alternativas
- Escribir solo los registros que cambian (marcas de "sucio").
- Desenrollar el bucle: unos 47 T por registro.
- Volcar 13 registros y escribir R13 solo cuando se quiere reiniciar la
  envolvente (por ejemplo con un valor especial FFh = no tocar).

## Referencias
- MSX2 Technical Handbook, PSG:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter5a.md
