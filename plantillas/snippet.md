---
nombre: Nombre corto de la rutina
categoria: video | sprites | sonido | entrada | memoria | matematicas | descompresion | general
sistemas: [MSX1, MSX2, MSX2+]
origen: Juego (dirección aproximada en la ROM, p. ej. 0x4A10)
ciclos: aproximados por llamada o por byte (T-states, con M1 de MSX)
tamano: bytes
etiquetas: [vram, otir, bucle-desenrollado]
---

# Nombre de la rutina

## Descripción
Qué hace y para qué la usa el juego, en dos o tres frases.

## Rutina
```asm
; Entrada:  HL = ..., DE = ...
; Salida:   ...
; Modifica: AF, BC
Rutina:
        ...
        ret
```

## Explicación
Explicación paso a paso de las partes clave del código.

## Excepciones
Casos en los que no funciona o hay que tener cuidado (interrupciones,
temporización del VDP, slots, límites de tamaño...).

## A favor
- ...

## En contra
- ...

## Alternativas
Otras formas de hacer lo mismo y cuándo convienen.
