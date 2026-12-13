---
nombre: Misma velocidad de juego a 50 Hz y a 60 Hz
categoria: general
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x443E y ~0x442C
ciclos: ~35 T extra por interrupción en máquinas de 60 Hz
tamano: ~20 bytes
etiquetas: [interrupciones, ntsc, pal, temporizacion]
sustituye_bios: —
---

# Misma velocidad de juego a 50 Hz y a 60 Hz

## Descripción
El juego avanza un paso por interrupción del VDP. En una máquina europea
(50 Hz) eso son 50 pasos por segundo; en una japonesa (60 Hz), 60, y el
juego y la música irían un 20 % más rápido. HYPE mira la frecuencia en la
BIOS y, si es 60 Hz, se salta 1 de cada 6 interrupciones: 60 × 5/6 = 50.

## Rutina
```asm
MSXID1   equ 002Bh       ; bit 7: 0 = 60 Hz, 1 = 50 Hz
CONTADOR equ 0C00Eh

EligeISR:
        ld   a,(MSXID1)
        and  a
        ld   hl,ISR50     ; 50 Hz: todas las interrupciones cuentan
        jp   m,.instala
        ld   hl,ISR60     ; 60 Hz: se salta 1 de cada 6
        ld   a,6
        ld   (CONTADOR),a
.instala:
        ; poner HL en el gancho, ver isr-propia-via-hkeyi.md
        ret

ISR60:
        in   a,(99h)
        ld   (0F3E7h),a
        pop  af              ; retorno a la BIOS fuera
        ld   hl,CONTADOR
        dec  (hl)
        jp   nz,ISR50.juego  ; 5 de cada 6: fotograma normal
        ld   (hl),6          ; el sexto: nada de lógica
        jp   SalidaISR

ISR50:
        in   a,(99h)
        ld   (0F3E7h),a
        pop  af
.juego:
        call TrabajoFotograma
SalidaISR:
        ; restaurar registros y EI / RET (ver snippet de H.KEYI)
```

## Explicación
- `002Bh` es el primer byte de identificación de la BIOS. Su bit 7 indica la
  frecuencia de refresco por defecto de la máquina. `and a` lo pasa al flag
  de signo y `jp m` elige la rutina sin más comparaciones.
- La rutina de 60 Hz lleva un contador de 6 en RAM. Cuando llega a cero se
  salta la lógica de ese fotograma y vuelve a cargar 6.
- La música y el movimiento se ejecutan dentro de `TrabajoFotograma`, así que
  ambos quedan a 50 pasos por segundo en cualquier máquina.

## Coste
Unos 35 T extra por interrupción (`dec (hl)`, salto) y nada en 50 Hz.

## Excepciones
- El bit indica la frecuencia de arranque. En MSX2 se puede cambiar con el
  bit 1 de R#9 del VDP; si el usuario o un programa la cambia, el byte de la
  BIOS ya no es cierto. Es más fiable mirar R#9 (copia en RG9SAV, FFE8h) en
  MSX2.
- El movimiento a 60 Hz es menos suave: cada sexto fotograma se repite la
  imagen anterior, y los desplazamientos rápidos dan un pequeño tirón.

## A favor
- Una sola versión del juego para Europa y Japón.
- Muy barato y trivial de añadir.

## En contra
- Tirón visible cada 6 fotogramas a 60 Hz.
- No aprovecha los 60 fotogramas de las máquinas japonesas.

## Alternativas
- Tablas de velocidad distintas para 50 y 60 Hz (movimiento suave en ambas,
  más datos).
- Acumulador fraccionario: sumar 5/6 de paso por fotograma con aritmética
  de punto fijo.

## Referencias
- MSX2 Technical Handbook, apéndice BIOS (MSXID1 en 002Bh):
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Appendix1.md
