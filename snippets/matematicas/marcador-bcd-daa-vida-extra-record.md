---
nombre: Marcador BCD de 6 cifras con DAA, vida extra y récord
categoria: matematicas
sistemas: [MSX1, MSX2, MSX2+]
origen: Pippols (Konami, 1985), 4195h-4205h
ciclos: ~102 T la suma; ~120 T la comprobación de récord en el peor caso
tamano: 21 bytes la suma, 18 bytes el récord
etiquetas: [bcd, daa, puntuacion, record, vidas]
sustituye_bios: ninguna
---

# Marcador BCD de 6 cifras con DAA, vida extra y récord

## Descripción
Pippols guarda la puntuación en **BCD empaquetado** (dos cifras por byte), así
que nunca tiene que convertir de binario a decimal para dibujarla: cada
nibble es directamente un dígito. Al sumar puntos encadena `ADD/ADC` con
`DAA`, luego compara la parte alta con el umbral de vida extra y por último
actualiza el récord comparando byte a byte desde la cifra más alta.

## Rutina
```asm
; Variables (en la misma página de 256 bytes para poder usar INC L / DEC L)
Record   equ 0E043h          ; 3 bytes BCD, byte bajo primero
Puntos   equ 0E046h          ; 3 bytes BCD, byte bajo primero
Vidas    equ 0E050h          ; 1 byte BCD
UmbralVE equ 0E052h          ; 2 bytes BCD: próxima vida extra (cifras altas)

; Entrada:  DE = puntos a sumar en BCD (D = cifras altas, E = bajas)
SumaPuntos:
        ld   hl,Puntos
        ld   a,(hl)
        add  a,e
        daa
        ld   (hl),a
        inc  l
        ld   a,(hl)
        adc  a,d
        daa
        ld   (hl),a
        inc  l
        ld   a,(hl)
        adc  a,0
        daa
        ld   (hl),a          ; HL = byte alto de Puntos
        jr   nc,.vidaExtra
        ; Desbordó de 999999: Pippols pone el récord a 999999
        ld   bc,9999h
        ld   (Record),bc
        ld   (Record+1),bc
        ret

.vidaExtra:
        push hl
        ld   d,(hl)
        dec  l
        ld   e,(hl)          ; DE = 4 cifras altas de la puntuación
        ld   hl,(UmbralVE)
        ex   de,hl
        and  a
        sbc  hl,de           ; comparar BCD como binario: el orden se conserva
        ex   de,hl           ; HL = umbral otra vez
        jr   c,.record       ; aún no llega
        ld   a,60h           ; umbral += 0060 (BCD)
        add  a,l
        daa
        ld   l,a
        ld   a,0
        adc  a,h
        daa
        ld   h,a
        jr   nc,.guarda
        ld   h,0FFh          ; pasó de 9999: no habrá más vidas extra
.guarda:
        ld   (UmbralVE),hl
        ld   hl,Vidas
        ld   a,(hl)
        cp   99h
        jr   z,.record       ; tope de 99 vidas
        add  a,1
        daa
        ld   (hl),a
        ; (aquí Pippols toca un efecto y redibuja las vidas)

.record:
        pop  de              ; DE = byte alto de Puntos
        ld   b,3
        ld   hl,Record+2
        ex   de,hl           ; DE = récord, HL = puntos
.compara:
        ld   a,(de)
        sub  (hl)
        jr   c,.copia        ; récord < puntos
        ret  nz              ; récord > puntos: nada que hacer
        dec  l
        dec  e
        djnz .compara        ; iguales: siguiente par de cifras
.copia:
        ld   bc,3
        ld   e,low (Record+2)
        ld   l,low (Puntos+2)
        lddr                 ; copiar los 3 bytes, de arriba abajo
        ret
```

## Explicación
- `DAA` corrige el resultado de `ADD`/`ADC` para que cada nibble siga siendo
  0-9 y deja el acarreo decimal en CF, que el siguiente `ADC` arrastra.
- `ADC A,0` + `DAA` en el tercer byte propaga el acarreo aunque se sumen solo
  4 cifras.
- Comparar con `SBC HL,DE` funciona con BCD porque el orden de los valores
  BCD empaquetados es el mismo que el de su lectura binaria.
- El récord se compara desde la cifra más alta: en cuanto un byte difiere ya
  se sabe la respuesta. Si los tres son iguales, copia igualmente (no pasa
  nada).
- `LD E,low` / `LD L,low` reutilizan el byte alto que ya tienen D y H, porque
  todas las variables están en la página E0xxh. Ahorra 2 bytes y 6 T frente a
  cargar las direcciones enteras.
- `INC L` (5 T con M1) en vez de `INC HL` (7 T) por el mismo motivo.

## Coste
- Suma de puntos: unos 102 T y 21 bytes.
- Comprobación de vida extra: unos 90 T si no toca, unos 150 T si toca.
- Récord: de 45 T (sale en el primer byte) a 120 T + LDDR (3 × 21 T + 16).
- Dibujar el marcador sale muy barato: cada nibble + el código del carácter
  "0" es la tesela, sin divisiones.

## Excepciones
- Las variables tienen que estar en la misma página de 256 bytes para que
  valgan `INC L`, `DEC L` y `DEC E`.
- `DAA` solo es correcto justo después de una suma o resta de 8 bits con
  operandos BCD válidos.
- Al desbordar 999999 Pippols deja la puntuación dando la vuelta y fija el
  récord a 999999; si se prefiere saturar la propia puntuación, basta con
  escribir 99h en los tres bytes de `Puntos`.
- El umbral cuenta en las cuatro cifras altas: con `Puntos` en unidades,
  0060h son 6.000 puntos.

## A favor
- Sin conversión binario → decimal para pintar (que costaría divisiones).
- Suma de 6 cifras en ~100 T.
- Vidas también en BCD: el contador se pinta igual que la puntuación.

## En contra
- Ocupa más que un binario: 3 bytes para 999999 frente a 20 bits.
- Operaciones que no sean sumar o restar (multiplicar por un factor, por
  ejemplo) son incómodas en BCD.

## Alternativas
- Puntuación binaria de 16/24 bits y conversión a decimal solo cuando cambia.
- Un byte por cifra (BCD desempaquetado): más sencillo de pintar, el doble de
  memoria y bucle de acarreo manual.

## Referencias
- Manual del Z80 de Zilog (DAA y banderas H/N), en la MSX Assembly Page:
  http://map.grauw.nl/resources/cpu/z80.pdf
