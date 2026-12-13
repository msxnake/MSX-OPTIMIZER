---
nombre: Datos en línea tras CALL con EX (SP),HL
categoria: general
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 5C10h-5C2Bh
ciclos: 19 T por cada EX (SP),HL (+1 espera M1 = 21 T en MSX)
tamano: 4 bytes de envoltura
etiquetas: [cadenas, texto, VRAM, pila, tamaño]
sustituye_bios: ninguna
---

# Datos en línea tras CALL

## Descripción
Para escribir textos y bloques de nombres, Zanac pone los datos **justo
detrás de la instrucción CALL**, terminados en 0. La rutina recoge la dirección
de retorno de la pila (que apunta a los datos), los procesa y deja en la pila
la dirección siguiente al 0, de forma que el `RET` continúa después de los
datos.

## Rutina
```asm
; Uso:
;       ld      hl,3800h+32*10+4  ; dirección VRAM
;       call    PrintVRAM
;       db      "GAME OVER",0
;       ...                        ; aquí sigue la ejecución

PrintVRAM:
        call    0053h           ; SETWRT HL
        ex      (sp),hl         ; HL = datos, pila = HL original
        call    Copiar
        ex      (sp),hl         ; pila = byte tras el 0, HL restaurado
        ret

Copiar: di
.l:     ld      a,(hl)
        and     a
        inc     hl              ; INC no toca Z
        jr      z,.fin
        out     (98h),a         ; Zanac usa el puerto leído de 0007h
        jr      .l
.fin:   ei
        ret
```

## Explicación
- El primer `EX (SP),HL` intercambia la dirección VRAM (ya usada) por la
  dirección de retorno, que apunta a la cadena.
- `INC HL` va antes del salto para que, al terminar, HL apunte al byte
  siguiente al 0: esa es la nueva dirección de retorno.
- El segundo `EX (SP),HL` la coloca en la pila y devuelve a HL su valor.

## Excepciones
- Los datos no pueden contener el byte 0 (o usar otro terminador / longitud).
- Los desensambladores lineales interpretan los datos como código: hay que
  marcarlos como datos.

## A favor
- Ahorra el `LD HL,dir` (3 bytes) por cada texto y mantiene los datos junto a
  su uso.
- Muy legible en el fuente.

## En contra
- Algo más lento que pasar el puntero en un registro (dos EX (SP),HL = 42 T).
- El código no se puede poner en ROM paginable si los datos deben leerse desde
  otra página.

## Referencias
- Desensamblado propio de Zanac (5C10h-5C2Bh).
