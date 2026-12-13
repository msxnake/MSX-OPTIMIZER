---
juego: Pippols
compania: Konami
ano: 1985
sistema: MSX1
formato: cartucho 16 KB (4000h-7FFFh); el volcado estudiado es de 64 KB y está modificado
---

# Pippols

## El volcado
- El archivo (marcado BadDump, RC-729) no es el cartucho original de 16 KB:
  ocupa 64 KB y empieza con un **cargador** propio en el banco 0 que
  1. borra la RAM C000h-DFFFh y guarda en D514h el slot del cartucho,
  2. copia una rutina a C800h,
  3. configura un mapper Konami con SCC (escribe 3, 4, 5 y 6 en 5000h, 7000h,
     9000h y B000h) y salta a 4000h.
- El juego original está en los bancos 3-4 (desplazamiento 6000h-9FFFh del
  archivo) y se ve en 4000h-7FFFh. Le falta la cabecera `AB` y tiene parches:
  el gancho de interrupción y las llamadas de sonido apuntan a C8xxh en lugar
  de a la rutina original (48A2h, 48ADh, 4940h). Parece una conversión para
  añadir música por SCC.
- Los snippets salen del código original de Konami; las partes parcheadas no
  se documentan.

## ¿Evita la BIOS? ¿Usa la página 0?
- **No.** Pippols es lo contrario de HYPE: usa la BIOS para casi todo y no
  toca la página 0 ni los slots (`OUT (0A8h)` no aparece en el código
  original).
- Llamadas a la BIOS: WRTVDP (0047h), RDVRM (004Ah), WRTVRM (004Dh),
  SETWRT (0053h), FILVRM (0056h), LDIRVM (005Ch), WRTPSG/RDPSG
  (0093h/0096h), RDVDP (013Eh), SNSMAT (0141h).
- No hay ningún `IN`/`OUT` directo al VDP con puerto fijo. Donde necesita
  velocidad usa SETWRT y luego `OUT (C),A` con el puerto leído de 0007h →
  [rle-a-vram-con-cambio-de-direccion](../snippets/descompresion/rle-a-vram-con-cambio-de-direccion.md)
- Interrupción: `DI`, `IM 1`, gancho H.KEYI (FD9Ah) con `JP`, pila en
  F000h, `CALL RDVDP` para limpiar una interrupción pendiente, `EI` y bucle
  principal vacío (`JR $`). **Todo el juego corre dentro de la
  interrupción.** El destino original del gancho está parcheado en este
  volcado, así que no se puede saber si se saltaba el resto de la ISR de la
  BIOS como Zanac y HYPE.

## Snippets extraídos
| Snippet | Categoría | Interés |
|---|---|---|
| [RLE directo a VRAM con saltos de dirección](../snippets/descompresion/rle-a-vram-con-cambio-de-direccion.md) | descompresion | Sin búfer en RAM; un flujo escribe varias zonas |
| [Marcador BCD con DAA, vida extra y récord](../snippets/matematicas/marcador-bcd-daa-vida-extra-record.md) | matematicas | Puntuación sin conversión a decimal |
| [Joystick 1 y cursores con BIOS, reordenado barato](../snippets/entrada/joystick-y-cursores-con-bios-reordenado.md) | entrada | Versión con BIOS del de HYPE |
| [Detección de pulsación nueva](../snippets/entrada/deteccion-de-flancos-pulsacion-nueva.md) | entrada | 7 bytes |
| [Máquina de estados con tabla tras CALL y DJNZ](../snippets/general/maquina-de-estados-tabla-tras-call-y-djnz.md) | general | Estados y subestados sin comparaciones |

## Notas
- RAM de trabajo en E000h-EFFFh; todas las variables del marcador en la
  página E0xxh para usar `INC L`/`DEC L`.
- Textos con parpadeo: la rutina de 4351h escribe cada carácter con
  `AND C`; con C = FFh pinta el texto y con C = 00h lo borra, usando el mismo
  flujo de datos.
- Patrones y colores de SCREEN 2 se escriben una vez y se copian a los tres
  tercios sumando 0800h (4330h con FILVRM, 4341h con el RLE).
- Aleatorios con `LD A,R` mezclado con el contador de fotogramas (69D3h),
  igual que en Zanac
  ([aleatorio-registro-r](../snippets/matematicas/aleatorio-registro-r.md),
  PR 2).

## Pendiente
- Conseguir un volcado bueno de 16 KB para ver el manejador de interrupción
  original y la rutina de sonido PSG sin parches.
