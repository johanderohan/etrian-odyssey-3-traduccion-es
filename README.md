# Etrian Odyssey III: The Drowned City — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-ds/etrian-odyssey-iii-the-drowned-city)**.

Traducción al **español de España** de *Etrian Odyssey III: The Drowned City* (Nintendo DS, 2010),
el dungeon crawler de Atlus en el que un gremio de exploradores de la ciudad oceánica de Armoroad
baja al Laberinto submarino y navega por el mar en busca de la legendaria ciudad sumergida. Nunca
salió en español.

Se ha traducido **desde la versión americana en inglés** (no desde el japonés), con una biblia de
términos propia para personajes, lugares, clases, habilidades, objetos y monstruos.

La traducción se reparte como **parche**: no incluye el juego. Necesitas tu propia copia de la
versión USA para aplicarlo.

## Estado

Última versión: **[v1.0 — Primera versión](../../releases/tag/v1.0)**.

| Parte | Estado |
|---|---|
| Historia, misiones, eventos del Laberinto y del mar | Traducidos |
| Ciudad: gremio, posada, Casa Napier, bistró, Senatus, puerto | Traducidos |
| Encargos, conversaciones de la taberna, bestiario | Traducidos |
| Clases, habilidades, objetos, monstruos y lugares | Traducidos (unas 3.000 cadenas de tablas) |
| Menús, ayudas, combate y resultados | Traducidos (incluido el texto del ejecutable) |
| Texto dentro de imágenes | 97 gráficos rehechos: título, menús de combate y campamento, rótulos de las instalaciones, tarjetas de estrato, tutoriales, tarjeta de gremio, calendario, mapas y teclado |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** en las tres fuentes del juego |
| Revisión durante una partida | Parcial (ver abajo) |

En total, unos 10.600 textos del juego. Las clases son **Hoplita, Gladiador, Bucanero, Ninja,
Monje, Zodíaco, Granjero, Salvaje, Ballestero, Príncipe/Princesa, Shogun e Yggdroide**. Las
siglas son **PV/PT** y **FUE/TEC/VIT/AGI/SUE**, y los pisos se numeran como **S1, S2…** Se
conservan nombres propios del original como Armoroad, Senatus o Inver.

Se mantienen a propósito en inglés el logotipo del título y la cabecera «Result» de la pantalla de
resultados, que no cabe en castellano.

### Comprobaciones y trabajo pendiente

Se ha jugado en emulador (DeSmuME) desde partida nueva en varias rondas:

- título, creación del gremio y de aventureros de varias clases, alistar y formación;
- la ciudad entera: rótulos de entrada, posada (guardar, descansar, depósito), Casa Napier (comprar,
  vender, descripciones), bistró, Senatus (aceptar la primera misión) y puerto;
- entrada al Laberinto, tarjeta del Primer Estrato y el primer piso: varios combates completos con
  ataques, habilidades, objetos, defensa, cambio, intento de huida, estados alterados y la
  pantalla de resultados;
- campamento: estado, objetos, habilidades, equipo, ajustes, grupo, libro y opciones;
- guardar en la posada, reiniciar y cargar.

Una auditoría automática comprueba en la ROM final que cada texto coincide con la traducción, que
cabe en su espacio (en píxeles, con la fuente del juego) y que no se ha tocado nada más del juego. El
parche se ha aplicado sobre la ROM USA original y el resultado coincide byte a byte con la ROM
probada.

**No se ha jugado el juego entero**: solo el principio. No se han visto en pantalla la navegación por
el mar, los estratos posteriores, los jefes, la Ciudad Profunda ni los finales. Esos textos están
traducidos, revisados y medidos con la fuente del juego, pero sin comprobar en partida.

**No se ha probado en una Nintendo DS real.** La traducción y su revisión se han hecho con asistencia
de IA, sin revisores humanos independientes.

Si encuentras un texto cortado, en inglés o un error, abre una incidencia con una captura.

## Cómo aplicar el parche

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego en versión **USA**. El parche solo funciona con esa versión exacta.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Etrian Odyssey III - The Drowned City (USA).nds` |
   | Tamaño | 67.108.864 bytes (64 MB) |
   | MD5 | `b0d9f071824bdade6facc6798bc228cf` |
   | SHA-1 | `402e40351d59916ddfbbf58a8fa7767fa0e9e503` |

   ```bash
   md5sum "Etrian Odyssey III - The Drowned City (USA).nds"     # Linux
   md5 "Etrian Odyssey III - The Drowned City (USA).nds"        # macOS
   CertUtil -hashfile "Etrian Odyssey III - The Drowned City (USA).nds" MD5   # Windows
   ```

   Si no coincide, el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "Etrian Odyssey III - The Drowned City (USA).nds" etrian-odyssey-3-traduccion-es-v1.0.xdelta "Etrian Odyssey III (ES).nds"`
5. Comprueba que la ROM resultante tiene MD5 **`88cd67c8b59b6d6518678ce7e6f8d604`**.
6. Carga la ROM resultante en tu emulador o flashcard preferidos.

Aplica el parche sobre la **ROM USA original**, no sobre una ya traducida.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
Atlus ni con SEGA. Aquí no se distribuye el juego ni ninguna parte de él: solo un parche que
modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
