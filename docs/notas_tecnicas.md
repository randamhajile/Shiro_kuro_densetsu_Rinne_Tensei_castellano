## Traducción
- Memoria y fuente propia (los 5 programas): los textos se guardan en bloques en la VRAM, y un cargador los lee al empezar con la pantalla apagada. Así caben las traducciones, que son más largas que el japonés, y se pueden mostrar tildes, ñ, ¿ ¡ « » y ç con una fuente propia.
- Cuadro de diálogo: el texto se centra y se pagina con «Pulsa RETURN». Cuando un segundo texto cae en el mismo cuadro, ya no sale desalineado (se le añade el espacio inicial que tenían los originales). Una pausa «Pulsa RETURN» en mitad de un texto ahora espera de verdad la tecla y limpia el cuadro.
- Pantallas de texto completo: los párrafos quedan centrados, y se arregló que solo la primera línea del párrafo del Director saliera sangrada.
- Créditos de la traducción: se añadieron en la pantalla final de la saga, justo debajo del texto que acaba en WING.

## Corrección de bugs
- Final del capítulo 3: al terminar, el juego ahora marca P(11)=1 (el original solo lo hacía en otros dos puntos). Con eso se carga el desenlace correcto del capítulo 2 en vez de volver al principio.
- Mensaje «Has reencarnado desde Francia»: al salir del capítulo 5 se marca P(0)=3 (origen: Japón antiguo). Antes seguía valiendo 2, el origen Francia.
- Pista de la pared del subsuelo (capítulo 3): la condición original P(30)=3 se cumplía siempre y tapaba los mensajes de «Juana» y de la estatua del zombi. Ahora la pista de Glasdale solo sale cuando P(1)>0, es decir, tras conseguir la piedra en el capítulo 4. Esa condición es una deducción mía de lo que quería el autor.
