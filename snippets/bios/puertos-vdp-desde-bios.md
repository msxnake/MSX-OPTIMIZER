---
nombre: Puertos del VDP leídos de la BIOS y caché en RAM
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x4799 y ~0x47E3
ciclos: ~90 T la inicialización (una vez); ~73 T por escritura de registro, RET incluido
tamano: 17 bytes (init) + 12 bytes (escribir registro)
etiquetas: [vdp, puertos, compatibilidad, wrtvdp]
sustituye_bios: WRTVDP (0047h)
---

# Puertos del VDP leídos de la BIOS y caché en RAM

## Descripción
El estándar MSX dice que los puertos del VDP no tienen por qué ser 98h/99h:
la BIOS guarda el puerto de lectura en `0006h` y el de escritura en `0007h`.
HYPE los lee una sola vez al arrancar, los guarda en RAM y a partir de ahí
todas sus rutinas de vídeo usan `OUT (C)` con el puerto guardado. Así no
llama nunca a la BIOS para el vídeo y sigue siendo compatible con máquinas
o cartuchos de vídeo que usen otros puertos.

## Rutina
```asm
VDP_RD   equ 0C023h        ; puerto de lectura de datos  (98h normalmente)
VDP_WR   equ 0C024h        ; puerto de escritura de datos (98h)
VDP_CTL  equ 0C025h        ; puerto de control            (99h)

; Llamar una vez al arrancar, con la BIOS aún en la página 0.
IniPuertosVDP:
        ld   a,(0006h)     ; puerto de lectura que indica la BIOS
        ld   (VDP_RD),a
        ld   a,(0007h)     ; puerto de escritura que indica la BIOS
        ld   (VDP_WR),a
        inc  a             ; control = escritura + 1
        ld   (VDP_CTL),a
        ret

; Sustituto de WRTVDP: escribe B en el registro C del VDP.
; Modifica: AF, C, E
EscribeRegVDP:
        ld   e,c
        ld   a,(VDP_CTL)
        ld   c,a
        out  (c),b         ; primero el valor
        set  7,e           ; bit 7 = escritura de registro
        out  (c),e         ; después 80h + número de registro
        ret
```

## Explicación
- `0006h` y `0007h` son dos bytes fijos de la BIOS MSX con los puertos base
  de lectura y escritura del VDP. El puerto de control es siempre el de
  escritura + 1.
- Una vez copiados a RAM, cualquier rutina hace `ld a,(VDP_CTL) / ld c,a`
  y trabaja con `OUT (C),r`, que no es más lento que `OUT (n),A` cuando hay
  que mandar varios bytes seguidos de registros distintos.
- `EscribeRegVDP` hace lo mismo que WRTVDP pero sin entrar en la BIOS, sin
  `DI/EI` y sin actualizar las copias RG0SAV..RG7SAV de la RAM del sistema.
- Truco visto en HYPE: `ld bc,(VDP_WR)` carga a la vez C = puerto y B =
  basura (el byte siguiente) cuando solo hace falta C, en 20 T y 4 bytes.

## Coste
Esta versión cuesta unos 73 T más el CALL (Z80 de MSX, con la espera M1).
WRTVDP de la BIOS hace lo mismo y además `DI/EI` y guarda la copia del
registro en RG0SAV.., y si la BIOS no está en la página 0 obliga a un
CALSLT, que cuesta cientos de T.

## Excepciones
- La BIOS tiene que estar en la página 0 cuando se llama a `IniPuertosVDP`.
  Si luego se pone RAM en la página 0, hay que haber copiado antes los puertos.
- Las escrituras de dos bytes al puerto de control no deben interrumpirse por
  una rutina de interrupción que también toque el VDP: hay que llamar con
  interrupciones desactivadas o desde la propia interrupción.
- No actualiza RG0SAV..RG7SAV (F3DFh..). Si se vuelve a usar la BIOS después,
  ésta puede restaurar valores antiguos de los registros.
- Curiosamente HYPE lee el estado con `in a,(99h)` fijo en su interrupción,
  así que no es 100 % coherente con su propia regla.

## A favor
- Compatible con el estándar sin coste en el bucle principal.
- Evita la BIOS para todo el acceso al VDP.

## En contra
- `OUT (C)` obliga a usar C como puerto, lo que quita un registro.
- En la práctica casi todas las máquinas usan 98h/99h, y muchos juegos
  usan `OUT (98h),A` directo, que es más corto.

## Alternativas
- `OUT (98h),A` / `OUT (99h),A` fijos: más rápido y corto, no estándar.
- Código automodificable: escribir los puertos leídos dentro de las propias
  instrucciones `OUT (n),A` al arrancar (solo si el código está en RAM).

## Referencias
- MSX Assembly Page, interrupciones y VDP: https://map.grauw.nl/articles/interrupts.php
- MSX2 Technical Handbook, apéndice de áreas de trabajo (RG0SAV, STATFL):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Appendix4.html
