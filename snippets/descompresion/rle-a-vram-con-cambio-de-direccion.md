---
nombre: Descompresión RLE directa a VRAM con saltos de dirección
categoria: descompresion
sistemas: [MSX1, MSX2, MSX2+]
origen: Pippols (Konami, 1985), 4320h (SETWRT + puerto), 4372h (bucle RLE), 4341h (3 tercios)
ciclos: 36 T por byte repetido, 43 T por byte literal (con M1 de MSX)
tamano: 38 bytes (descompresor + preparación del puerto)
etiquetas: [rle, vram, out-c, screen2, textos, compresion]
sustituye_bios: LDIRVM (005Ch) para pantallas y textos fijos
---

# Descompresión RLE directa a VRAM con saltos de dirección

## Descripción
Pippols guarda los gráficos fijos, los textos y los rótulos comprimidos con un
RLE muy simple y los descomprime **directamente al puerto del VDP**, sin búfer
en RAM. El formato admite un código especial que cambia la dirección de VRAM,
así que un solo flujo puede escribir varias líneas de texto en sitios
distintos de la pantalla. Una rutina auxiliar llama al descompresor tres veces
sumando 0800h para rellenar los tres tercios de SCREEN 2 con el mismo patrón.

Usa la BIOS solo para SETWRT (fijar la dirección) y escribe los datos con
`OUT (C),A`, con el puerto leído de la dirección 0007h de la BIOS.

## Formato del flujo
| Byte de control | Significado |
|---|---|
| `00h` | Fin |
| `01h-7Fh` = n | Repetir el byte siguiente n veces |
| `81h-FFh` = 80h+n | Copiar los n bytes siguientes tal cual |
| `80h` | Los 2 bytes siguientes son una dirección de VRAM nueva |

## Rutina
```asm
SETWRT  equ 0053h
VDP_DW  equ 0007h            ; BIOS: puerto de escritura de datos del VDP

; Entrada:  DE = flujo que empieza con una dirección de VRAM (2 bytes)
RLE_ConDireccion:
        ex   de,hl
        ld   e,(hl)
        inc  hl
        ld   d,(hl)          ; DE = dirección de VRAM leída del flujo
        ex   de,hl           ; HL = VRAM, DE = flujo
        inc  de
; Entrada:  HL = dirección de VRAM, DE = flujo comprimido
; Modifica: AF, BC, DE, HL (y AF', C' en PreparaVRAM)
RLE_VRAM:
        call PreparaVRAM     ; SETWRT HL y C' = puerto de datos
        exx
        ld   a,c
        exx
        ld   c,a             ; C = puerto de datos del VDP
.control:
        ld   a,(de)
        and  a
        ret  z               ; 00h: fin
        inc  de
        ld   b,a
        and  7Fh
        cp   b
        jr   z,.repite       ; bit 7 a 0: es una racha
        and  a
        jr   z,RLE_ConDireccion  ; 80h: nueva dirección de VRAM
        ld   b,a             ; B = número de literales
.literal:
        ld   a,(de)
        inc  de
        out  (c),a
        djnz .literal
        jr   .control
.repite:                     ; B = longitud de la racha
        ld   a,(de)
        out  (c),a
        djnz .repite
        inc  de
        jr   .control

PreparaVRAM:
        ex   af,af'
        call SETWRT          ; dirección de escritura = HL
        exx
        ld   a,(VDP_DW)
        ld   c,a             ; guardar el puerto en C'
        exx
        ex   af,af'
        ret

; Mismo flujo en los 3 tercios de SCREEN 2 (patrones o colores)
RLE_TresTercios:
        ld   b,3
.t:     push bc
        push de
        call RLE_VRAM
        ld   de,0800h
        add  hl,de           ; siguiente tercio
        pop  de
        pop  bc
        djnz .t
        ret
```

## Explicación
- `and 7Fh` seguido de `cp b` comprueba el bit 7 sin perder el valor: si el
  byte no cambia al quitarle el bit 7, es una racha. Si cambia, es un bloque de
  literales, salvo que el resultado sea 0 (byte 80h), que marca un cambio de
  dirección.
- En el código de cambio de dirección se reutiliza la entrada
  `RLE_ConDireccion`: lee la dirección nueva, vuelve a llamar a SETWRT y sigue
  con el mismo flujo. Así un único bloque de datos pinta, por ejemplo, el
  título y el pie de la pantalla de presentación.
- Pippols guarda el puerto en C' (el banco alternativo) para que sobreviva a
  llamadas que usan C. Con `exx / ld a,c / exx / ld c,a` lo pasa a C justo
  antes del bucle.
- En la racha relee `(DE)` en cada vuelta en lugar de guardarlo en un
  registro: cuesta 8 T por byte, pero deja libres los registros.
- `RLE_TresTercios` aprovecha que HL vuelve con la dirección que había antes
  (el descompresor no avanza HL; el VDP lleva su propio contador).

## Coste
- Racha: `ld a,(de)` 8 + `out (c),a` 14 + `djnz` 14 = **36 T por byte**.
- Literal: 8 + `inc de` 7 + 14 + 14 = **43 T por byte**.
- Por cada byte de control, unos 50 T más.
- LDIRVM de la BIOS ronda los 50-60 T por byte según la máquina y además
  obliga a tener los datos ya descomprimidos en RAM o ROM.
- Ambos bucles dejan al menos 29 T entre escrituras, que es lo que necesita
  el TMS9918 en SCREEN 2 durante la parte visible de la imagen.

## Excepciones
- Rachas y bloques de literales de 127 bytes como máximo. Un bloque más largo
  se parte en varios.
- No hay racha de longitud 0, y 80h no puede usarse como bloque literal vacío.
- Entre SETWRT y los `OUT` no puede entrar una interrupción que toque el VDP.
  En Pippols no pasa porque todo el juego corre dentro de la interrupción;
  fuera de ella habría que encerrar la llamada entre `DI` y `EI`.
- En VDP rápidos (V9938/V9958) en modos de mapa de bits sin tiempo de espera
  no hay problema; el límite lo pone el TMS9918.

## A favor
- Sin búfer en RAM: descomprime directo al VDP.
- Formato muy simple; el compresor cabe en unas líneas de Python.
- Un flujo puede escribir en varias zonas de la VRAM (textos en varias
  líneas, marcadores, rótulos).
- Leer el puerto de 0007h mantiene la compatibilidad con VDP externos.

## En contra
- RLE solo comprime bien zonas repetidas; para gráficos detallados es peor que
  un LZ (Pletter, ZX0, aPLib).
- Sigue usando SETWRT de la BIOS (con su `DI/EI` y su salto) por cada cambio
  de dirección.
- No sirve para leer y modificar: solo escribe.

## Alternativas
- Escribir la dirección con `OUT (99h)` dos veces en lugar de SETWRT (ver
  `snippets/bios/puertos-vdp-desde-bios.md` del PR de HYPE).
- Para rachas largas de un mismo valor, FILVRM o un bucle `OUT` desenrollado.
- Para gráficos grandes, un descompresor LZ que escriba a VRAM.

## Referencias
- MSX Assembly Page, tutorial del VDP (acceso a VRAM y tiempos):
  https://map.grauw.nl/articles/vdp_tut.php
- Guía del programador del TMS9918 de TI (tiempos de acceso en SCREEN 2):
  https://map.grauw.nl/resources/video/ti-vdp-programmers-guide.pdf
- MSX2 Technical Handbook, BIOS (SETWRT, LDIRVM):
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Appendix1.md
