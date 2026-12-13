---
nombre: Leer joysticks y cursores+espacio a la vez sin BIOS
categoria: entrada
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x63FB
ciclos: ~250-300 T
tamano: 70 bytes
etiquetas: [joystick, teclado, psg, ppi, gtstck, gttrig]
sustituye_bios: GTSTCK (00D5h) y GTTRIG (00D8h)
---

# Leer joysticks y cursores+espacio a la vez sin BIOS

## Descripción
Una sola rutina que lee los dos puertos de joystick a través del PSG y la
fila 8 del teclado (cursores, espacio, HOME) a través del PPI, reordena los
bits del teclado para que tengan el mismo formato que el joystick y lo junta
todo en un byte. El resto del juego no distingue si el jugador usa joystick
1, joystick 2 o teclado.

## Rutina
```asm
; Salida: A = bits activos a 1:
;   b0 arriba, b1 abajo, b2 izquierda, b3 derecha, b4 disparo A, b5 disparo B
;   (si hay algún disparo, b4..b7 quedan todos a 1)
; Modifica: AF, E, HL
LeeControles:
        ld   hl,Temp
        ; --- Joystick 1: R15 bit 6 = 0 ---
        ld   a,15
        out  (0A0h),a
        in   a,(0A2h)        ; leer R15 para no tocar sus otros bits
        res  6,a
        out  (0A1h),a
        ld   a,14
        out  (0A0h),a
        in   a,(0A2h)        ; R14 = estado del joystick 1 (activo a 0)
        ld   (hl),a
        ; --- Joystick 2: R15 bit 6 = 1 ---
        ld   a,15
        out  (0A0h),a
        in   a,(0A2h)
        set  6,a
        out  (0A1h),a
        ld   a,14
        out  (0A0h),a
        in   a,(0A2h)
        and  (hl)            ; combinar: un 0 en cualquiera = pulsado
        ld   (hl),a
        ; --- Fila 8 del teclado ---
        ld   a,58h           ; fila 8, motor del casete parado, LED CAPS apagado
        out  (0AAh),a
        in   a,(0A9h)        ; DER ABJ ARR IZQ DEL INS HOME ESP
        ; Reordenar a formato joystick (ver explicación)
        rlca
        ld   e,a
        rlca
        rlca
        rlca
        rrca
        rl   e
        rrca
        rrca
        rl   e
        rlca
        rlca
        rl   e
        ld   a,e
        and  (hl)            ; combinar con los joysticks
        cpl                  ; pasar a activo a 1
        ld   e,a
        and  30h             ; ¿algún disparo?
        ld   a,e
        ret  z
        or   0F0h
        ret
```

## Explicación
- Los joysticks están en el registro 14 del PSG; el bit 6 del registro 15
  elige qué puerto se lee. Se lee R15, se cambia solo ese bit y se vuelve a
  escribir, para no estropear el LED de KANA ni las salidas de los pines 6 y 7.
- La fila del teclado se elige con los 4 bits bajos del puerto C del PPI
  (AAh). Los 4 bits altos controlan el motor del casete, la salida de casete,
  el LED de CAPS y el clic; `58h` pone la fila 8 y deja motor parado y LED
  apagado.
- La fila 8 tiene, de bit 7 a bit 0: derecha, abajo, arriba, izquierda, DEL,
  INS, HOME y espacio. La secuencia de `RLCA`/`RRCA` y `RL E` mete en E los
  bits en el orden del joystick usando el acarreo como "pinza". Comprobado
  con simulación: espacio queda como disparo A, HOME como disparo B y los
  cursores como las cuatro direcciones.
- `AND` con los joysticks junta las tres fuentes porque todo es activo a 0;
  después `CPL` lo pone en activo a 1.

## Coste
Unos 250-300 T por llamada, una vez por fotograma. GTSTCK + GTTRIG para dos
joysticks y teclado son varias llamadas a la BIOS y, además, el teclado
depende de que la BIOS haya explorado la matriz en la interrupción.

## Excepciones
- Escribe en el puerto AAh: si la BIOS sigue activa y explora el teclado en
  la interrupción, hay que llamar con `DI` o desde la propia ISR, o la fila
  elegida puede cambiar entre el `OUT` y el `IN`.
- Escribir AAh directamente vale en MSX1, MSX2 y MSX2+. En turbo R funciona,
  pero el estándar recomienda no tocar los bits altos sin leerlos antes
  (aquí se ponen a mano: clic y CAPS quedan fijos).
- Los bits 6 y 7 del resultado mezclan DEL, INS y entradas del casete/KANA;
  no se deben usar si no hay disparo.
- Lee R15 del PSG: en algunos clones el registro 15 no se puede leer bien y
  devuelve un valor fijo.

## A favor
- Un único byte de control para joystick 1, 2 y teclado.
- No depende de la BIOS ni de la exploración de teclado en la interrupción,
  así que encaja con una ISR propia que se salte la BIOS.

## En contra
- Siempre lee los dos joysticks aunque el jugador use uno.
- No permite saber qué dispositivo se ha usado (dos jugadores a la vez).

## Alternativas
- Tabla de 256 bytes para reordenar la fila 8 en una sola lectura
  (`ld l,a / ld a,(hl)`): más rápido, gasta 256 bytes.
- Leer solo el puerto elegido en el menú.

## Referencias
- MSX2 Technical Handbook, capítulo de PSG y PPI:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter5a.md
