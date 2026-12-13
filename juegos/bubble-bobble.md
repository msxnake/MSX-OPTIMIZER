---
juego: Bubble Bobble
editor: Taito
ano: 1987
sistema: MSX2
formato: MegaROM 128 KB (mapper ASCII8)
---

# Bubble Bobble

## Resumen técnico
- Cabecera `AB`, INIT = 4054h. En 4010h hay un `JR` al INIT seguido de una
  tabla de `JP` (4012h-4053h) con rutinas comunes que llaman los demás bancos.
- ASCII8: banco 0 fijo en 4000h-5FFFh; las ventanas 6000h, 8000h y A000h se
  cambian escribiendo en 6FF8h, 77F8h y 7FF8h, con copias en RAM
  (E488h-E48Ah). Música en los bancos 14-15.
- Volcado estudiado: SHA1 `c5edd1c74e72ddaeba1027da1e848e2c4fda94f5`. Está en
  la base de datos de openMSX como variante ASCII8 de Bubble Bobble, pero
  **no es la marcada como buena** (GoodMSX: `e73946f1…`). No se ha visto
  nada que indique un hack; el código parece original.

## ¿Evita la BIOS? ¿Usa la página 0?
- **No.** La página 0 es siempre la BIOS y el juego la usa mucho: LDIRVM
  (005Ch) para la SAT y las copias a VRAM, BIGFIL (016Bh), DISSCR/ENASCR,
  SNSMAT, WRTPSG/RDPSG, ENASLT. No hay ningún `OUT (98h)`
  ni `OUT (99h)` con puerto fijo.
- Solo va directo al VDP para lo exclusivo de MSX2 (paleta, R#14, leer S#2),
  con `OUT (C)` y el puerto sacado de 0006h/0007h.
- Tampoco se salta la ISR de la BIOS: engancha H.KEYI pero vuelve a ella.

## Snippets extraídos
| Snippet | Categoría | Interés |
|---|---|---|
| [Multitarea cooperativa con 16 corrutinas](../snippets/general/multitarea-cooperativa-corrutinas-con-pila.md) | general | El núcleo del juego: cada objeto es una tarea con su pila y "espera N cuadros" |
| [Todo el juego dentro de H.KEYI](../snippets/bios/juego-dentro-de-h-keyi-con-anti-reentrada.md) | bios | `JP $` como bucle principal, bandera anti-reentrada y control de SP con `ADC HL,SP` |
| [Mapper ASCII8 con registros sombra](../snippets/memoria/mapper-ascii8-registros-sombra.md) | memoria | Cambiar bancos en la ISR y dejarlos como estaban |
| [Volcado PSG solo de registros modificados](../snippets/sonido/volcado-psg-solo-registros-modificados.md) | sonido | Máscara de bits con `RRC`, R7 y R13 tratados aparte |
| [Paleta MSX2 con R#16 y espera de CE](../snippets/video/paleta-msx2-r16-y-espera-ce.md) | video | Paleta sin SUBROM; ojo con leer S#0 |

## Notas
- Cola de efectos de sonido de 16 entradas (E48Bh): se encola en 6086h y se
  saca una por cuadro desplazando la cola con `LDIR` (6066h). Simple pero
  `LDIR` de 16 bytes cada cuadro; un búfer circular sería más barato.
- Historial de 8 entradas del mando (E125h, 43DDh) que solo se actualiza
  cuando la entrada cambia; probablemente para detectar secuencias de
  teclas.
- Lectura de mandos (4353h): selecciona el puerto con WRTPSG en R15 (8Fh o
  CFh) y lee R14 con RDPSG, sin pasar por GTSTCK; los cursores salen de
  SNSMAT fila 8 y se combinan en la misma máscara. Técnica parecida a la de
  Pippols ([joystick-y-cursores-con-bios-reordenado](../snippets/entrada/joystick-y-cursores-con-bios-reordenado.md))
  y a la versión sin BIOS de HYPE ([joystick-y-cursores-sin-bios](../snippets/entrada/joystick-y-cursores-sin-bios.md)).

## Pendiente
- Rutinas de movimiento de los personajes y colisión con el escenario.
- Formato de los datos de las fases y su descompresión (si la hay).
