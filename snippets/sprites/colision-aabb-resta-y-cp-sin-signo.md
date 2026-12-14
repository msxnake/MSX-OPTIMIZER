---
nombre: Colisión de balas con el jugador con una resta y un CP sin signo por eje
categoria: sprites
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987), 7FD0h-801Ah (bancos iniciales del mapper)
ciclos: ~51 T por bala que falla en Y, ~97 T si falla en X
tamano: ~45 bytes
etiquetas: [colisiones, balas, aabb, exx, cp-sin-signo]
sustituye_bios: ""
---

# Colisión de balas con una resta y un CP sin signo

## Descripción
Para saber si una bala enemiga toca al jugador, Firebird no calcula las dos
cajas ni compara cuatro bordes. Antes del bucle resta al jugador el tamaño
de la bala, y por cada bala hace `(bala - origen)` y compara el resultado
**sin signo** con el ancho de la zona de choque. Si la bala está antes del
origen, la resta da la vuelta (un número grande) y la misma comparación la
descarta. Un eje = 4 instrucciones.

## Rutina
```asm
; Balas enemigas: 8 ranuras de 128 bytes desde DC00h
;   +0 tipo (0 = libre)  +3 Y (byte entero de un 8.8)  +5 X (ídem)
; JUG_Y = C80Bh, JUG_X = C809h

ChoqueBalas:
        ld      a,(ESTADO_JUG)  ; C80Dh: muerto / explotando
        cp      3
        ret     nc              ;   -> ni se mira
        ld      a,(INVULNERABLE); C858h
        or      a
        ret     nz              ;   -> ni se mira
        ld      a,(JUG_Y)
        sub     16              ; origen Y de la zona de choque
        ld      e,a
        ld      a,(JUG_X)
        sub     6               ; origen X
        ld      d,a
        exx                     ; D'E' = origen, fijo durante todo el bucle
        ld      ix,BALAS        ; DC00h
        ld      b,8
.bucle: ld      a,(ix+0)
        or      a
        jr      z,.sig
        push    bc
        call    .prueba
        exx                     ; vuelve al banco normal (B = contador)
        pop     bc
.sig:   ld      de,128
        add     ix,de
        djnz    .bucle
        ret

.prueba:
        exx                     ; D'E' a la vista
        ld      a,(ix+3)
        sub     e               ; A = Y_bala - origen_Y
        cp      16              ; 0..15 -> dentro; negativo = 240..255 -> fuera
        ret     nc
        ld      a,(ix+5)
        sub     d
        cp      12              ; zona de 12 píxeles de ancho
        ret     nc
        push    de
        call    QuitarBala      ; libera la ranura y sus sprites
        pop     de
        ld      hl,IMPACTOS     ; C834h
        dec     (hl)
        ret
```

## Explicación
- **Truco sin signo**: `x - origen` está en [0, ancho) solo si
  `origen <= x < origen + ancho`. Si `x < origen`, la resta da un valor
  >= 256 - ancho, mayor que el ancho, y `CP` deja CF = 0 igual que si la
  bala estuviera demasiado lejos. Una comparación cubre los dos lados.
- **Tamaño de la bala en el origen**: restar 16 a Y y 6 a X antes del
  bucle convierte "¿se solapan dos cajas?" en "¿está el punto de la bala
  dentro de una caja algo mayor?". Es la suma de Minkowski hecha a mano y
  una sola vez.
- **Origen en los registros alternativos**: D'E' no se toca en todo el
  bucle. Cada prueba entra con `EXX` y sale con `EXX`: 10 T en lugar de
  dos lecturas de memoria.
- **Salida temprana del bucle entero**: si el jugador está explotando o es
  invulnerable, no se recorre ninguna bala.

## Coste
T-states con la espera M1 del MSX:
- Prueba que falla en Y: `EXX` 5 + `LD A,(IX+3)` 21 + `SUB E` 5 + `CP n` 8
  + `RET NC` 12 ≈ **51 T** (+ `CALL`/`EXX` del bucle).
- Prueba que falla en X: ≈ **97 T**.
- Ranura vacía: `LD A,(IX+0)` 21 + `OR A` 5 + `JR Z` 13 + avance 11+17+14
  ≈ 81 T.
- Compárese con la prueba por intervalos de Zanac
  ([colision-por-intervalos-con-hitbox-por-patron](colision-por-intervalos-con-hitbox-por-patron.md)):
  ~175 T por blanco que falla en Y.

## Excepciones
- Las coordenadas deben ser bytes sin signo con el mismo origen para
  jugador y balas. Si el jugador está cerca del borde (Y < 16), `SUB 16`
  da la vuelta y la zona de choque también: funciona igual porque toda la
  aritmética es módulo 256, salvo si la zona cruza de verdad el borde de
  la pantalla y hay balas en el otro extremo.
- Todas las balas comparten el mismo tamaño de zona. Para tamaños
  distintos, guardar ancho y alto en la ranura (`CP (IX+n)`, 21 T en vez
  de 8) o agrupar las balas por tamaño.
- Los registros alternativos quedan ocupados: la ISR debe guardarlos si
  los usa.

## A favor
- La colisión más barata posible sin tablas: 4 instrucciones por eje.
- Se puede aplicar igual a disparo del jugador contra enemigo.
- El orden Y primero descarta antes en un matamarcianos vertical, donde
  casi todas las balas están lejos en Y.

## En contra
- Caja rectangular fija; no se ajusta a la forma de cada sprite.
- Con `(IX+n)` cada lectura cuesta 21 T: con ranuras pequeñas recorridas
  con HL se baja más (ver Alternativas).

## Alternativas
- Balas en ranuras de 4 u 8 bytes recorridas con HL: `LD A,(HL)` 8 T en
  vez de 21, y `SUB E / CP n / JR NC` dentro del bucle sin `CALL`. Por
  bala que falla en Y: ~40 T en total.
- Si hay más de 8-10 balas, repartir la prueba: balas pares en cuadros
  pares y viceversa. A 60 Hz una bala recorre pocos píxeles entre dos
  pruebas; agrandar la zona 1-2 píxeles compensa.
