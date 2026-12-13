---
juego: Zanac A.I.
compania: Compile / Pony Canyon
ano: 1986
sistema: MSX1
formato: cartucho 32 KB sin mapper (4000h-BFFFh)
---

# Zanac A.I.

## Cabecera
- `AB`, INIT = 4010h, sin STATEMENT/DEVICE/TEXT.
- 32 KB lineales en las páginas 1 y 2. RAM de trabajo en E000h-EFFFh, pila
  en F000h.

## ¿Evita la BIOS? ¿Usa la página 0?
- **No pagina la página 0**: no hay ningún `OUT (0A8h)`; la BIOS sigue ahí.
- Sigue usando la BIOS para tareas poco frecuentes: WRTVDP (0047h), SETWRT
  (0053h), SETRD (0050h), RDVDP (013Eh), SNSMAT (0141h), WRTPSG/RDPSG
  (0093h/0096h).
- **Lo que sí evita es la ISR de la BIOS**: engancha H.KEYI y descarta el
  retorno para no ejecutar H.TIMI, teclado, JIFFY, etc. →
  [isr-propia-h-keyi-saltando-bios](../snippets/bios/isr-propia-h-keyi-saltando-bios.md)

## Por qué va tan fluido
1. Interrupción propia sin la carga de la BIOS y con IE0 apagado mientras dura
   el cuadro (sin reentradas).
2. SAT completa volcada en la ISR con `OUTI`, terminador D0h y orden invertido
   solo si hay 5º sprite →
   [volcado-sat-con-rotacion-5o-sprite](../snippets/sprites/volcado-sat-con-rotacion-5o-sprite.md)
3. Scroll con buffer circular de la tabla de nombres, volcado solo cuando hay
   fila nueva →
   [scroll-tabla-nombres-buffer-circular](../snippets/video/scroll-tabla-nombres-buffer-circular.md)
4. Bucle principal sincronizado con un contador de cuadros incrementado en la
   ISR (E1F8h).
5. Objetos en tablas de 32 bytes con despacho por tabla de saltos
   (`PUSH` de la dirección de vuelta + `JP (HL)`, 445Fh).

## Otros snippets
- [datos-en-linea-tras-call](../snippets/general/datos-en-linea-tras-call.md)
- [aleatorio-registro-r](../snippets/matematicas/aleatorio-registro-r.md)

## Pendiente
- Rutina de música/sonido (4E7Bh) y de lectura de controles (4343h).
- Contrastar con hilos del foro de desarrollo de msx.org.
