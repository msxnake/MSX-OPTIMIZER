---
nombre: Mapper Konami (sin SCC): sombras en RAM y llamada al driver de sonido en otros bancos
categoria: memoria
sistemas: [MSX1, MSX2, MSX2+]
origen: Firebird - Hi no Tori Hououhen (Konami, 1987, MSX2), llamada 41C1h-41FEh, ISR 4050h-4083h
ciclos: cambiar un banco con su sombra 36 T; llamada entre bancos ~300 T de sobrecoste
tamano: 6 bytes por cambio con sombra; 62 bytes la llamada completa
etiquetas: [mapper, konami, megarom, bancos, sombras, interrupciones, psg]
sustituye_bios:
---

# Mapper Konami (sin SCC): sombras en RAM y llamada entre bancos

## Descripción
Firebird es una MegaROM de 128 KB (16 bancos de 8 KB) con el mapper
**Konami sin SCC** (a veces llamado "Konami4"). **No tiene SCC**: la música
va por el PSG, y la escribe con la BIOS (WRTPSG, 0093h). El código del
driver de sonido y sus datos están en los bancos 14 y 15, que se ponen en
8000h-BFFFh solo mientras suenan.

Como en Bubble Bobble ([mapper-ascii8-registros-sombra](mapper-ascii8-registros-sombra.md)),
cada ventana tiene una copia del banco actual en RAM, porque los registros
del mapper no se pueden leer. La diferencia está en la **llamada desde el
código normal**: Firebird guarda la sombra, pone los bancos de sonido
**actualizando también la sombra**, llama y lo deshace todo.

## El mapper Konami sin SCC
| Ventana | Registro | Banco al encender |
|---|---|---|
| 4000h-5FFFh | ninguno (siempre banco 0) | 0 |
| 6000h-7FFFh | escribir en 6000h-7FFFh | 1 |
| 8000h-9FFFh | escribir en 8000h-9FFFh | indefinido |
| A000h-BFFFh | escribir en A000h-BFFFh | indefinido |

Con SCC (Nemesis 2, Salamander...) es distinto: los registros están en
5000h, 7000h, 9000h y B000h (con espejos de 2 KB), la ventana 4000h también
se puede cambiar, y poner el banco 3Fh en 9000h abre los registros del SCC
en 9800h-98FFh. Una forma rápida de saber cuál usa un juego es buscar
escrituras `LD (9000h),A` / `LD (9800h),A`: en Firebird no hay ninguna, solo
escrituras en 6000h, 8000h y A000h.

## Rutina
```asm
MAP6000 equ 6000h
MAP8000 equ 8000h
MAPA000 equ 0A000h
SOM6000 equ 0F0F1h      ; sombras: banco actual de cada ventana
SOM8000 equ 0F0F2h
SOMA000 equ 0F0F3h
GUA8000 equ 0F0F4h      ; copia de seguridad de las sombras durante la llamada
GUAA000 equ 0F0F5h
EFECTO  equ 9400h       ; entrada del driver (en el banco 14)

; --- Debe estar en la ventana fija 4000h-5FFFh ---
; Entrada: A = número de efecto/música
PideSonido:
        di
        push hl
        push de
        push bc
        push af
        ld   c,a
        ld   a,(SOM8000)      ; guardar lo que tenía el juego
        ld   (GUA8000),a
        ld   a,(SOMA000)
        ld   (GUAA000),a
        ld   a,14
        ld   (MAP8000),a      ; banco 14 en 8000h...
        ld   (SOM8000),a      ; ...y la sombra lo dice
        ld   a,15
        ld   (MAPA000),a
        ld   (SOMA000),a
        ld   a,c
        call EFECTO
        di                    ; por si el driver hizo EI
        ld   a,(GUA8000)      ; volver a los bancos del juego
        ld   (MAP8000),a
        ld   (SOM8000),a
        ld   a,(GUAA000)
        ld   (MAPA000),a
        ld   (SOMA000),a
        pop  af
        pop  bc
        pop  de
        pop  hl
        ei
        ret

; --- En la ISR (gancho H.TIMI): tocar un cuadro de música ---
Musica:
        ld   a,1
        ld   (MAP6000),a      ; banco 1 en 6000h (ver Explicación)
        ld   a,15
        ld   (MAPA000),a      ; sin tocar las sombras
        ld   a,14
        ld   (MAP8000),a
        call 9497h            ; reproductor, un paso
        di
        ld   a,(SOMA000)      ; dejar lo que diga la sombra
        ld   (MAPA000),a
        ld   a,(SOM8000)
        ld   (MAP8000),a
        ld   a,(SOM6000)
        ld   (MAP6000),a
        ret
```

## Explicación
- En el mapper Konami el registro de una ventana está **dentro de la propia
  ventana**: escribir cualquier valor en 8000h-9FFFh cambia lo que se ve en
  8000h-9FFFh. Por eso la rutina que cambia bancos tiene que estar en la
  ventana fija (4000h-5FFFh) o en RAM: si estuviera en A000h y cambiara
  A000h, el código desaparecería debajo de ella.
- **Sombra actualizada en la llamada normal**: si el driver hiciera `EI` y
  llegara la interrupción, la ISR restauraría los bancos leyendo las
  sombras. Con la sombra diciendo 14/15, el driver sigue viendo su código
  al volver. En Bubble Bobble no hace falta porque la ISR es la única que
  pone los bancos de música.
- **Sombra sin tocar en la ISR**: la ISR pone 14/15, toca y copia las
  sombras al mapper. El código interrumpido no se entera.
- La copia de seguridad (F0F4h/F0F5h) es de **un solo nivel**: dos llamadas
  anidadas la pisarían. No pasa porque todo va con `DI`.
- En el original la ISR escribe antes 1, 2 y 3 en 6000h, 8000h y A000h. Las
  escrituras en 8000h y A000h se pisan enseguida (26 T perdidos); la de
  6000h deja el banco 1 durante la música, quizá porque el driver lee algo
  de ahí. Se ha dejado solo esa.

## Coste
- Cambiar una ventana con su sombra: `LD A,n` (8 T) + 2 × `LD (nn),A`
  (14 T cada uno) = 36 T, 8 bytes.
- `PideSonido` añade unos 300 T a lo que tarde el driver.

## Excepciones
- **Cualquier escritura en 6000h-BFFFh cambia de banco**, aunque sea un
  error (un puntero mal inicializado). En ASCII8 la zona peligrosa es
  6000h-7FFFh; aquí es el doble.
- 8000h y A000h no tienen un banco definido al encender: hay que
  ponerlos al arrancar, antes de usar la página 2.
- Las sombras tienen que estar en la página 3 (RAM). Firebird las pone en
  F0F1h-F0F5h, justo encima de su pila (SP = F0F0h al arrancar).

## A favor
- El código del sonido (16 KB) no ocupa ninguna ventana fija.
- El juego puede pedir efectos desde cualquier banco con una sola llamada a
  una dirección fija.

## En contra
- `PideSonido` desactiva las interrupciones mientras corre el driver.
- La zona de registros es enorme: más fácil romperlo con un fallo.

## Alternativas
- Con SCC: misma idea, pero escribiendo en 9000h/B000h. Cuidado con el
  banco 3Fh en 9000h, que tapa 9800h-9FFFh con los registros del SCC.
- Copiar el driver de sonido a RAM al arrancar si cabe (no hay que tocar el
  mapper en la ISR).

## Referencias
- MSX Resource Center, "MegaROM Mappers" (tablas de Konami con y sin SCC):
  https://www.msx.org/wiki/MegaROM_Mappers
