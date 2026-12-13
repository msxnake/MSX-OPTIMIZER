---
nombre: Todo el juego dentro de H.KEYI, con bandera anti-reentrada y control de pila
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: Bubble Bobble (Taito, 1987, MSX2), INIT en 4054h, manejador en 42D5h
ciclos: entrada/salida ~60 T propios; la BIOS sigue haciendo su ISR una vez por cuadro
tamano: ~40 bytes de esqueleto
etiquetas: [interrupciones, hook, H.KEYI, reentrada, pila, bucle-principal]
sustituye_bios: no sustituye: se apoya en la ISR de la BIOS (0038h)
---

# Todo el juego dentro de H.KEYI, con bandera anti-reentrada y control de pila

## Descripción
El "bucle principal" de Bubble Bobble es literalmente `JP $`. Todo el juego
(música, lectura de mandos, sprites y el planificador de tareas) corre en el
gancho **H.KEYI (FD9Ah)**. El manejador:

1. Comprueba que SP está en zona de RAM alta (≥ C000h); si no, se cuelga a
   propósito con `DI / JP $` en lugar de corromper la memoria.
2. Mira una bandera "ya estoy dentro": si está puesta, vuelve enseguida.
3. Pone la bandera, hace lo urgente (música), **activa las interrupciones** y
   ejecuta el resto del cuadro, que puede durar más de lo previsto.
4. Borra la bandera y vuelve a la BIOS.

A diferencia de las ISR de HYPE y Zanac
([isr-propia-via-hkeyi](isr-propia-via-hkeyi.md),
[isr-propia-h-keyi-saltando-bios](isr-propia-h-keyi-saltando-bios.md)), aquí
**no se descarta el retorno**: la BIOS sigue leyendo S#0, ejecutando H.TIMI y
el teclado, y el juego sigue usando la BIOS para casi todo (LDIRVM,
SNSMAT, WRTPSG/RDPSG, BIGFIL). No usa la página 0 más que como BIOS.

## Rutina
```asm
; --- INIT ---
        di
        im   1
        ld   sp,0F380h
        ld   a,0C9h           ; RET en el gancho mientras se inicializa
        ld   (0FD9Ah),a
        ld   (0FD9Bh),a
        ld   (0FD9Ch),a
        ; ... inicialización (VRAM, mapper, tareas) ...
        di
        ld   a,0C3h           ; JP
        ld   (0FD9Ah),a
        ld   hl,Cuadro
        ld   (0FD9Bh),hl
        ei
        jp   $                ; el juego vive en la interrupción

; --- Manejador (llamado por la BIOS desde 0038h) ---
Cuadro:
        ld   hl,4000h
        adc  hl,sp            ; acarreo solo si SP >= C000h
        jp   nc,Colgado
        ld   a,(DENTRO)
        and  a
        ret  nz               ; interrupción anidada: no hacer nada
        dec  a
        ld   (DENTRO),a       ; FFh = dentro
        call Musica           ; lo que no puede retrasarse
        ei                    ; desde aquí puede llegar otra interrupción
        call Planificador     ; tareas del juego (ver snippet de corrutinas)
        call ActualizaSAT     ; LDIRVM de la copia de la SAT
        xor  a
        ld   (DENTRO),a
        ret                   ; vuelve a la ISR de la BIOS
Colgado:
        di
        jp   $
```

## Explicación
- **Control de pila con `ADC HL,SP`**: 4000h + SP solo desborda 16 bits si
  SP ≥ C000h. Todas las pilas del juego (la principal en F380h y las de las
  16 tareas en C12Fh-D12Fh) están por encima, así que un SP más bajo indica
  una pila corrompida. El acarreo previo puede sumar 1, lo que solo importa si
  SP = BFFFh. Con `ADD HL,SP` sería más limpio y ocupa un byte menos.
- **Bandera anti-reentrada**: es imprescindible por cómo funciona la ISR de la
  BIOS. H.KEYI se llama *antes* de leer S#0, y el VDP mantiene /INT activa
  hasta que se lee S#0. Al hacer `EI` dentro de H.KEYI llega
  **inmediatamente** una segunda interrupción. Esa segunda entrada ve
  `DENTRO` ≠ 0, hace `RET`, y la BIOS lee S#0 (eso apaga /INT), llama a
  H.TIMI, mira el teclado y vuelve al juego. Cuando el cuadro termina, la
  primera ISR de la BIOS lee S#0 otra vez, ya ve el bit 7 a 0 y sale.
  Resultado: el trabajo de la BIOS se hace una vez por cuadro, dentro del
  primer `EI`.
- Si un cuadro se alarga más de 1/60 s, la siguiente interrupción también
  rebota contra la bandera: el juego se ralentiza en lugar de corromperse.
- Escribir `RET` (C9h) en los tres bytes del gancho al empezar evita que una
  interrupción salte a basura mientras se instala el `JP`.

## Coste
Comprobaciones de entrada: `ld hl` 11 + `adc hl,sp` 17 + `jp nc` 11 +
`ld a,()` 14 + `and` 5 + `ret nz` 6 ≈ 64 T. La ISR de la BIOS completa
(~1.000-1.500 T con teclado) se sigue pagando, igual que en un juego que use
H.TIMI.

## Excepciones
- La interrupción anidada se apila sobre la pila que esté en uso (la de la
  tarea en curso): cada pila necesita ~30 bytes libres extra.
- Con interrupciones de línea (R#0 bit 4, MSX2) H.KEYI se llama también en
  ellas; este esqueleto no mira de qué interrupción se trata. Habría que leer
  S#1 o comprobar S#0 tras la BIOS.
- Todo el código del juego corre con la ISR de la BIOS a medio terminar en la
  pila: no se puede salir del juego con `RET` ni volver a BASIC limpiamente.
- El mapper se cambia dentro de la ISR (música): hay que restaurarlo antes del
  `EI` desde copias en RAM (ver
  [mapper-ascii8-registros-sombra](../memoria/mapper-ascii8-registros-sombra.md)).

## A favor
- Ritmo fijo de un cuadro sin variables de sincronización: el planificador
  simplemente corre cada vez.
- Música estable aunque el cuadro se alargue (va antes del `EI`).
- Se siguen pudiendo usar todas las rutinas de la BIOS.

## En contra
- Paga la ISR de la BIOS entera en cada cuadro.
- Comportamiento sutil (doble entrada en cada cuadro) que se rompe si alguien
  cambia el orden de `EI` o quita la bandera.

## Alternativas
- Bucle principal que espera un contador incrementado en H.TIMI: más
  convencional, sin anidamiento.
- ISR propia que descarta la BIOS (Zanac) si no se necesita teclado ni JIFFY.
- Leer S#0 uno mismo antes del `EI` (`in a,(99h)`) para que no haya segunda
  interrupción; entonces la BIOS ya no verá el bit 7 y no ejecutará H.TIMI.

## Referencias
- Rutina KEYINT de la BIOS (orden de H.KEYI y lectura de S#0), MSX2
  Technical Handbook, capítulo 2:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter2.md
