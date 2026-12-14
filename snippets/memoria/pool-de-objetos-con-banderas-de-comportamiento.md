---
nombre: Pool de objetos de 32 bytes con banderas de comportamiento y autoliberación
categoria: memoria
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 4496h (buscar ranura), 4898h (banderas), 48D0h (liberar), 48DEh/48F8h (movimiento 8.8), 4942h (persecución)
ciclos: buscar ranura ~45 T por ranura ocupada; mover un eje ~110 T
tamano: ~120 bytes
etiquetas: [objetos, balas, pool, punto-fijo, 8.8, componentes, alineado]
sustituye_bios: ""
---

# Pool de objetos con banderas de comportamiento

## Descripción
Todas las entidades de Zanac (jugador, disparos, enemigos, balas enemigas,
explosiones) viven en una tabla de 26 ranuras de 32 bytes en E300h. Las 5
primeras son fijas (jugador, tres disparos, arma especial) y las 21
restantes son un pool para enemigos y sus balas. Crear una bala es buscar
la primera ranura con tipo 0. Cada ranura tiene un byte de banderas (+0Ch)
que dice qué partes del movimiento genérico se aplican: mover en Y, mover
en X, animar, perseguir en Y, perseguir en X. Una bala recta solo activa
"mover Y" y "mover X"; el resto no se ejecuta. Al salir de pantalla, la
ranura se libera sola.

## Rutina
```asm
; Ranura (32 bytes):
;  +00 tipo (0 = libre)   +01 Y   +02 X   +03 patrón  +04 color
;  +06 fracción Y  +07 fracción X  +08/09 velocidad Y (8.8)  +0A/0B vel. X
;  +0C banderas: b0 mover Y, b1 mover X, b2 animar, b3 perseguir Y, b4 perseguir X
;  +0D..+12 animación   +13/14 objetivo Y/X   +15/16 aceleración   +17 pasos

; Buscar ranura libre en el pool. Salida: HL = ranura, CF = 1 si está lleno
NuevaRanura:
        ld      hl,POOL         ; E3A0h
        ld      de,32
        ld      b,21
.b:     ld      a,(hl)
        or      a
        ret     z               ; libre (OR A deja CF = 0)
        add     hl,de
        djnz    .b
        scf                     ; lleno: la bala no sale
        ret

; Movimiento genérico de la ranura IX según sus banderas
Mover:  bit     3,(ix+0Ch)
        call    nz,PerseguirY
        bit     4,(ix+0Ch)
        call    nz,PerseguirX
        ld      c,(ix+0Ch)
        bit     0,c
        call    nz,MoverY
        bit     1,c
        call    nz,MoverX
        bit     2,c
        call    nz,Animar
        jp      EmitirSprite    ; ver lista-de-sprites-por-puntero

MoverY: ld      h,(ix+1)        ; HL = posición Y en 8.8 (entero, fracción)
        ld      l,(ix+6)
        ld      e,(ix+8)        ; DE = velocidad Y en 8.8 (con signo)
        ld      d,(ix+9)
        add     hl,de
        ld      (ix+1),h
        ld      (ix+6),l
        ld      a,h
        cp      0D0h            ; ¿ha salido por abajo (o por arriba, al dar la vuelta)?
        ret     c
Liberar:                        ; borra los 24 primeros bytes de la ranura
        push    ix
        pop     hl
        ld      (hl),0
        ld      e,l
        ld      d,h
        inc     de
        ld      bc,23
        ldir
        ret
; MoverX es igual con +2, +7, +0A/0B y límite D1h

; Persecución: acerca la velocidad Y al objetivo +13h, (ix+17h) veces
PerseguirY:
        ld      b,(ix+17h)
.p:     ld      a,(ix+13h)      ; Y objetivo
        ld      l,(ix+8)
        ld      h,(ix+9)        ; HL = velocidad
        ld      e,(ix+15h)
        ld      d,0             ; DE = aceleración
        cp      (ix+1)
        jr      z,.ok
        jr      c,.sube
        add     hl,de           ; objetivo debajo: acelera hacia abajo
        jr      .g
.sube:  or      a
        sbc     hl,de
.g:     ld      (ix+8),l
        ld      (ix+9),h
.ok:    djnz    .p
        ret
```

