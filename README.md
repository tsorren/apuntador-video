# Apuntador

Página web de un solo archivo para que cada integrante de un grupo grabe, en su casa, su cámara y su voz sobre su
tramo de un video ya cronometrado. Muestra la frase que hay que decir en cada momento, la siguiente y cuánto falta,
y graba con la cámara y el micrófono del navegador.

El sitio no guarda ni envía nada:

- el cronograma (el guion con los tiempos) se abre desde tu computadora y vive solo en la pestaña;
- el video del tramo, si lo elegís para verlo mientras hablás, tampoco sale de tu computadora;
- la grabación se descarga como archivo; nadie más la recibe hasta que vos la mandes.

La página no pide nada a otros sitios: ni fuentes, ni scripts, ni datos. Anda publicada o abierta con doble clic
desde la computadora.

## Cómo se usa

1. Abrí la página. Si tu grupo te mandó un link con `?tramo=<id>`, usá ese: tu tramo queda elegido.
2. «Abrir cronograma» y elegí el `tramos.json` que te mandó el grupo, o arrastralo a la página.
3. Si querés, «Video del tramo» y elegí el video que te mandaron, para verlo mientras hablás.
4. «Ensayar sin grabar» corre el reloj sin pedir la cámara; un clic en la línea de tiempo salta a esa frase.
5. «Grabar» pide la cámara y el micrófono (dale permiso, poné la cara adentro del cuadrado y los auriculares),
   cuenta 3, 2, 1 y graba hasta el final del tramo (o hasta «Parar»). «Descargar» guarda
   `tramo-<id>-<persona>.webm` (o `.mp4` si el navegador solo graba ese formato).
6. Mandale el archivo, sin cambiarle el nombre, a quien arma el video.

Sin cámara, o con la cámara negada, la página ofrece «Grabar solo la voz»: la descarga trae solo audio y el video
final usa tu voz sin el cuadrado de la cara.

## Formato del cronograma

Lo genera el comando `cronograma` de la skill `video-guiado`; acá no se edita a mano.

```json
{"titulo": "...", "generado": "AAAA-MM-DD", "largo": 120.0, "palabras_por_seg": 2.3,
 "tramos": [{"id": "t1", "persona": "...", "tema": "...", "parte": "...", "largo": 40.0,
   "frases": [{"inicio": 0.0, "dur": 7.5, "dice": "Lo que se lee en voz alta.", "pantalla": "La idea de la banda"}]}]}
```

`inicio` y `dur` van en segundos desde el comienzo del tramo; entre frases puede haber silencio. Un archivo sin
`tramos`, o con tramos sin `id`, `persona`, `largo` o `frases`, se rechaza con un aviso.

## Prueba

`node prueba.cjs` (en la skill `video-guiado`) levanta un servidor local, abre Chromium con cámara y micrófono
falsos y prueba la carga del cronograma, `?tramo=`, el ensayo, la grabación, la descarga, la voz sola, que no se
superponga nada a 1280 y 320 px y que no haya pedidos a otro sitio. Sale con 0 si todo pasa.
