---
nombre: Todo el juego en H.TIMI, con la lógica a medio ritmo y la música siempre a tiempo
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), instalación 40DFh, gancho 4048h-40A3h, divisor 4200h
ciclos: ~110 T propios por interrupción (sin contar música ni lógica)
tamano: ~60 bytes de esqueleto
etiquetas: [interrupciones, hook, H.TIMI, reentrada, ralentizacion, musica, bucle-principal]
sustituye_bios: no sustituye: se apoya en la ISR de la BIOS (0038h)
---

# Todo el juego en H.TIMI, con la lógica a medio ritmo y la música siempre a tiempo

## Descripción
Como en Bubble Bobble ([juego-dentro-de-h-keyi-con-anti-reentrada](juego-dentro-de-h-keyi-con-anti-reentrada.md)),
el bucle principal de Firebird es `JR $` y todo pasa en la interrupción.
Las diferencias son tres:

1. Usa **H.TIMI (FD9Fh)**, que la BIOS solo llama cuando la interrupción
   viene del VDP (fin de cuadro), en vez de H.KEYI, que se llama con
   cualquier interrupción.
2. Tiene **dos banderas**: una protege la música y otra la lógica. La
   música va antes de activar las interrupciones y suena en cada cuadro
   aunque la lógica del cuadro anterior no haya acabado.
3. Un contador de interrupciones hace que la lógica corra **como mucho un
   cuadro de cada dos** (30 Hz en NTSC, 25 Hz en PAL). Si un cuadro pesa
   demasiado, la siguiente pasada empieza en cuanto termina la anterior,
   sin esperar: el juego se ralentiza pero la música no.

## Rutina
```asm
H_TIMI   equ 0FD9Fh
EN_MUS   equ 0C139h       ; 1 = tocando música
TICKS    equ 0C130h       ; interrupciones desde la última pasada de lógica
EN_LOG   equ 0C105h       ; bit 0 = lógica en curso
PAUSA    equ 0C110h

; --- Final del INIT ---
        di
        ld   a,0C3h           ; JP
        ld   (H_TIMI),a
        ld   hl,Gancho
        ld   (H_TIMI+1),hl
        xor  a
        ld   (0F3DBh),a       ; CLIKSW = 0: sin clic de teclado
        ei
        jr   $                ; el juego vive en la interrupción

; --- Llamado por la BIOS en cada fin de cuadro ---
Gancho:
        di
        ld   a,(PAUSA)
        or   a
        jp   nz,Pausa         ; en pausa solo se mira la tecla STOP
        ld   hl,EN_MUS
        ld   a,(hl)
        and  a
        jr   nz,.fin          ; la música anterior no ha acabado (no debería pasar)
        inc  (hl)
        call Musica           ; pone los bancos de música, toca, restaura (ver mapper)
        xor  a
        ld   (EN_MUS),a
        ld   hl,TICKS
        inc  (hl)
        ld   hl,EN_LOG
        bit  0,(hl)
        jp   nz,.fin          ; la lógica sigue corriendo debajo: volver
        inc  (hl)
        ei                    ; desde aquí puede entrar la siguiente interrupción
        call Logica
        xor  a
        ld   (EN_LOG),a
.fin:   ei
        ret

Logica:
        ld   hl,TICKS
        ld   a,(hl)
        cp   1
        ret  z                ; solo ha pasado un cuadro: esperar al siguiente
        ld   (hl),0
        ; ... un "cuadro" de juego: scroll, sprites, enemigos, mandos ...
        ret
```

## Explicación
- La BIOS guarda todos los registros, lee S#0 y llama a H.TIMI. El gancho
  vuelve con `RET` a la BIOS, que sigue con el teclado y los temporizadores
  y termina con `EI / RETI`.
- **Música primero, con `DI`**: el reproductor cambia bancos del mapper y
  escribe en el PSG; no puede ser interrumpido a medias. Su bandera EN_MUS
  es defensiva: como todo eso va con `DI`, nunca debería encontrarse puesta.
- **Lógica después, con `EI`**: si la lógica tarda más de un cuadro, llega
  otra interrupción, la BIOS vuelve a entrar, se toca la música de ese
  cuadro y, como EN_LOG está puesta, se vuelve enseguida a la lógica que
  estaba a medias.
- **Divisor por TICKS**: tras cada pasada TICKS vale 0; la interrupción
  siguiente lo pone a 1 (`RET Z`, no hay lógica) y la otra a 2 (lógica).
  Si una pasada tarda 3 cuadros, TICKS ya vale 3 al acabar y la siguiente
  interrupción empieza otra pasada a la primera, sin perder tiempo.
- Al principio de cada pasada el juego escribe R#23 (scroll) y cambia la
  SAT visible ([sat-doble-buffer-msx2-con-scroll-vertical](../sprites/sat-doble-buffer-msx2-con-scroll-vertical.md)),
  así scroll y sprites cambian juntos.

## Coste
Unos 110 T de sobrecoste propio por interrupción más los ~300 T de entrada
y salida de la ISR de la BIOS. La lógica tiene ~2 cuadros (≈ 119.000 T en
NTSC) en vez de uno.

## Excepciones
- **VDP compartido**: la interrupción anidada lee S#0, lo que reinicia el
  biestable de escritura del puerto 99h. Por eso todas las rutinas que
  mandan una dirección de VRAM o una secuencia de registros (ver
  [comandos-vdp-con-r17-autoincremento](../video/comandos-vdp-con-r17-autoincremento.md))
  van entre `DI` y `EI`. Un `OTIR` al puerto 98h sí puede interrumpirse:
  leer S#0 no cambia el puntero de VRAM.
- **R#15 siempre a 0** al salir de cualquier rutina que lea S#1 o S#2:
  la ISR de la BIOS lee el estado que indique R#15.
- **Mapper**: la música cambia bancos y luego los deja según las sombras
  en RAM. El código de la lógica tiene que mantener esas sombras al día
  ([mapper-konami-sin-scc-llamada-entre-bancos](../memoria/mapper-konami-sin-scc-llamada-entre-bancos.md)).
- Pila: cada anidamiento añade los ~20 bytes que guarda la BIOS más la
  dirección de vuelta. Solo hay un nivel porque la segunda entrada no
  vuelve a llamar a la lógica.

## A favor
- Música y efectos a ritmo constante aunque haya muchos enemigos.
- Ralentización suave en lugar de saltos de cuadro.
- Esqueleto pequeño y sin bucle principal que sincronizar con el VDP.

## En contra
- Lógica a 30/25 Hz: el movimiento es menos suave que a 60 Hz.
- Hay que pensar cada acceso al VDP y al mapper como si pudiera ser
  interrumpido (lo puede ser).
- Sigue pagando la ISR completa de la BIOS en cada cuadro.

## Alternativas
- H.KEYI con una sola bandera (Bubble Bobble): igual de simple pero la
  música se para cuando la lógica se pasa de tiempo... salvo que se toque
  antes del `EI`, que es justo lo que hace Firebird.
- ISR propia en la página 0 (RAM en 0000h-3FFFh) para no pagar la BIOS.
- Bucle principal con `HALT` y la música sola en la interrupción: más
  habitual y fácil de depurar.

## Referencias
- MSX2 Technical Handbook, capítulo 2 (ganchos H.TIMI y H.KEYI):
  https://konamiman.github.io/MSX2-Technical-Handbook/md/Chapter2.html
