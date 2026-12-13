---
nombre: Generador pseudoaleatorio de 16 bits mezclando el registro R
categoria: matematicas
sistemas: [MSX1, MSX2, MSX2+]
origen: Zanac A.I. (Compile, 1986), 43C0h
ciclos: ~90 T (con esperas M1)
tamano: 18 bytes
etiquetas: [aleatorio, rng, registro R]
sustituye_bios: ninguna
---

# Aleatorio con el registro R

## Descripción
Una semilla de 16 bits en RAM se mezcla en cada llamada con el registro R
(contador de refresco del Z80), sumas y rotaciones. Como R depende de cuántas
instrucciones se han ejecutado desde el último reset, el resultado varía con
el flujo real del juego y con el momento en que el jugador pulsa.

## Rutina
```asm
Aleatorio:                      ; devuelve HL (y H en A) pseudoaleatorios
        ld      a,r
        ld      hl,(SEMILLA)
        add     a,h
        ld      h,a             ; H = H + R
        add     a,l             ; A = H' + L
        ld      l,h
        ld      h,a
        rlc     h
        rrc     l
        ld      (SEMILLA),hl
        ret
```

## Explicación
- R aporta entropía «gratis» (7 bits que avanzan con cada M1).
- Las sumas cruzadas entre H y L y las rotaciones en sentidos opuestos
  propagan los bits de R a los dos bytes.

## Excepciones
- No es reproducible: no sirve para repeticiones (replays) ni para depurar con
  la misma secuencia.
- En emuladores con el mismo estado inicial sí puede repetirse.

## A favor
- Muy corto y rápido.
- Imprevisible para el jugador sin necesidad de sembrar con la entrada.

## En contra
- Calidad estadística baja; R solo tiene 7 bits útiles.
- Si se llama en un bucle muy regular, R avanza en pasos fijos y la mezcla
  puede ciclar pronto.

## Alternativas
- LFSR de 16 bits o xorshift (reproducible, mejor distribución).

## Referencias
- Desensamblado propio de Zanac (43C0h-43D1h).
