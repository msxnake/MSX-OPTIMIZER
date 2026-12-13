---
nombre: ISR propia en H.KEYI que se salta el resto de la interrupción de la BIOS
categoria: bios
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), INIT en 4010h, manejador en 43DAh
ciclos: ahorra el tramo de la ISR de la BIOS tras H.KEYI (H.TIMI, teclado, JIFFY, PLAY...)
tamano: 9 bytes de instalación + 13 bytes de salida
etiquetas: [interrupciones, hook, H.KEYI, VDP, rendimiento]
sustituye_bios: tramo final de la ISR en 0038h
---

# ISR propia en H.KEYI que se salta el resto de la BIOS

## Descripción
Zanac no deja que la BIOS procese la interrupción de cuadro. Engancha el hook
**H.KEYI (FD9Ah)**, que la ISR de la BIOS llama justo después de guardar todos
los registros, y en la primera instrucción **descarta la dirección de retorno**
(`POP AF`). Al terminar restaura los registros en el mismo orden que lo haría la
BIOS y hace `RET`, que vuelve directamente al código interrumpido. Así se
ahorra todo lo que la BIOS hace después: H.TIMI, escaneo de teclado, JIFFY,
cola de PLAY, intervalo, etc.

La BIOS sigue en la página 0 (el juego llama a WRTVDP, SETWRT, SNSMAT,
WRTPSG...), pero **no gasta ni un ciclo** en la ISR de la BIOS.

## Rutina
```asm
; --- Instalación (en INIT, con interrupciones cortadas) ---
        di
        im      1
        ld      a,0C3h          ; JP
        ld      (0FD9Ah),a      ; H.KEYI
        ld      hl,MiISR
        ld      (0FD9Bh),hl
        ld      sp,0F000h       ; pila propia

; --- Manejador ---
; La BIOS en 0038h ya hizo:
;   push hl,de,bc,af / exx / ex af,af' / push hl,de,bc,af / push iy,ix
;   call H.KEYI
MiISR:  pop     af              ; tira la dirección de retorno a la BIOS
        call    013Eh           ; RDVDP: lee S#0 y reconoce la interrupción
        ex      af,af'          ; guarda el estado (bit 6 = 5º sprite)
        ; ... desactiva IE0 (R#1 bit 5) para que no reentre ...
        ; ... trabajo de cuadro: SAT, scroll, música ...
        pop     ix              ; mismo orden de salida que la BIOS
        pop     iy
        pop     af
        pop     bc
        pop     de
        pop     hl
        ex      af,af'
        exx
        pop     af
        pop     bc
        pop     de
        pop     hl
        ret                     ; vuelve al programa (sin EI: ver abajo)
```

## Explicación
- `POP AF` al entrar quita de la pila el retorno a la BIOS. Lo que queda en la
  pila son exactamente los registros guardados por 0038h y el PC interrumpido.
- Como la BIOS aún no ha leído S#0 cuando llama a H.KEYI, el juego lo lee él
  mismo con RDVDP; si no, la línea INT del VDP se quedaría activa.
- Zanac además **apaga la interrupción del VDP** (R#1 bit 5 a 0, vía WRTVDP)
  al principio del manejador y solo la vuelve a encender el bucle principal
  cuando espera al siguiente cuadro (`sub 42F8h`). Resultado: nunca hay
  reentrada aunque un cuadro dure demasiado, y la lógica queda sincronizada
  con el contador de cuadros (E1F8h) que incrementa la ISR.
- La salida es un `RET` sin `EI`. Las interrupciones vuelven en cuanto el
  programa ejecuta un `EI` (WRTVDP de la BIOS lo hace, y las rutinas de
  volcado de Zanac usan DI/EI).

## Excepciones
- Sin la ISR de la BIOS **no funcionan** JIFFY, el teclado vía CHGET/buffer,
  PLAY, ON INTERVAL ni H.TIMI. Lectura de controles: SNSMAT/GTSTCK o puertos.
- El orden de los `POP` debe coincidir con la ISR de 0038h; es igual en MSX1,
  MSX2 y MSX2+ pero en MSX2 no se atienden las interrupciones de línea
  (S#1) que pudieran activarse: no actives IE1 con esta técnica.
- Otros dispositivos que cuelguen de H.KEYI (RS-232, MIDI, FDC) dejan de
  recibir servicio. En un juego de cartucho no suele importar.

## A favor
- Coste de interrupción mínimo sin tener que paginar RAM en la página 0.
- Sigue pudiendo usar las rutinas BIOS cómodas fuera del camino crítico.
- El apagado de IE0 evita la reentrada y los cuadros perdidos se notan como
  ralentización y no como corrupción.

## En contra
- Depende de la disposición de la pila de la ISR de la BIOS (no documentada
  oficialmente como API).
- Sigue pagando los 12 `PUSH` de la BIOS (unos 140 T-states). Con RAM en
  página 0 y tu propio 0038h te los ahorras.

## Alternativas
- RAM en la página 0 con un vector propio en 0038h (solo los registros que
  uses): más rápido pero hay que gestionar slots.
- H.TIMI (FD9Fh): más sencillo y compatible, pero la BIOS ya ha hecho todo su
  trabajo antes.

## Referencias
- Desensamblado propio de Zanac (43DAh-445Eh).
- MSX BIOS y hooks: https://map.grauw.nl/resources/msxbios.php
- Pendiente de contrastar con hilos del foro de desarrollo de msx.org.
