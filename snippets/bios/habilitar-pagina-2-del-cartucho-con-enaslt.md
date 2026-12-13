---
nombre: Activar la página 2 (8000h-BFFFh) del propio cartucho al arrancar
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), INIT 40B8h-40DAh
ciclos: ~150 T propios + ENASLT (varios cientos de T); se ejecuta una sola vez
tamano: 34 bytes (sin contar el borrado de RAM)
etiquetas: [slots, enaslt, rslreg, exptbl, slttbl, megarom, arranque]
sustituye_bios: no sustituye: usa RSLREG (0138h) y ENASLT (0024h)
---

# Activar la página 2 del propio cartucho al arrancar

## Descripción
Cuando la BIOS llama al INIT de un cartucho solo ha seleccionado el slot del
cartucho en la **página 1** (4000h-7FFFh). Un juego de 32 KB o una MegaROM
que también usa 8000h-BFFFh tiene que seleccionar su propio slot en la
página 2. Firebird lo calcula a partir del registro de slots primario
(RSLREG), de EXPTBL (¿slot expandido?) y de SLTTBL (subslot actual de cada
slot) y llama a ENASLT. Es el método estándar y funciona en slots
expandidos, que es donde fallan las versiones "rápidas" que escriben a mano
en el puerto A8h.

## Rutina
```asm
EXPTBL  equ 0FCC1h      ; 4 bytes: bit 7 = slot primario expandido
SLTTBL  equ 0FCC5h      ; 4 bytes: copia del registro de subslot (FFFFh) de cada slot
RSLREG  equ 0138h
ENASLT  equ 0024h

INIT:
        di
        ld   sp,0F0F0h        ; pila propia (el juego no vuelve a BASIC)
        call RSLREG           ; A = registro de slots primario (puerto A8h)
        rrca
        rrca                  ; bits 3-2 (página 1) -> bits 1-0
        and  3
        ld   c,a              ; C = slot primario del cartucho
        ld   b,0
        ld   hl,EXPTBL
        add  hl,bc
        ld   a,(hl)
        and  80h              ; ¿está expandido?
        or   c
        ld   c,a              ; C = E00000PP
        inc  hl
        inc  hl
        inc  hl
        inc  hl               ; HL = SLTTBL + slot
        ld   a,(hl)
        and  0Ch              ; subslot que tiene ahora la página 1 (bits 3-2)
        or   c                ; A = E000SSPP, formato de ENASLT
        ld   h,80h            ; página 2
        call ENASLT           ; deja las interrupciones desactivadas
        ; --- a partir de aquí el juego ve 4000h-BFFFh como ROM ---
        ld   hl,0C000h        ; borrar la RAM de trabajo C000h-F0EFh
        ld   de,0C001h
        ld   bc,30EFh
        ld   (hl),0
        ldir
```

## Explicación
- `RSLREG` devuelve el valor del puerto A8h: dos bits por página. Como el
  INIT corre desde la página 1, los bits 3-2 son el slot del cartucho; dos
  `RRCA` y `AND 3` los dejan en 0-3.
- `EXPTBL+n` tiene el bit 7 a 1 si el slot primario n está expandido. Ese
  bit es justo el bit "E" del formato de slot que usa ENASLT.
- `SLTTBL+n` guarda lo último escrito en el registro de subslots (FFFFh) de
  ese slot. Sus bits 3-2 son el subslot de la página 1, que es el del
  cartucho. Si el slot no está expandido, esos bits sobran pero ENASLT los
  ignora.
- `INC HL` cuatro veces (4 bytes, 28 T) pasa de EXPTBL a SLTTBL sin volver
  a cargar HL ni sumar BC otra vez.
- El borrado con `LDIR` usa el truco de copiar cada byte sobre el siguiente
  (HL = inicio, DE = inicio + 1).

## Coste
Unos 150 T propios más ENASLT. Da igual: se hace una vez al arrancar. Lo
que importa es que funciona en cualquier configuración de slots.

## Excepciones
- ENASLT sale con `DI`. Firebird no hace `EI` hasta haber instalado su
  gancho H.TIMI, así que no hay problema.
- Cambiar SP a F0F0h pisa la pila de la BIOS: el juego no podrá volver
  nunca a BASIC (no le hace falta). La zona F0F0h-F37Fh queda para sus
  variables altas (sombras del mapper en F0F1h-F0F5h).
- No busca RAM: da por hecho que la página 3 (C000h-FFFFh) tiene RAM, cosa
  que la BIOS garantiza.

## A favor
- Correcto con slots expandidos y en cualquier slot.
- Corto y sin tablas.

## En contra
- Depende de la BIOS en la página 0 (RSLREG, ENASLT) y de las variables
  EXPTBL/SLTTBL. No sirve si ya has quitado la BIOS de la página 0.

## Alternativas
- Escribir directamente en A8h y en FFFFh es más rápido pero hay que
  repetir la lógica de subslots a mano; solo merece la pena si luego vas a
  cambiar de slot a menudo (p. ej. para poner RAM en la página 0).
- En una ROM de 16 KB no hace falta nada de esto.

## Referencias
- MSX2 Technical Handbook, capítulo 5, segunda parte (slots, EXPTBL/SLTTBL, ENASLT):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Chapter5b.html
