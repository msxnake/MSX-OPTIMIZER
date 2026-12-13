---
juego: Firebird - Hi no Tori Hououhen
editor: Konami
ano: 1987
sistema: MSX2
formato: MegaROM 128 KB (mapper Konami sin SCC)
---

# Firebird - Hi no Tori Hououhen

## Resumen técnico
- Cabecera `AB`, INIT = 40B8h. Volcado estudiado: GoodMSX variante a1
  (RC-747), SHA1 `d723f2eb1c887db5448fd56be5e7c57e60d88e63`, que está en la
  base de datos de openMSX como volcado bueno de tipo "Konami".
- **Mapper Konami sin SCC**: banco 0 fijo en 4000h-5FFFh; las ventanas
  6000h, 8000h y A000h se cambian escribiendo en ellas mismas. Sombras en
  F0F1h-F0F3h. El driver de sonido está en los bancos 14-15.
- **No usa el SCC** (no hay escrituras en 9000h/9800h): sonido solo por
  PSG, escrito con WRTPSG (0093h) desde el driver.
- SCREEN 5 (CHGMOD con A = 5), sprites modo 2 en doble búfer (SAT en
  F200h/F600h), scroll vertical por hardware con R#23, comandos del VDP
  para borrar, copiar entre páginas y dibujar marcos.
- Bucle principal `JR $`: todo el juego corre en el gancho H.TIMI, con la
  lógica a medio ritmo (30/25 Hz) y la música en todos los cuadros.

## ¿Evita la BIOS? ¿Usa la página 0?
- **No usa la página 0** para nada que no sea la BIOS: no hay escrituras en
  el puerto A8h ni en FFFFh fuera de ENASLT.
- **Usa la BIOS** para lo lento o poco frecuente: WRTVDP (0047h, 18
  llamadas), SNSMAT (0141h, 15), WRTPSG/RDPSG, CHGMOD, RSLREG/ENASLT al
  arrancar y la propia ISR de la BIOS en cada cuadro.
- **Va directo al VDP** en todo lo que se repite: dirección de VRAM con
  R#14, `OTIR`/`INIR` de bloques, SAT, R#23, lectura de S#2, comandos
  HMMV/HMMM/LINE. Siempre con los puertos sacados de 0006h/0007h, como en
  [puertos-vdp-desde-bios](../snippets/bios/puertos-vdp-desde-bios.md)
  (HYPE). Incluye su propio WRTVDP de 12 bytes (4A75h) para escribir R#23
  dentro de la pasada de juego; la sombra RG23SA (FFF6h) la actualiza a
  mano.

## Snippets extraídos
| Snippet | Categoría | Interés |
|---|---|---|
| [Todo el juego en H.TIMI, lógica a 30 Hz y música a 60 Hz](../snippets/bios/juego-en-h-timi-logica-a-30hz-musica-a-60hz.md) | bios | Dos banderas de reentrada y divisor: el juego se ralentiza, la música no |
| [Activar la página 2 del cartucho con ENASLT](../snippets/bios/habilitar-pagina-2-del-cartucho-con-enaslt.md) | bios | Cálculo del slot con RSLREG/EXPTBL/SLTTBL, válido en slots expandidos |
| [Mapper Konami sin SCC: sombras y llamada entre bancos](../snippets/memoria/mapper-konami-sin-scc-llamada-entre-bancos.md) | memoria | Diferencias Konami / Konami SCC / ASCII8 y llamada al driver de sonido |
| [Doble búfer de la SAT en MSX2 con scroll vertical](../snippets/sprites/sat-doble-buffer-msx2-con-scroll-vertical.md) | sprites | Cambio de R#5, rotación por parejas, compensación de R#23 y Y ≠ 216 |
| [Sprites 16×16 en espejo con bit centinela](../snippets/sprites/espejo-de-sprites-16x16-con-bit-centinela.md) | sprites | Invertir bits sin contador; ahorra la mitad de los patrones en ROM |
| [Comandos del VDP con R#17 en autoincremento](../snippets/video/comandos-vdp-con-r17-autoincremento.md) | video | HMMV, HMMM y LINE sin SUBROM, con "0 = 256" |

## Notas
- **Descompresión a VRAM (4A8Dh)**: RLE con 00h = fin, 01h-7Fh = repetir
  n veces el byte siguiente, 81h-FFh = copiar n−80h bytes literales con
  `OTIR` y 80h = nueva dirección de VRAM (2 bytes). Es casi el mismo formato
  que el de Pippols ([rle-a-vram-con-cambio-de-direccion](../snippets/descompresion/rle-a-vram-con-cambio-de-direccion.md)),
  por eso no se repite como snippet.
- **Lista de órdenes de carga (4AB0h)**: tabla terminada en FFh con tres
  tipos de orden: bloque RLE, bloque sin comprimir (`OTIR`) y "copiar
  patrones de VRAM en espejo". Un pequeño intérprete que separa los datos
  de cómo se cargan.
- **Pausa con STOP (4124h)**: en la ISR lee SNSMAT filas 7 (STOP) y 1 con
  detección de flanco; al pausar guarda los volúmenes del PSG (R8-R10) con
  RDPSG y los pone a 0; al seguir los repone. Técnica de flancos ya vista en
  Pippols ([deteccion-de-flancos-pulsacion-nueva](../snippets/entrada/deteccion-de-flancos-pulsacion-nueva.md)).
- Dirección de VRAM (4A39h/4A58h): R#14 se calcula con `RLCA / RLCA / AND 3`
  sobre H, es decir, solo direcciones de 16 bits (64 KB), y el resto va
  con `DI`/`EI` alrededor, imprescindible porque el juego corre con
  interrupciones anidadas.
- Al arrancar pone SP = F0F0h y borra C000h-F0EFh con `LDIR`; desactiva el
  clic de teclado (CLIKSW = 0).

## Pendiente
- El reproductor de música (bancos 14-15, entrada 9497h) y su formato de
  datos.
- La lógica de scroll: cómo se rellena la parte de VRAM que entra en
  pantalla con HMMM desde otras páginas.
- Qué hace la rama alternativa del INIT (salta a B880h con el banco 9 en
  A000h cuando C110h vale 2).
