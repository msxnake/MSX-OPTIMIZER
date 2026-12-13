---
nombre: Volcado al PSG solo de los registros modificados (máscara de "sucios")
categoria: sonido
sistemas: [MSX1, MSX2, MSX2+]
origen: Bubble Bobble (Taito, 1987, MSX2), banco 14 (en 8000h), rutina en 82AEh, escritura en 82A0h
ciclos: ~50 T por registro sin cambios, ~100 T por registro escrito
tamano: ~60 bytes
etiquetas: [psg, ay-3-8910, musica, envolvente, mascara]
sustituye_bios: WRTPSG (0093h) en el caso general (la usa solo para R7 y R13)
---

# Volcado al PSG solo de los registros modificados

## Descripción
El reproductor de Bubble Bobble prepara los registros del PSG en un búfer y,
como el de HYPE ([volcado-buffer-psg](volcado-buffer-psg.md)), los vuelca una
vez por cuadro. La diferencia es que lleva **un byte de máscara**: cada bit
dice qué grupo de registros ha cambiado. Al volcar, rota la máscara y solo
escribe los registros cuyo bit está a 1, y al final la borra. Además trata
aparte los dos registros delicados: R7 (mezclador) y R13 (forma de la
envolvente).

## Rutina
```asm
; Búfer: MASK (1 byte) seguido de R0..R6, R7, R8..R13 y un byte de banderas.
;   bit 0..2 de MASK: tono del canal A/B/C (2 registros cada uno)
;   bit 3: ruido R6       bit 4..6: volumen A/B/C (R8..R10)
;   bit 7: envolvente R11..R13
;   R7 lleva su propia marca en el bit 7 del byte del búfer.
VuelcaPSG:
        ld   a,(MUDO)
        and  a
        ret  nz
        ld   hl,MASK
        ld   c,(hl)           ; C = máscara
        sub  a
        ld   (hl),a           ; borrarla para el cuadro siguiente
        dec  a                ; A = FFh -> el primer inc la pone a R0
        ld   d,3
        ld   b,d
.tonos: call EscReg           ; Rn fino
        rlc  c                ; deshacer la rotación: mismo bit
        call EscReg           ; Rn+1 grueso
        djnz .tonos
        call EscReg           ; R6 ruido
        inc  hl
        ld   e,(hl)
        call EscR7
        ld   b,d
.vol:   call EscReg           ; R8..R10
        djnz .vol
        ld   b,d
.env:   call EscReg           ; R11, R12, R13 con el mismo bit 7
        rlc  c
        djnz .env
        ld   e,(hl)           ; E = R13
        inc  hl
        bit  3,(hl)           ; ¿reiniciar envolvente sin otros cambios?
        call nz,0093h         ; WRTPSG con A = 13
        res  3,(hl)
        ret

; Siguiente registro: A = n+1, HL al byte siguiente; escribe si el bit
; que sale de C está a 1.
EscReg: inc  a
        inc  hl
        rrc  c
        ret  nc
        ld   e,(hl)
        out  (0A0h),a
        push af
        ld   a,e
        out  (0A1h),a
        pop  af
        ret

; R7 solo si su bit 7 está a 1; conserva los bits 6-7 del PSG (E/S).
EscR7:  ld   a,7
        bit  7,e
        ret  z
        res  7,e
        ld   (hl),e           ; quitar la marca
        call 0096h            ; RDPSG R7
        and  0C0h
        or   e
        ld   e,a
        ld   a,7
        jp   0093h            ; WRTPSG
```

## Explicación
- `rrc c` saca el bit más bajo al acarreo y además deja la máscara rotada
  para el siguiente registro. Con `rlc c` entre dos llamadas se reutiliza el
  mismo bit para dos registros (tono fino y grueso, o los tres de la
  envolvente): 14 registros caben en 8 bits.
- A hace de número de registro y avanza solo con `inc a`; HL recorre el búfer
  en paralelo. `push af/pop af` protege el número de registro mientras se
  escribe el valor.
- **R7** lleva la marca "sucio" en su propio bit 7, que de todas formas no se
  puede usar: los bits 6-7 son la dirección de los puertos de E/S del PSG y
  la rutina los toma del valor actual del chip.
- **R13**: escribirlo reinicia la envolvente aunque sea el mismo valor. Se
  escribe cuando cambia el grupo de la envolvente, o cuando la música pide
  explícitamente un reinicio (bit 3 del byte de banderas).

## Coste
Registro sin cambios: `inc a` 5 + `inc hl` 7 + `rrc c` 10 + `ret nc` 12 +
`call` 18 ≈ 52 T (con el `rlc` de los pares). Registro escrito: unos 100 T.
Un cuadro típico de música con solo volúmenes cambiando: ~1.000 T frente a
~700 T del volcado completo de HYPE, pero con R7 y la envolvente bien
tratados. El beneficio real no es la velocidad sino **no reescribir R13** y
no tocar canales que usan los efectos.

## Excepciones
- Las llamadas a WRTPSG/RDPSG de la BIOS hacen `EI`: no usar esta rutina en
  una ISR que deba seguir con interrupciones cortadas.
- Si otro código escribe en el PSG (por ejemplo lectura de joystick con R14/R15)
  debe hacerlo en la misma interrupción, porque el registro seleccionado en
  A0h se comparte.
- Quien modifica el búfer debe poner el bit de su grupo en MASK.

## A favor
- Gestiona correctamente R7 y R13, que el volcado simple deja fuera.
- Silencio total con una sola bandera (`MUDO`).
- Menos escrituras al PSG cuando la música está quieta.

## En contra
- Más lento que el volcado completo cuando casi todo cambia, por el `call`
  por registro.
- Granularidad de grupo: cambiar un fino reescribe también el grueso.

## Alternativas
- Bucle desenrollado con `bit n,c / jr z` en lugar de `call`: ~20 T menos por
  registro a cambio de unos 80 bytes más.
- Volcado completo de R0-R10 (HYPE) más la envolvente solo con marca.

## Referencias
- Registros del PSG y uso de R7 en MSX, MSX2 Technical Handbook, capítulo 5:
  https://github.com/Konamiman/MSX2-Technical-Handbook/blob/master/md/Chapter5a.md
