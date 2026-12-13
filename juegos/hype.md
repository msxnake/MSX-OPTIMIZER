---
juego: HYPE
editor: The Bytebusters
ano: 1987
sistema: MSX1
formato: ROM 32 KB (4000h-BFFFh, sin mapper)
---

# HYPE

## Resumen técnico
- Cartucho de 32 KB con cabecera `AB` e INIT en 4010h. Funciona en MSX1 y
  usa solo los modos de vídeo del TMS9918 (direcciones de VRAM de 14 bits).
- **Casi no usa la BIOS.** No hay ningún `CALL` real a rutinas de la BIOS:
  solo lee tres bytes fijos de ella (`0006h` y `0007h` para los puertos del
  VDP y `002Bh` para saber si la máquina es de 50 o 60 Hz).
- No toca la página 0: deja la BIOS ahí y la esquiva con el gancho H.KEYI.
- Todo el juego (lógica, música, sprites) se ejecuta dentro de la
  interrupción del VDP, una vez por fotograma.
- Lee joystick y teclado directamente por el PSG y el PPI, y escribe en el
  PSG desde un búfer en RAM.

## Snippets extraídos
| Snippet | Categoría | Interés |
|---|---|---|
| [Puertos del VDP leídos de la BIOS](../snippets/bios/puertos-vdp-desde-bios.md) | bios | Compatibilidad sin llamar a la BIOS; sustituto de WRTVDP |
| [ISR propia desde H.KEYI](../snippets/bios/isr-propia-via-hkeyi.md) | bios | Se salta el manejador de interrupción de la BIOS |
| [Misma velocidad a 50 y 60 Hz](../snippets/general/velocidad-50hz-en-maquinas-60hz.md) | general | Salta 1 de cada 6 fotogramas a 60 Hz |
| [Copia y relleno de VRAM con OUTI](../snippets/video/vram-bloque-outi-contador-16bits.md) | video | Sustitutos de LDIRVM/FILVRM seguros en MSX1 |
| [Joysticks y cursores sin BIOS](../snippets/entrada/joystick-y-cursores-sin-bios.md) | entrada | Un byte de control para joystick 1, 2 y teclado |
| [Volcado de búfer al PSG](../snippets/sonido/volcado-buffer-psg.md) | sonido | Música y efectos mezclados en RAM |
| [Cola con PUSH usando SP](../snippets/memoria/cola-con-push-usando-sp.md) | memoria | Escritura rápida de 6 bytes con tres PUSH |

## Notas
- La ROM estudiada está marcada como "bad dump"; las rutinas documentadas
  son coherentes y se ejecutan, pero pueden existir bytes erróneos en otras
  zonas.
- Hay otras rutinas por estudiar: reproductor de música por canales (~4A72h,
  intérprete de bytecode con tabla de saltos en 4DBBh), movimiento con
  velocidad en punto fijo 8.8 y tabla de senos (~4D82h).
- Las direcciones son aproximadas y se refieren a la ROM mapeada en 4000h.
