---
nombre: Volcado de la SAT con inversión de orden solo cuando hay 5º sprite
categoria: sprites
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 43F0h-4448h (dentro de la ISR)
ciclos: ~53 T por byte (orden normal), ~112 T por byte en orden invertido incluido el relleno
tamano: ~70 bytes
etiquetas: [sprites, SAT, parpadeo, multiplexado, outi, TMS9918]
sustituye_bios: LDIRVM
---

# Volcado de la SAT con rotación por 5º sprite

## Descripción
Cada cuadro la ISR copia la tabla de atributos de sprites (SAT, VRAM 3B80h)
desde una copia en RAM (E000h). Si el VDP avisa de que en alguna línea hay
más de 4 sprites (S#0 bit 6), **en cuadros alternos la copia se hace en orden
inverso**. Así los sprites que desaparecen cambian cada cuadro (parpadeo) en
vez de desaparecer siempre los mismos. Si no hay 5º sprite, copia en orden
normal y no hay parpadeo.

## Rutina
```asm
; Entrada: A' = S#0 leído al entrar en la ISR
;          (NUMBYT) = nº de bytes de SAT en uso (múltiplo de 4)
VolcarSAT:
        ld      bc,(0007h)      ; C = puerto de escritura del VDP (98h normalmente)
        ld      hl,3B80h        ; SAT en VRAM
        call    0053h           ; SETWRT
        ld      a,(NUMBYT)
        or      a
        jr      z,Fin
        ld      b,a             ; B = bytes a enviar (lo decrementa OUTI)
        ex      af,af'
        bit     6,a             ; ¿5º sprite en alguna línea?
        jr      z,Normal
        ld      hl,TOGGLE
        inc     (hl)
        bit     0,(hl)
        jr      z,Invertido     ; un cuadro sí, otro no
Normal: ld      hl,SATRAM
.l:     outi                    ; 18 T
        ld      a,(0000h)       ; 14 T  relleno para el VDP
        ld      a,(de)          ;  8 T  relleno
        jr      nz,.l           ; 13 T
        jr      Fin
Invertido:
        ld      hl,SATRAM+4
        ld      a,b
        ld      e,a
        ld      d,0
        add     hl,de           ; HL = final de la tabla + 4
        ld      de,-8
.s:     add     hl,de           ; retrocede 8: -4 del sprite anterior
        outi                    ;   y -4 de los 4 OUTI que avanzan HL
        ld      a,(ix+0)        ; relleno 21 T
        ld      a,(0000h)       ; relleno 14 T
        outi
        ld      a,(ix+0)
        ld      a,(0000h)
        outi
        ld      a,(ix+0)
        ld      a,(0000h)
        outi
        jr      nz,.s
Fin:    ld      a,(ix+0)
        ld      a,(0000h)
        ld      a,0D0h          ; Y = 208: fin de la lista de sprites
        out     (c),a
```

## Explicación
- El puerto del VDP se lee de 0007h de la BIOS, así funciona también en
  máquinas con el VDP en otro puerto.
- `OUTI` decrementa B y deja Z activo al llegar a 0, así el mismo contador de
  bytes sirve en las dos variantes; en la invertida B baja de 4 en 4.
- En el orden invertido HL avanza 4 con los OUTI y retrocede 8 con
  `ADD HL,DE`, de modo que recorre los sprites del último al primero.
- Las instrucciones `LD A,(IX+0)` y `LD A,(0000h)` no hacen nada útil: son
  **relleno** para respetar el tiempo mínimo entre accesos del TMS9918
  (unos 29 T en pantalla activa). Así la copia es segura aunque se alargue
  fuera del borrado vertical.
- Al final escribe D0h como Y del siguiente sprite: el VDP deja de procesar
  sprites ahí y no hace falta borrar el resto de la SAT.

## Excepciones
- Pensado para la SAT del modo SCREEN 2 en 3B80h (posición propia de Zanac).
- En MSX2 con sprites modo 2 (SCREEN 4+) hay además tabla de color por línea:
  esta rutina no basta.
- El relleno es conservador: en VBlank se podría prescindir de él.

## A favor
- Parpadeo solo cuando hace falta: si no hay 5º sprite la imagen es estable.
- Muy barato: la decisión es un bit de S#0 que ya se leyó para reconocer la
  interrupción.
- El terminador D0h reduce los bytes a enviar a los sprites activos.

## En contra
- Invertir el orden reparte el parpadeo solo entre dos grupos; con 6+ sprites
  en una línea algunos siguen desapareciendo la mitad del tiempo, y los del
  centro de la lista pueden desaparecer siempre. Una rotación cíclica
  (desplazar el inicio una entrada por cuadro) reparte mejor.
- El orden invertido cuesta más por el `ADD HL,DE` y el relleno.

## Alternativas
- Rotación cíclica del índice de inicio en la SAT.
- Reordenar en RAM por prioridad (jugador siempre visible) y rotar el resto.

## Referencias
- Desensamblado propio de Zanac (43E6h-4448h).
- Tiempos de acceso del VDP: https://map.grauw.nl/articles/vdp_tut.php
