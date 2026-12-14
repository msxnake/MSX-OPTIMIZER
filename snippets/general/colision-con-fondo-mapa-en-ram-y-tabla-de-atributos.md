---
nombre: Colisión de balas con el fondo con un mapa de tiles en RAM y una tabla de atributos alineada
categoria: general
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987), 48BFh (dirección en el mapa), 4906h (atributo), uso en 77BBh
ciclos: ~200 T por consulta
tamano: ~35 bytes + 256 bytes de tabla
etiquetas: [colisiones, balas, fondo, tiles, mapa, alineado-256, scroll]
sustituye_bios: ""
---

# Colisión con el fondo: mapa en RAM y tabla de atributos alineada

## Descripción
Firebird es SCREEN 5 (mapa de bits), pero guarda en RAM un **mapa de tiles
de 32×32** (E000h-E3FFh) de lo que se ve, como si fuera SCREEN 2. Para
saber si una bala enemiga choca con una pared no lee la VRAM: convierte
(Y + scroll, X) en una dirección del mapa, lee el número de tile y con él
indexa una tabla de 256 atributos alineada en C900h. Un bit del atributo
dice si el tile es sólido. Todo sin multiplicaciones y con el resultado en
el acarreo.

## Rutina
```asm
MAPA    equ 0E000h      ; 32 filas x 32 columnas, circular con el scroll
ATRIB   equ 0C900h      ; 256 bytes, uno por tile; bit 2 = sólido
SCROLL  equ 0C385h      ; desplazamiento vertical (R#23)

; Entrada: E = Y en pantalla, D = X
; Salida:  CF = 1 si el tile es sólido; A = número de tile
TileSolido:
        ld      a,(SCROLL)
        add     a,e             ; Y en el mapa (da la vuelta a 256 = 32 filas)
        rrca
        rrca
        rrca
        and     1Fh
        ld      h,a             ; H = fila (0-31)
        ld      a,d             ; A = X
        srl     h               ; H:A >> 3 = fila*32 + X/8
        rra
        srl     h
        rra
        srl     h
        rra
        ld      l,a
        ld      de,MAPA
        add     hl,de           ; HL -> tile
        ld      e,(hl)
        ld      d,ATRIB/256     ; tabla alineada: DE = ATRIB + tile
        ld      a,(de)
        rrca
        rrca
        rrca                    ; CF = bit 2 del atributo
        ld      a,e
        ret

; Uso en el movimiento de las balas (77BBh):
;       bit  0,(ix+11h)         ; ¿esta bala atraviesa paredes?
;       jr   nz,.sinFondo
;       ld   e,(ix+3)           ; Y
;       ld   d,(ix+5)           ; X
;       call TileSolido
;       jr   c,Liberar          ; chocó: la bala desaparece
```

## Explicación
- **Fila*32 + columna sin multiplicar**: con H = fila y A = X, el par H:A
  vale fila*256 + X. Desplazarlo 3 bits a la derecha da fila*32 + X/8,
  justo el índice en un mapa de 32 columnas. Son 3 parejas `SRL H / RRA`.
- **Mapa circular**: `Y + scroll` se hace en 8 bits, así que da la vuelta a
  las 256 líneas igual que R#23. El mapa de 32 filas cubre exactamente esas
  256 líneas y se rellena por filas a medida que avanza el scroll.
- **Tabla alineada**: con ATRIB en una dirección múltiplo de 256, el
  número de tile es el byte bajo de la dirección. `LD D,n / LD A,(DE)` en
  lugar de sumar.
- **Bit al acarreo**: tres `RRCA` llevan el bit 2 al acarreo para usar
  `JR C` directamente. Otros bits del atributo (agua, destructible...) se
  consultan igual desde A.
- **Bandera por bala** (+11h bit 0): unas balas atraviesan paredes y otras
  no, sin rutinas distintas.

## Coste
T-states con la espera M1 del MSX: `CALL` 18 + `LD A,(nn)` 14 + `ADD` 5 +
3 `RRCA` 15 + `AND` 8 + `LD` 5+5 + 3×(`SRL H` 10 + `RRA` 5) 45 + `LD L,A` 5
+ `LD DE` 11 + `ADD HL,DE` 12 + `LD E,(HL)` 8 + `LD D,n` 8 + `LD A,(DE)` 8 +
3 `RRCA` 15 + `LD A,E` 5 + `RET` 11 ≈ **200 T** por consulta.
Leer el mismo dato de la VRAM pide fijar la dirección (2 `OUT` + `DI`/`EI`)
y esperar al VDP: más lento y, sobre todo, se pelea con los volcados de la
ISR.

## Excepciones
- El mapa en RAM debe estar al día con lo que se ve: hay que escribirlo a
  la vez que se dibuja cada fila nueva del fondo.
- Solo mira un punto (el origen de la bala). Para una bala de 8×8 o mayor,
  comprobar el centro (sumar 4 a Y y X antes) da mejor resultado que la
  esquina.
- MAPA debe empezar en una dirección donde `ADD HL,DE` no se salga
  (E000h + 3FFh como máximo).

## A favor
- Colisión con el fondo sin tocar la VRAM.
- La tabla de atributos permite cambiar qué tiles son sólidos por fase sin
  tocar el código.
- Sirve en MSX1 tal cual con la tabla de nombres copiada en RAM.

## En contra
- 1 KB de RAM para el mapa y 256 bytes para la tabla.
- ~200 T por bala y cuadro: con muchas balas conviene repartir (ver
  Alternativas).

## Alternativas
- **Repartir la prueba**: el fondo no cambia de un cuadro a otro y una
  bala se mueve 1-3 píxeles, así que basta mirar cada bala cada 2 o 4
  cuadros (`LD A,(CUADRO) / XOR índice / AND 3 / JR NZ`).
- **Guardar la dirección del tile en la bala**: si la bala va en línea
  recta, se actualiza sumando ±1 o ±32 al cruzar el borde de un tile en
  lugar de recalcularla.
