---
nombre: SAT como pool persistente de sprites con la Y como marca de libre
categoria: sprites
sistemas: [MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987), 6D90h-6E33h (reservar), 6A83h y 77DEh (liberar), 6F10h (anotar)
ciclos: reservar ~60 T por sprite examinado; liberar ~60 T por sprite
tamano: ~110 bytes
etiquetas: [sprites, SAT, pool, msx2, sprites-dos-capas, CC, balas]
sustituye_bios: ""
---

# SAT como pool persistente con la Y como marca de libre

## Descripción
Al contrario que Zanac, Firebird **no reconstruye la SAT** cada cuadro. La
copia en RAM (E600h) es un almacén de sprites: cada objeto, al nacer,
reserva los que necesita y apunta sus posiciones en su propia ranura; cada
cuadro solo escribe Y y X en esas posiciones; al morir los devuelve. La
marca de "libre" es el propio byte Y del sprite: E0h = libre (y oculto,
porque está fuera del área visible), E1h = reservado pero aún sin colocar.
Cuando un objeto pide varios sprites, busca primero **parejas contiguas**
que empiecen en posición par, para poder hacer sprites de dos capas de
MSX2 (el segundo con el bit CC, que mezcla colores con el anterior).

## Rutina
```asm
; SATRAM = E600h; los 10 primeros sprites (E600h-E627h) son fijos (jugador...)
; POOL   = E628h; NPOOL = nº de sprites del pool (C4A8h)
; Ranura del objeto (128 bytes, alineada a 128):
;   +20h = nº de sprites, +21h, +26h, +2Bh... = desplazamiento de cada uno
;          dentro de POOL (0, 4, 8...) en saltos de 5 bytes

; Reservar C sprites (C par, >= 2) para el objeto apuntado por OBJ.
; Versión limpia de 6D90h. Salida: CF = 1 si no hubo sitio (no reserva nada).
Reservar:
        ld      de,0            ; D = desplazamiento en POOL, E = nº anotados
        ld      hl,POOL
        ld      a,(NPOOL)
        srl     a
        ld      b,a             ; B = parejas a examinar
.par:   ld      a,(hl)
        cp      0E0h            ; ¿sprite par libre?
        jr      nz,.sig
        push    hl
        inc     l
        inc     l
        inc     l
        inc     l
        ld      a,(hl)          ; ¿y el impar siguiente?
        pop     hl
        cp      0E0h
        jr      nz,.sig
        push    bc
        ld      b,2
.dos:   ld      (hl),0E1h       ; reservado (sigue oculto)
        call    Anotar
        inc     e
        inc     d
        inc     d
        inc     d
        inc     d
        inc     l
        inc     l
        inc     l
        inc     l
        djnz    .dos
        pop     bc
        dec     c
        dec     c
        ret     z               ; todos conseguidos (CF = 0)
        djnz    .par            ; HL y D ya apuntan a la pareja siguiente
        jr      .falta
.sig:   ld      a,l             ; saltar la pareja entera (8 bytes)
        add     a,8
        ld      l,a
        ld      a,d
        add     a,8
        ld      d,a
        djnz    .par
.falta: ; no hay sitio para todos: devolver los E ya anotados
        ...                     ; por cada uno: POOL[desp] = E0h
        scf
        ret

; Anotar: guarda D (desplazamiento) en la entrada E de la ranura
Anotar: push    hl
        ld      hl,(OBJ)        ; E803h: ranura en curso
        ld      a,e
        add     a,a
        add     a,a
        add     a,e             ; A = 5*E
        add     a,21h
        add     a,l             ; ranura alineada: sin acarreo a H
        ld      l,a
        ld      (hl),d
        pop     hl
        ret

; Liberar: borra la ranura IX y oculta sus sprites
Liberar:
        push    ix
        pop     hl
        ld      (hl),0          ; tipo = libre
        set     5,l             ; HL = ranura + 20h (ranura alineada a 128)
        ld      a,(hl)
        and     a
        ret     z
        ld      b,a             ; nº de sprites
        inc     l
.l:     ld      a,(hl)          ; desplazamiento en POOL
        ld      de,POOL
        add     a,e
        ld      e,a             ; POOL alineado: E600h+28h+desp < E700h
        ld      a,0E0h
        ld      (de),a          ; Y = E0h: libre y fuera de pantalla
        ld      a,l
        add     a,5
        ld      l,a
        djnz    .l
        ret
```

`Reservar` está reescrita para que se lea de un tirón; el original
(6D90h) hace lo mismo y además admite un número impar de sprites y busca
un sprite suelto cuando la petición es de 1. La devolución (`.falta`) es
el mismo bucle que `Liberar`, recorriendo las E entradas anotadas.

## Explicación
- **Y como bandera**: en sprites modo 2 (SCREEN 4 en adelante) un sprite
  con Y = E0h-E1h cae por debajo de las 212 líneas y no se ve, pero
  tampoco es D8h, que cortaría la lista. Así un sprite libre ya está
  oculto: liberar es una sola escritura.
- **Parejas en posición par**: los sprites de dos capas de MSX2 (segundo
  sprite con CC = 1 en su tabla de color) deben ser consecutivos y el de
  número menor manda. Reservar por parejas alineadas lo garantiza.
- **Todo o nada**: si no hay sitio para todos los sprites del objeto, se
  devuelven los cogidos. Nunca aparece medio enemigo.
- **Alineaciones**: ranuras a 128 bytes (`SET 5,L` en lugar de sumar 20h)
  y POOL dentro de una página de 256 (`ADD A,E` sin acarreo a D).

## Coste
T-states con la espera M1 del MSX:
- Liberar: ~50 T fijos + ~60 T por sprite. Una bala de un sprite: ~110 T.
- Reservar: ~60 T por pareja examinada; con el pool medio lleno y 16
  parejas, ~500 T. Solo se paga al nacer el objeto.
- Por cuadro, cada objeto solo escribe su Y y X en las posiciones
  anotadas: no hay que copiar patrón ni color si no cambian.

## Excepciones
- La SAT en VRAM sigue necesitando el volcado completo (128 bytes) o el
  doble búfer de Firebird
  ([sat-doble-buffer-msx2-con-scroll-vertical](sat-doble-buffer-msx2-con-scroll-vertical.md),
  en el PR de Firebird).
- Con scroll vertical por R#23 los sprites se desplazan con la pantalla.
  Firebird guarda E0h en la copia en RAM y suma el scroll a todas las Y al
  volcar, así que E0h siempre cae por debajo de la línea 212.
- Pensado para MSX2. En MSX1 la Y = E0h también oculta (queda bajo las 192
  líneas), pero no hay sprites de dos capas: reservar por parejas sobra y
  se puede reservar de uno en uno.

## A favor
- Cada objeto tiene sprites fijos: válido para sprites de dos capas y
  para saber en todo momento qué sprite es de qué objeto.
- Liberar y ocultar es lo mismo.
- No hay reconstrucción de la SAT cada cuadro.

## En contra
- Hay que reservar y liberar: un objeto que muere sin liberar deja sprites
  "fantasma" ocupados.
- La prioridad entre objetos depende del orden de reserva, no de su tipo.
- La fragmentación puede impedir encontrar una pareja libre aunque haya
  dos sprites sueltos.

## Alternativas
[Lista de sprites por puntero](lista-de-sprites-por-puntero-solo-objetos-vivos.md)
(Zanac): sin reservas, más simple en MSX1, pero el índice de cada sprite
cambia de un cuadro a otro.
