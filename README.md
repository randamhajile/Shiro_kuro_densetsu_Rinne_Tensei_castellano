# Parche de traducción al castellano de *Shiro to kuro no densetsu - Rinne tensei hen (La leyenda de la luz y la oscuridad - Reencarnación)* (MSX)
Traducción completa no oficial al castellano del juego *Shiro to kuro no densetsu: Rinne tensei hen* (Soft Wing, 1986) de MSX que salió en versión de cinta de casete y en una recopilación en disquete. En este caso se ha hecho a partir de la versión de disquete. Dicho juego es la segunda entrega de la saga y es un *Adventure Game*, tal como se definía en la época.

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo. Se ha probado su funcionamiento en el emulador openMSX con un Sony HB-F500 (MSX2 japonés).

## Portadas
| | |
|---|---|
| ![Pantalla de título](capturas/cf_raw20190930-0009.webp) | ![Portada de la edición recopilatoria en formato disquete](capturas/shiro_soshu.png) |
| Portada del juego en la edición en cinta de cassete | Portada de la edición recopilatoria en formato disquete |

## Capturas
| | |
|---|---|
| ![Pantalla de título](capturas/captura2.png) | ![El Caballero de Cristal](capturas/captura1.png) |
| Pantalla de título | El Caballero de Cristal |
| ![Juana de Arco](capturas/captura3.png) | ![Yodogimi](capturas/captura4.png) |
| Juana de Arco | Yodogimi |

## Qué necesitas

El juego correspondiente a la recopilación de la saga en formato DSK, exactamente este:

| | Valor |
| --- | --- |
| Nombre habitual | `Legend of White and Black Compilation - Rinne-Tensei-Hen (1991)(Soft Studio WING).dsk` |
| Tamaño | 737 280 bytes |
| CRC32 | `c5f53731` |
| MD5 | `1ec7650f0d2883e9797cca6cef6b57c0` |
| SHA-1 | `6e90b94c369c516d10b712077411724bf7a97076` |

El parche es [`releases/SKD_Rinne_Tensei_ES_v1.0.ips`](releases/SKD_Rinne_Tensei_ES_v1.0.ips), también disponible en la página de la release v1.0.

## Cómo aplicar el parche

Elige una de estas formas:


**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `abd32b88` |
| MD5 | `16b927c4f9d497174c58257ffac91af4` |
| SHA-1 | `d9ddbe531d675c6f9ec105da875810341e684563` |

## Qué hay en el repositorio

- `releases/SKD_Rinne_Tensei_ES_v1.0.ips`: el parche.
- `docs/`: solución, notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F500 (emulador openMSX), aplicando la solución que se encuentra en el fichero de [solución](docs/solucion.pdf).

## Créditos

* **Juego original:** 白と黒の伝説 ～輪廻転生編～ (Shiro to kuro no densetsu: Rinne tensei hen), Soft Studio Wing, 1986.
* **Traducción inicial y corrección de bugs:** Claude (IA).
* **Traducción final, revisión y edición:** randamhajile.
* **Imágenes de carátula:** Escaneos obtenidos con fines informativos y de preservación cultural a través de [Game Preservation Society (gamepres.org)](https://gamepres.org).
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
