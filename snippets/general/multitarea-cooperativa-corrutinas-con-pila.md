---
nombre: Multitarea cooperativa con 16 corrutinas, cada una con su pila
categoria: general
sistemas: [MSX1, MSX2, MSX2+]
origen: Bubble Bobble (Taito, 1987, MSX2), planificador en 4231h, ceder turno en 41EDh/41F3h/4266h, crear tarea en 4203h
ciclos: ~125 T reanudar una tarea + ~150 T ceder turno; ~40 T por tarea dormida revisada
tamano: ~110 bytes (planificador + ceder + crear)
etiquetas: [corrutinas, multitarea, pila, planificador, exx, interrupciones]
sustituye_bios:
---

# Multitarea cooperativa con 16 corrutinas, cada una con su pila

## Descripción
Bubble Bobble no tiene un bucle principal con una máquina de estados por
objeto. Tiene **16 tareas** (jugador 1, jugador 2, enemigos, burbujas,
marcador, música de fondo...) escritas como código lineal normal. Cuando una
tarea ha hecho su trabajo del cuadro llama a `Espera` con el número de
cuadros que quiere dormir; la rutina guarda todos sus registros **en la pila
de la propia tarea**, se queda con su SP y vuelve al planificador. En el
cuadro en que su contador llega a 0, el planificador recupera ese SP, saca los
registros y hace `RET`: la tarea sigue justo después de su `call Espera`,
como si nada.

El planificador se ejecuta una vez por cuadro desde la interrupción (ver
[juego-dentro-de-h-keyi-con-anti-reentrada](../bios/juego-dentro-de-h-keyi-con-anti-reentrada.md)).

## Rutina
```asm
; Tablas en RAM (direcciones del juego):
;   TIMER  = C000h  16 bytes: cuadros que le faltan a cada tarea (0 = parada)
;   SPTAB  = C010h  16 palabras: SP guardado de cada tarea
;   PILAS  = C12Fh  256 bytes de pila por tarea (tarea n en C12Fh + n*256)
;   TAREA  = D030h  puntero a TIMER[n] de la tarea en curso
;   SPPLAN = D063h  SP del planificador mientras corre una tarea
;   TMP    = D067h  palabra temporal

; --- Planificador: llamar una vez por cuadro ---
Planificador:
        ld   hl,TIMER
Plan_sig:   ld   a,(hl)
        and  a
        jr   z,Plan_dormida       ; 0 = tarea parada
        dec  (hl)
        jr   nz,Plan_dormida      ; aún le quedan cuadros
        ld   (TAREA),hl
        sla  l                ; L = 2n (TIMER está alineada a 256)
        ld   a,low SPTAB
        add  a,l
        ld   l,a              ; HL = &SPTAB[n]
        ld   (SPPLAN),sp
        ld   e,(hl)
        inc  hl
        ld   d,(hl)
        ex   de,hl
        ld   sp,hl            ; pila de la tarea
        pop  iy
        pop  ix
        pop  hl
        pop  de
        pop  bc
        exx
        pop  hl
        pop  de
        pop  bc
        ret                   ; salta a la tarea (o a su punto de entrada)
Plan_dormida:
        inc  l
        ld   a,l
        cp   low TIMER+16
        jr   nz,Plan_sig
        ret

; --- Ceder el turno ---
; Entrada: A = cuadros a dormir (EsperaUno usa 1)
EsperaUno:
        ld   a,1
Espera: push bc
        push de
        push hl
        exx
        push bc
        push de
        push hl
        push ix
        push iy
        ld   hl,(TAREA)
        ld   (hl),a           ; TIMER[n] = A
        sla  l
        ld   a,low SPTAB
        add  a,l
        ld   l,a              ; HL = &SPTAB[n]
        ld   (TMP),sp         ; no existe LD DE,SP: pasar por memoria
        ld   de,(TMP)
        ld   (hl),e
        inc  hl
        ld   (hl),d
        ld   sp,(SPPLAN)      ; volver a la pila del planificador
        ld   hl,(TAREA)
        jr   Plan_dormida         ; seguir revisando las tareas siguientes

; --- Crear tarea n (A = n), empieza en el próximo cuadro ---
CreaTarea:
        ld   l,a
        ld   h,high TIMER
        ld   (hl),1           ; despertar en el siguiente cuadro
        push hl
        ld   d,a
        ld   e,0              ; DE = n*256
        ld   hl,PILAS
        add  hl,de
        ex   de,hl            ; DE = base de la pila de la tarea
        pop  hl
        sla  l
        ld   c,l              ; C = 2n (índice en la tabla de entradas)
        ld   a,low SPTAB
        add  a,l
        ld   l,a
        ld   (hl),e           ; SPTAB[n] = base
        inc  hl
        ld   (hl),d
        ld   a,16             ; saltar 8 registros "basura" (16 bytes)
        add  a,e
        ld   e,a
        jr   nc,$+3
        inc  d
        ld   hl,Entradas      ; tabla de direcciones de inicio de cada tarea
        ld   b,0
        add  hl,bc
        ld   c,(hl)
        inc  hl
        ld   b,(hl)
        ex   de,hl
        ld   (hl),c           ; dirección de retorno = inicio de la tarea
        inc  hl
        ld   (hl),b
        ret
```