## Explicación
- **Tipo 0 = libre**: buscar ranura es un bucle de 4 instrucciones. El pool
  de enemigos está separado de las ranuras fijas del jugador, así que una
  lluvia de balas enemigas nunca le quita un disparo al jugador.
- **Pool lleno = la bala no sale**: el llamante mira el acarreo y no
  dispara. Es mejor que reciclar una ranura viva: el jugador no lo nota.
- **Punto fijo 8.8 partido**: el byte entero (+1) está junto a los otros
  bytes de la SAT y la fracción (+6) va aparte. `LD H,(IX+1) / LD L,(IX+6)`
  arma el número de 16 bits y `ADD HL,DE` mueve con velocidades
  fraccionarias (1/256 de píxel) y con signo.
- **Autoliberación**: Y >= D0h significa "fuera de pantalla" (por abajo o,
  con velocidad negativa, al pasar de 00h a FFh por arriba). No hace falta
  una pasada aparte para limpiar balas.
- **Banderas como componentes**: el mismo `Mover` sirve para balas rectas,
  balas que persiguen y enemigos animados. Cada bit que no está puesto
  ahorra la rutina entera.
- **Persecución por aceleración**: no calcula ángulos. Compara su Y con la
  Y objetivo y suma o resta una aceleración a la velocidad. Repetirlo
  (+17h) veces por cuadro da giros más cerrados.

## Coste
T-states con la espera M1 del MSX:
- `NuevaRanura`: ~45 T por ranura ocupada (`LD A,(HL)` 8, `OR A` 5,
  `RET Z` 6, `ADD HL,DE` 12, `DJNZ` 14). Con el pool medio lleno, ~500 T
  por bala creada.
- `MoverY` sin salir de pantalla: `CALL` 18 + 4 lecturas IX (84) + `ADD`
  12 + 2 escrituras IX (42) + `LD`/`CP`/`RET` 5+8+12 ≈ **180 T**.
- Comprobar las 5 banderas cuando no hay nada que hacer: ~150 T.
- Una bala recta completa (banderas + 2 ejes + emisión): ~650 T. Con 20
  balas, ~13.000 T por cuadro.

## Excepciones
- `Liberar` borra 24 bytes de 32: los 8 últimos (+18h..+1Fh) se conservan
  (el tipo anterior en +18h sirve al código de explosión).
- El límite D0h supone que nada vive por debajo de la línea 208; si el
  área de juego es más alta, cambiarlo.
- `NuevaRanura` empieza siempre por la primera ranura: con el pool casi
  lleno, crear balas sale caro. Ver Alternativas.

## A favor
- Un solo formato de ranura para todo: menos código y menos errores.
- Movimiento sub-píxel y con signo con un `ADD HL,DE`.
- Las balas se limpian solas.

## En contra
- 32 bytes por bala es mucho si solo necesita posición y velocidad
  (9 bytes). Firebird es aún más generoso: 128 bytes por ranura.
- Acceder con `(IX+n)` cuesta 21 T por byte; con muchas balas pesa.

## Alternativas
- **Pool solo de balas** con ranuras de 8 bytes y acceso por HL con `INC L`
  (ranuras alineadas para no cruzar páginas de 256): `LD A,(HL)` + `INC L`
  son 13 T por byte frente a 21 T de `(IX+n)`.
- **Búsqueda desde la última ranura liberada** (guardar su dirección) en
  vez de desde el principio.
- **Lista de libres**: el primer byte de cada ranura libre apunta a la
  siguiente libre; crear y liberar cuestan unas pocas instrucciones.
