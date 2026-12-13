---
nombre: Detección de pulsación nueva (flanco) con XOR y AND
categoria: entrada
sistemas: [MSX1, MSX2, MSX2+]
origen: Pippols (Konami, 1985), 43C7h
ciclos: 55 T con el RET
tamano: 7 bytes
etiquetas: [entrada, flancos, joystick, teclado, antirrebote]
sustituye_bios: ninguna
---

# Detección de pulsación nueva (flanco) con XOR y AND

## Descripción
Tras leer los controles, Pippols guarda el estado y calcula qué bits han
pasado de 0 a 1 desde el fotograma anterior. Así el menú o la pausa
reaccionan una sola vez por pulsación, aunque el jugador mantenga el botón.

## Rutina
```asm
; Entrada:  A  = estado actual (1 = pulsado)
;           HL = dirección del estado anterior; en HL-1 se deja el flanco
; Salida:   A  = bits recién pulsados, también guardado en (HL-1)
; Modifica: AF, C, HL
Flancos:
        ld   c,(hl)          ; C = estado anterior
        ld   (hl),a          ; guardar el actual para el próximo fotograma
        xor  c               ; bits que han cambiado
        and  (hl)            ; ... y que ahora están a 1
        dec  hl
        ld   (hl),a          ; guardar los flancos
        ret
```

Uso en Pippols (pantalla de título):
```asm
        call LeeControles
        ld   hl,0E042h       ; estado anterior; flancos en E041h
        call Flancos
        or   a
        ret  z               ; nada nuevo pulsado
        and  30h             ; ¿algún disparo?
        ...
```

## Explicación
- `nuevo = (anterior XOR actual) AND actual`: el XOR marca los bits que
  cambian; el AND se queda solo con los que ahora están pulsados.
- Como el actual ya se ha guardado en `(HL)`, el `AND (HL)` lo usa sin
  necesitar otro registro.
- El mismo par de variables se reutiliza con otra dirección de HL para otros
  usos (en Pippols, `43C1h` la llama con HL = E009h en cada fotograma).

## Coste
`ld c,(hl)` 8 + `ld (hl),a` 8 + `xor c` 5 + `and (hl)` 8 + `dec hl` 7 +
`ld (hl),a` 8 + `ret` 11 = **55 T** y 7 bytes.

## Excepciones
- Hay que llamarla exactamente una vez por fotograma con el mismo HL; si se
  llama dos veces, la segunda no ve el flanco.
- No filtra rebotes: si el contacto rebota durante varios fotogramas puede
  dar dos flancos. Con lecturas a 50/60 Hz casi nunca pasa.

## A favor
- Mínima: 7 bytes.
- Deja tanto el estado como los flancos en RAM para el resto del juego.

## En contra
- Con `LD B,A` delante y `AND B` en vez de `AND (HL)` se ahorran 3 T, a
  cambio de usar un registro más.

## Alternativas
- Flanco de soltar: `(anterior XOR actual) AND anterior`.
- Autorepetición: contador por botón que da un pulso cada N fotogramas
  mientras se mantiene pulsado.