## Explicación
- Cada tarea tiene un contexto de 18 bytes en su pila: 8 registros (BC, DE,
  HL, BC', DE', HL', IX, IY) y la dirección de vuelta. `Espera` lo apila y
  el planificador lo desapila en orden inverso.
- `CreaTarea` fabrica un contexto falso: deja 16 bytes sin inicializar para
  los registros y pone como dirección de vuelta el inicio de la tarea. Así el
  primer "reanudar" es en realidad el arranque.
- El contador de cada tarea hace a la vez de estado: 0 = parada, 1 = corre en
  el próximo cuadro, N = duerme N-1 cuadros. Parar una tarea es escribir un 0
  (41DDh) y despertarla, escribir un 1 (41E5h).
- `TIMER` está alineada a 256 (C000h), así que basta con mover L; y como
  `SPTAB` está justo detrás, `2n + 10h` da la entrada de SP sin sumar H.
- `Espera` no vuelve al llamador del planificador: salta a mitad del bucle
  (`Plan_dormida`) con HL = &TIMER[n], así que en un mismo cuadro corren todas las
  tareas que tocan, una detrás de otra.
- Para guardar SP en DE usa `ld (TMP),sp / ld de,(TMP)` porque HL está
  ocupado con el puntero a la tabla.
- AF no se guarda: A es el parámetro de `Espera` y los flags no sobreviven.

## Coste
Reanudar: `ld sp,hl` 7 + `pop iy`/`pop ix` 16 cada uno + 6 `pop` de 11 +
`exx` 5 + `ret` 11, unos 125 T con la búsqueda. Ceder: 6 `push` de 12 +
`push ix/iy` 17 cada uno + manejo de tablas, unos 150 T. Revisar una tarea
dormida cuesta unos 40 T. Con 16 tareas activas el cambio de contexto se lleva
unos 4.400 T por cuadro (~6 % de un cuadro a 60 Hz), a cambio de escribir
cada objeto como código secuencial.

## Excepciones
- **Pila por tarea**: 256 bytes cada una (4 KB para 16). Además de lo que use
  la tarea, hay que reservar sitio para una interrupción anidada: la ISR de
  la BIOS apila ~26 bytes en la pila de la tarea que esté corriendo.
- **Nada de AF entre esperas**: cualquier valor que haya que conservar va en
  BC/DE/HL/IX/IY o en memoria.
- **No llamar a `Espera` desde una subrutina con datos propios en la pila**
  sin tenerlo en cuenta: funciona (la pila es de la tarea), pero el contexto
  queda encima y hay que tener sitio.
- Una tarea que no llama nunca a `Espera` cuelga el juego: es cooperativa.
- El orden de ejecución es fijo (0 a 15): sirve como prioridad (dibujar después
  de mover, por ejemplo).

## A favor
- Cada enemigo o efecto se escribe de forma lineal: "anda 8 cuadros, espera
  30, dispara", sin variables de estado ni tablas de saltos.
- Dormir N cuadros no cuesta nada mientras dura: solo un `dec (hl)`.
- Contexto completo (incluidos los registros alternativos y IX/IY): una tarea
  no pisa a otra.

## En contra
- 4 KB de RAM solo en pilas.
- Cambio de contexto caro si se cede muchas veces por cuadro.
- Depurar es más difícil: el estado de cada objeto está escondido en su pila.

## Alternativas
- Máquina de estados con tabla de saltos (ver
  [maquina-de-estados-tabla-tras-call-y-djnz](maquina-de-estados-tabla-tras-call-y-djnz.md),
  Pippols): menos RAM y más rápida, pero cada espera es un estado más.
- Corrutinas que solo guardan la dirección de vuelta (sin registros): unos
  30 T por cambio, si las tareas guardan su estado en su propio bloque de RAM
  apuntado por IX.
- Guardar menos registros: si las tareas no usan los alternativos, quitar el
  `exx` y sus tres `push/pop` ahorra unos 70 T por cambio.

## Referencias
- Corrutinas en Z80 por cambio de SP, explicado con ejemplos (Wikipedia,
  "Coroutine"): https://en.wikipedia.org/wiki/Coroutine
