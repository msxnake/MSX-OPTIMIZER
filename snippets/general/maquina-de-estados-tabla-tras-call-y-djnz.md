---
nombre: Máquina de estados con tabla tras CALL y subestados con DJNZ
categoria: general
sistemas: [MSX1, MSX2, MSX2+]
origen: Pippols (Konami, 1985), 4035h (despachador), 403Ch-4142h (estados del juego)
ciclos: ~95 T el despacho; 9 T por cada subestado descartado
tamano: 7 bytes el despachador (+ 2 subrutinas auxiliares compartidas)
etiquetas: [maquina-de-estados, tabla-de-saltos, jp-hl, djnz, pila]
sustituye_bios: ninguna
---

# Máquina de estados con tabla tras CALL y subestados con DJNZ

## Descripción
Todo el flujo de Pippols (título, demo, inicio de fase, juego, muerte, fin de
partida) es una máquina de estados de dos niveles guardada en dos bytes
seguidos: estado y subestado. El estado se elige con una **tabla de
direcciones escrita justo detrás del CALL** al despachador. El subestado se
elige dentro de cada estado con una **cascada de DJNZ**, sin comparaciones.

Zanac usa la misma idea de "datos detrás del CALL" para textos
(`snippets/general/datos-en-linea-tras-call.md`, PR 2); aquí sirve para saltar.

## Rutina
```asm
Estado    equ 0E000h         ; estado principal
SubEstado equ 0E001h         ; justo detrás: se leen juntos con LD BC,(nn)

PasoDeJuego:                 ; se llama una vez por fotograma
        ld   bc,(Estado)     ; C = estado, B = subestado
        ld   a,c
        call SaltaTabla
        dw   EstTitulo, EstDemo, EstInicioFase, EstJuego, EstMuerte

; Entrada:  A = índice (0-127); la tabla está detrás del CALL
; Conserva: BC (el subestado llega intacto al destino)
SaltaTabla:
        add  a,a
        pop  hl              ; HL = tabla (la "dirección de retorno")
        add  a,l
        ld   l,a
        jr   nc,.sin
        inc  h
.sin:   ld   e,(hl)
        inc  hl
        ld   d,(hl)
        ex   de,hl
        jp   (hl)            ; el RET del destino vuelve al llamador
                             ; de PasoDeJuego

EstInicioFase:
        djnz .no1            ; B = 1
        ;   ... subestado 1: esperar a que termine la música
        ret
.no1:   djnz .no2            ; B = 2
        ;   ... subestado 2: contar hacia atrás
        ret
.no2:                        ; B = 0 o B >= 3
        ;   ... dibujar la fase y pasar al subestado siguiente
        ld   hl,SubEstado
        inc  (hl)
        ret
```

Truco extra de Pippols: en los estados de menú (estado < 3) añade una
"continuación" antes de despachar, para que al acabar el estado se lean los
controles sin tener que repetir el `CALL` en cada uno:
```asm
        ld   a,(Estado)
        cp   3
        jr   nc,.sigue
        ld   hl,MiraBotonInicio
        push hl              ; el RET del estado saltará aquí
.sigue: ...                  ; despacho normal
```

## Explicación
- El `CALL SaltaTabla` apila la dirección de la tabla. `POP HL` la recoge
  como puntero y además la quita de la pila, así que nunca se vuelve a ella:
  el `RET` del estado elegido vuelve directamente a quien llamó a
  `PasoDeJuego` (es un salto de cola).
- `LD BC,(nn)` carga estado y subestado de una vez (C = el primero en
  memoria, B = el segundo). B queda listo para el `DJNZ`.
- Cascada de `DJNZ`: cada uno resta 1 a B y salta si no es 0. Con B = 1 se
  ejecuta el primer bloque, con B = 2 el segundo, etc. El último bloque, sin
  `DJNZ`, recoge B = 0 y cualquier valor mayor, y suele ser el de
  preparación que hace `INC (SubEstado)`.
- Al cambiar de estado basta con `INC (Estado)` y poner el subestado a 0.
- En Pippols `SaltaTabla` está repartida en dos rutinas compartidas por todo
  el juego: "HL += A" (402Bh) y "DE = (HL + A)" (69CCh).

## Coste
- Despacho: `ld bc,(nn)` 21 + `ld a,c` 5 + `call` 18 + `add a,a` 5 +
  `pop hl` 11 + suma 21-27 + lectura 23 + `ex de,hl` 5 + `jp (hl)` 5 ≈ **95 T**.
- Cada subestado que no toca: `DJNZ` tomado, 14 T. El que toca: 9 T.
- Una cadena `CP n / JP Z` costaría 8 + 11 = 19 T por comparación y 5 bytes,
  frente a 14 T y 2 bytes de cada `DJNZ`.

## Excepciones
- Máximo 128 entradas por tabla (`ADD A,A` sobre 8 bits).
- `DJNZ` solo alcanza ±128 bytes: cada bloque de subestado tiene que ser
  corto o saltar a una rutina.
- El orden B = 1, 2, ..., resto es poco intuitivo: el primer bloque no es el
  subestado 0.
- Los estados no pueden contar con encontrar nada útil en la pila por encima
  de su dirección de retorno.

## A favor
- Añadir un estado es añadir una palabra a la tabla.
- Subestados sin comparaciones ni tablas adicionales.
- La continuación con `PUSH` evita repetir código común al final de varios
  estados.

## En contra
- La tabla en línea confunde a los desensambladores (la interpretan como
  código).
- Con muchos subestados la cascada de `DJNZ` se vuelve lenta para los últimos.

## Alternativas
- `RST` como despachador para ahorrar 2 bytes por llamada (si la página 0 es
  RAM o el cartucho controla los vectores).
- Guardar directamente la dirección del estado actual en RAM y hacer
  `LD HL,(EstadoPtr) / JP (HL)`: más rápido, pero menos legible y sin
  subestados numéricos.

## Referencias
- Z80 Bits (rutinas Z80 recopiladas en la MSX Assembly Page):
  https://map.grauw.nl/sources/external/z80bits.html
