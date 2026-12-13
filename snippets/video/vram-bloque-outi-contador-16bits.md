---
nombre: Copia y relleno de VRAM con OUTI y contador de 16 bits
categoria: video
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x4830 (copia) y ~0x47EF (relleno)
ciclos: 31 T por byte (copia), 32 T por byte (relleno)
tamano: 31 bytes (copia), 33 bytes (relleno)
etiquetas: [vram, outi, ldirvm, filvrm, bucle]
sustituye_bios: LDIRVM (005Ch) y FILVRM (0056h)
---

# Copia y relleno de VRAM con OUTI y contador de 16 bits

## Descripción
Sustitutos de LDIRVM (RAM/ROM → VRAM) y FILVRM (rellenar VRAM) que no pasan
por la BIOS. Usan `OUTI` (o `OUT (C),r`) con un salto, que deja tiempo
suficiente entre escrituras para el VDP del MSX1 aunque la pantalla esté
activa, y convierten el contador de 16 bits de BC en dos contadores de 8 bits
para poder usar `OUTI` y `DJNZ`-like sin `DEC BC / LD A,B / OR C`.

## Rutina
```asm
; Copia BC bytes de HL a la VRAM en DE.  Modifica: AF, BC, DE, HL
LdirVM:
        push bc
        ld   a,(VDP_CTL)
        ld   c,a
        out  (c),e           ; dirección baja
        set  6,d             ; bit 6 = escritura
        out  (c),d           ; dirección alta
        pop  bc
        ld   e,b             ; E = parte alta del contador
        ld   b,c             ; B = parte baja
        dec  a
        ld   c,a             ; C = puerto de datos (control - 1)
        inc  e               ; ver explicación
        inc  b
        dec  b               ; Z si la parte baja es 0
        jp   .entra
.bucle: outi                 ; (HL) -> VRAM, HL++, B--
.entra: jr   nz,.bucle
        dec  e
        jp   nz,.bucle       ; B ya es 0: OUTI hará 256 vueltas
        ret

; Rellena BC bytes de VRAM en HL con el valor A.  Modifica: AF, BC, DE
FilVM:
        ld   d,a
        push bc
        ld   a,(VDP_CTL)
        ld   c,a
        out  (c),l
        set  6,h
        out  (c),h
        pop  bc
        ld   e,b
        ld   b,c
        ld   a,(VDP_WR)
        ld   c,a
        inc  e
        inc  b
        jp   .entra
.bucle: out  (c),d
.entra: dec  b
        jr   nz,.bucle
        dec  e
        jr   nz,.bucle
        ret
```

## Explicación
- Contador de 16 bits partido: B lleva los bytes sueltos (parte baja) y E el
  número de bloques de 256 (parte alta). Si la parte baja no es 0, el primer
  bloque hace B bytes; después cada vuelta con B = 0 hace 256 bytes, porque
  `OUTI` decrementa antes de comprobar.
- `inc e` compensa el primer bloque: si la parte baja es distinta de 0, ese
  bloque parcial cuenta como uno más. Si es 0, `inc b / dec b` deja Z
  activo, el `jr nz` no entra y `dec e` deshace el `inc e`.
- En `FilVM` el mismo truco se hace con `inc b` + salto a `dec b`.
- `set 6,d` (o `set 6,h`) pone el bit de "escritura" en el byte alto de la
  dirección, que el VDP necesita para saber que vienen datos a escribir.

## Coste
- Copia: `OUTI` 18 T + `JR NZ` 13 T = 31 T por byte.
- Relleno: `OUT (C),D` 14 + `DEC B` 5 + `JR NZ` 13 = 32 T por byte.
- El VDP del MSX1 necesita como mínimo 29 T entre accesos durante la
  pantalla activa (SCREEN 1, 2 y 3), así que ambas son seguras en cualquier
  momento. `OTIR` (23 T por byte) no lo es.

## Excepciones
- Solo direcciones de 14 bits (16 KB). En MSX2 con más de 16 KB de VRAM hay
  que escribir antes los bits altos en R#14.
- Las dos escrituras al puerto de control no deben ser interrumpidas por una
  ISR que toque el VDP: llamar con `DI` o desde la propia interrupción.
- Con BC = 0 copia 65536 bytes (como LDIR), no cero.
- En SCREEN 0 de 40 columnas el mínimo baja a 12 T y en vblank a 8 T, así
  que ahí se podría usar `OTIR`; HYPE tiene también una variante con `OTIR`
  para esos casos.

## A favor
- Seguras para MSX1 con la pantalla encendida.
- Sin BIOS, sin `DI/EI`, sin cambios de slot.
- El truco del contador evita el clásico `DEC BC / LD A,B / OR C` (unos 20 T
  por byte más).

## En contra
- `JR NZ` (13 T) en vez de `JP NZ` (11 T): con `JP NZ` el bucle de copia
  quedaría en 29 T, justo el mínimo, y sería un 6 % más rápido sin perder
  seguridad.
- Usa C como puerto y E como contador, así que no sirve para copiar a VRAM
  desde una rutina que necesite esos registros.

## Alternativas
- Bucle `OUTI` desenrollado (16 x `OUTI` + `JP NZ`) durante vblank o con la
  pantalla apagada: 18 T por byte.
- `OTIR` con la pantalla apagada o en SCREEN 0.

## Referencias
- MSX Assembly Page, "VDP programming guide" (tiempos de acceso a VRAM y
  bucle `OUTI / JP NZ` de 29 T): https://map.grauw.nl/articles/vdp_tut.php
- MSX Assembly Page, "Fast loops" (contador de 16 bits partido):
  https://map.grauw.nl/articles/fast_loops.php
