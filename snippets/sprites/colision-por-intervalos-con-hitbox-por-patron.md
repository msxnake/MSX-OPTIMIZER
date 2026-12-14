---
nombre: Colisión por intervalos con caja según el patrón y blancos fijos
categoria: sprites
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 44A6h-45C8h (prueba), 453Eh (cambio de tipo), tabla de márgenes 45C9h
ciclos: ~265 T preparar la caja del objeto; ~175-290 T por blanco comprobado
tamano: ~110 bytes
etiquetas: [colisiones, balas, hitbox, exx, registros-alternativos, tabla]
sustituye_bios: ""
---

# Colisión por intervalos con caja según el patrón

## Descripción
Zanac nunca compara "todos contra todos". Cada enemigo comprueba solo las
ranuras fijas donde pueden estar sus rivales: el jugador (E300h, tipo 81h),
los tres disparos del jugador (E320h, E340h, E360h, tipo 82h) y el arma
especial (E380h, tipo 83h). Con 21 enemigos eso son como mucho 21×5 pruebas,
no 26×26. La caja de cada sprite 16×16 se recorta con un margen que depende
del patrón, sacado de una tabla. La caja del enemigo se calcula **una sola
vez** y se guarda en BC (eje Y) y BC' (eje X), así que cada prueba contra un
blanco solo calcula la caja del blanco.

## Rutina
```asm
; Ranura: +1 Y, +2 X, +3 patrón (múltiplo de 2), Y >= F0h = fuera de juego
; MARGEN: 2 bytes por patrón/2: margen vertical, margen horizontal

; Caja del objeto IX:  B = arriba, C = abajo ; B' = izq., C' = der.
CajaIX: ld      a,(ix+3)
        srl     a
        ld      e,a
        ld      d,0
        ld      hl,MARGEN
        add     hl,de           ; HL -> márgenes de este patrón
        ld      a,(ix+1)
        ld      d,a
        ld      e,(hl)          ; margen Y
        add     a,e
        ld      b,a             ; arriba = Y + m
        ld      a,d
        add     a,16
        sub     e
        inc     hl
        ld      c,a             ; abajo = Y + 16 - m
        push    bc
        ld      a,(ix+2)        ; igual para X
        ld      d,a
        ld      e,(hl)
        add     a,e
        ld      b,a
        ld      a,d
        add     a,16
        sub     e
        ld      c,a
        exx                     ; B'C' = eje X
        pop     bc              ; BC  = eje Y
        ret

; ¿Choca el blanco IY con la caja de CajaIX?  Salida: CF = 1 si choca
ChocaIY:
        ld      a,(iy+3)        ; mismos márgenes por patrón
        srl     a
        ld      e,a
        ld      d,0
        ld      hl,MARGEN
        add     hl,de
        ld      a,(iy+1)
        cp      0F0h
        ret     nc              ; blanco fuera: CF = 0
        ld      d,a
        ld      e,(hl)
        add     a,e             ; A = arriba del blanco
        cp      b
        jp      nc,.y2          ; arriba_blanco >= arriba_obj
        ld      a,d             ; arriba_blanco < arriba_obj:
        add     a,16            ;   choca si abajo_blanco >= arriba_obj
        sub     e
        cp      b
        ccf
        ret     nc
        jr      .ejeX
.y2:    cp      c               ; choca si arriba_blanco < abajo_obj
        ret     nc
.ejeX:  inc     hl
        ld      a,(hl)
        exx                     ; ahora B,C = límites X del objeto
        ld      e,a
        ld      a,(iy+2)
        cp      0F0h
        ret     nc              ; (vuelve con el banco alternativo activo)
        ld      d,a
        add     a,e
        cp      b
        jp      nc,.x2
        ld      a,d
        add     a,16
        sub     e
        cp      b
        ccf
        exx
        ret
.x2:    cp      c
        exx
        ret

; Uso típico (enemigo frente a los disparos del jugador):
;       call CajaIX
;       ld   iy,DISPARO1
;       ld   a,(iy+0) / cp 82h / jr nz,.no
;       call ChocaIY / jr c,Impacto
```

Tras el impacto (453Eh) no se llama a ninguna rutina de "muerte": el tipo
de los dos objetos se sustituye por el que indica una tabla
(`tipo = TABLA[tipo AND 7Fh]`), y el tipo antiguo se guarda en +18h. El
siguiente cuadro el despacho por tipo ya ejecuta la explosión.

## Explicación
- **Solapamiento con dos comparaciones**: dos intervalos [a1,a2) y [b1,b2)
  se tocan si `b1 >= a1 y b1 < a2` o `b1 < a1 y b2 >= a1`. El código
  pregunta primero cuál de los dos empieza antes y hace una sola
  comparación más. El resultado queda en el acarreo (CF = choque) sin
  ramas extra: `cp b / ccf / ret nc`.
- **Registros alternativos**: los límites X del objeto viven en B'C'. Un
  `EXX` cambia de eje sin cargar nada de memoria.
- **Márgenes por patrón**: la tabla da 2 bytes por patrón. Por ejemplo, una
  bala de 4×4 dibujada en un sprite 16×16 llevaría márgenes de 6. Así la
  colisión se ajusta al dibujo sin rutinas distintas por tipo.
- **Y >= F0h** marca objetos que no cuentan (saliendo o muertos).

## Coste
T-states con la espera M1 del MSX, incluido el `CALL`. `CajaIX` ≈ 265 T
(tres accesos IX de 21 T, `SRL A` 10, `ADD HL,DE` 12, `PUSH`/`POP`...),
una vez por enemigo. `ChocaIY` ≈ 175 T si falla en Y y ≈ 290 T si llega a
comprobar X. Con 21 enemigos y 5 blancos el peor caso ronda
21×(265+5×290) ≈ 36.000 T, más de la mitad de un cuadro de 60 Hz
(≈ 59.700 T). En la práctica la
mayoría de las ranuras de disparo están vacías (se descartan con
`ld a,(iy+0) / cp 82h`, ~35 T) y la mayoría de pruebas fallan en Y.

## Excepciones
- Las coordenadas son de 8 bits sin signo: un objeto que asoma por el borde
  (X cerca de 0 o de 255) puede dar falsos negativos porque `Y+16` se
  desborda. Zanac lo esquiva con el límite F0h.
- `ChocaIY` vuelve a veces con el banco alternativo activo (en el `RET NC`
  tras `(iy+2)`): el llamante solo debe mirar el acarreo y volver a llamar
  a `CajaIX` si necesita BC otra vez. Ojo si la ISR usa los registros
  alternativos sin guardarlos.
- Las ranuras de los blancos tienen que ser fijas y conocidas.

## A favor
- Coste lineal (enemigos × blancos fijos), no cuadrático.
- Caja ajustada a cada dibujo con una tabla de 2 bytes por patrón.
- El impacto es un cambio de tipo por tabla: cero código de "muerte".

## En contra
- Lento por prueba comparado con la resta y `CP` sin signo de Firebird
  ([colision-aabb-resta-y-cp-sin-signo](colision-aabb-resta-y-cp-sin-signo.md)):
  allí son ~51 T por bala que falla en Y.
- Cuatro accesos indexados por blanco (`(iy+n)`, 21 T cada uno).

## Alternativas
Para balas, invertir la prueba: calcular una vez la caja del **jugador**
desplazada (Y-alto_bala, X-ancho_bala) y por bala hacer
`ld a,(ix+1) / sub e / cp alto / ret nc`. Es la técnica de Firebird y
cuesta 4 instrucciones por eje.
