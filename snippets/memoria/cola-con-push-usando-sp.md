---
nombre: Encolar 6 bytes con PUSH usando SP como puntero de escritura
categoria: memoria
sistemas: [MSX1, MSX2, MSX2+]
origen: HYPE (The Bytebusters, 1987), ~0x49E1
ciclos: ~140 T por entrada
tamano: 30 bytes
etiquetas: [pila, push, cola, eventos]
sustituye_bios: —
---

# Encolar 6 bytes con PUSH usando SP como puntero de escritura

## Descripción
HYPE guarda peticiones de "crear objeto" (BC, DE, HL = posición, tipo,
dirección) en una cola en RAM durante el fotograma y las procesa después.
Para escribir los 6 bytes no usa `LD (IX+n)` ni `LD (HL),r` uno a uno:
cambia SP para que apunte a la cola y hace tres `PUSH`.

## Rutina
```asm
COLA_N    equ 0C121h     ; nº de entradas
COLA_SP   equ 0C124h     ; puntero de escritura (crece hacia abajo)
SP_GUARDA equ 0C122h
MAX_COLA  equ 12

; Entrada: BC, DE, HL = datos a encolar
Encola:
        ld   a,(COLA_N)
        cp   MAX_COLA
        ret  nc              ; cola llena: se descarta
        inc  a
        ld   (COLA_N),a
        ld   (SP_GUARDA),sp
        ld   sp,(COLA_SP)
        push bc
        push de
        push hl
        ld   (COLA_SP),sp
        ld   sp,(SP_GUARDA)
        ret

VaciaCola:
        xor  a
        ld   (COLA_N),a
        ld   hl,COLA_N       ; la cola crece hacia abajo desde aquí
        ld   (COLA_SP),hl
        ret
```

## Explicación
- `PUSH` escribe 2 bytes y mueve el puntero en 11 T + 1 de espera M1; tres
  seguidos guardan 6 bytes en 36 T.
- La cola crece hacia abajo desde `COLA_N`, como una pila. Para leerla, la
  rutina de proceso hace lo mismo al revés: pone SP en la cola y usa `POP`.
- El contador limita la cola a 12 entradas para no pisar otras variables.

## Coste
Unos 140 T por entrada con las comprobaciones. Con `LD (HL),r / INC HL`
serían 6 × 15 T solo para los datos más el manejo del puntero.

## Excepciones
- **Interrupciones**: mientras SP apunta a la cola, una interrupción
  apilaría su dirección de retorno encima de los datos. HYPE lo llama desde
  su propia rutina de interrupción, con las interrupciones desactivadas. Si
  se usa en el bucle principal hay que rodearlo de `DI` / `EI`.
- No se puede usar dentro de rutinas que llamen a otras (`CALL`) mientras SP
  está cambiado.
- Los datos quedan en orden inverso (HL, DE, BC) respecto al de `PUSH`.

## A favor
- Escritura de bloques de datos muy rápida.
- La misma idea sirve para borrar o rellenar memoria con `PUSH` (16 bits por
  instrucción).

## En contra
- Delicado con las interrupciones.
- Ganancia pequeña con solo 6 bytes; vale más la pena con bloques grandes.

## Alternativas
- `LD (IX+n),r` para colas de registros con campos (lento: 19-20 T por byte).
- `LDI` desde un registro temporal.

## Referencias
- Pendiente de contrastar con hilos del foro de msx.org.
