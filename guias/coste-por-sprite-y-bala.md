# Bajar el coste por sprite y por bala

Guía que junta lo aprendido en Zanac A.I. (Compile, MSX1) y Firebird
(Konami, MSX2) sobre cómo gestionan objetos y balas, y qué combinación sale
más barata. Supone que ya tienes ISR propia y volcado de la SAT con `OUTI`.

## Cómo lo hace cada juego

| Parte | Zanac (MSX1) | Firebird (MSX2) |
|---|---|---|
| Ranuras | 26 × 32 bytes; 5 fijas (jugador, 3 disparos, arma) + 21 de pool | Enemigos 10 × 128 bytes, balas enemigas 8 × 128 bytes |
| Crear objeto | Primera ranura con tipo 0 ([pool](../snippets/memoria/pool-de-objetos-con-banderas-de-comportamiento.md)) | Primera ranura con tipo 0 |
| Movimiento | 8.8 con signo, banderas de comportamiento | 8.8 con velocidad y aceleración |
| SAT | Reconstruida cada cuadro con un puntero ([lista por puntero](../snippets/sprites/lista-de-sprites-por-puntero-solo-objetos-vivos.md)) | Pool persistente, Y = E0h libre ([SAT pool](../snippets/sprites/sat-pool-persistente-con-marcador-en-y.md)) |
| Colisión entre objetos | Intervalos con caja por patrón, ~175 T por blanco ([intervalos](../snippets/sprites/colision-por-intervalos-con-hitbox-por-patron.md)) | Resta + `CP` sin signo, ~51 T por bala ([AABB](../snippets/sprites/colision-aabb-resta-y-cp-sin-signo.md)) |
| Quién contra quién | Enemigo contra 5 ranuras fijas | Cada bala enemiga contra el jugador |
| Colisión con el fondo | No estudiada aquí | Mapa de tiles en RAM + tabla de atributos ([fondo](../snippets/general/colision-con-fondo-mapa-en-ram-y-tabla-de-atributos.md)) |
| Ritmo de la lógica | 60 Hz | 30 Hz (lógica cada 2 interrupciones) |
| Salida de pantalla | La ranura se libera sola al pasar Y = D0h | Se libera al salir de los límites o chocar con el fondo |

## Receta para un matamarcianos con muchas balas

1. **Ranuras pequeñas solo para balas** (8 bytes: tipo, Y, fracción Y, X,
   fracción X, velocidad Y, velocidad X, sprite), alineadas para recorrerlas
   con HL e `INC L`. `LD A,(HL)` cuesta 8 T frente a 21 T de `(IX+n)`.
   Los enemigos pueden seguir en ranuras grandes con IX.
2. **Ranuras fijas para los disparos del jugador**, separadas del pool de
   balas enemigas (como Zanac): una lluvia de balas nunca deja al jugador
   sin disparo, y los enemigos saben dónde mirar.
3. **Colisión bala-jugador con resta + `CP` sin signo** y el origen
   (jugador menos tamaño de bala) en registros alternativos. Y primero.
   Saltarse el bucle entero si el jugador es invulnerable.
4. **SAT**: en MSX1, lista por puntero (una bala muerta no cuesta nada al
   volcar). En MSX2 con sprites de dos capas, pool persistente.
5. **Repartir el trabajo**: la colisión con el fondo (y si hace falta la
   del jugador) una vez cada 2-4 cuadros por bala, alternando por índice
   de ranura. Agrandar la zona 1-2 píxeles para compensar.
6. **Pool lleno = la bala no sale**. Mejor que reciclar una viva.

## Presupuesto orientativo por bala y cuadro (T-states con M1)

| Paso | Con IX (como los juegos) | Con ranura de 8 bytes y HL |
|---|---|---|
| Comprobar si está viva | ~40 | ~15 |
| Mover 2 ejes en 8.8 | ~360 | ~120 |
| Colisión con el jugador (falla en Y) | ~51 | ~25 |
| Emitir a la SAT en RAM | ~220 | ~100 |
| Volcar a VRAM (4 `OUTI` + relleno) | ~110 | ~110 |
| **Total** | **~780** | **~370** |

Un cuadro de 60 Hz tiene ~59.700 T (50 Hz: ~71.600 T). Con la versión
ligera, 32 balas son ~12.000 T, un 20% del cuadro.

La columna "con HL" son estimaciones a partir de las rutinas de los
juegos, no código medido.
