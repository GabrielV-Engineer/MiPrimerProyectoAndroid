# Mi primer proyecto Android

Proyecto del curso Fundamentos de Android. Es una pantalla de bienvenida hecha en Java que:

1. Soporta 4 idiomas: español (default), inglés, francés y alemán.
2. Usa de fondo la imagen del marcianito como nine-patch para que se pueda redimensionar sin deformar al android.
3. Se acomoda a distintos tamaños de pantalla y a las dos orientaciones.

## Idiomas

Los textos están en `res/values/strings.xml` (español) y en `values-en`, `values-fr` y `values-de`.
Android escoge la carpeta según el idioma del teléfono y si no encuentra el idioma usa la de español.

En Android 13 o más también se puede cambiar solo el idioma de la app en Ajustes > Apps > Mi primer proyecto Android > Idioma.

![idiomas](capturas/idiomas.png)

## Fondo nine-patch

El archivo es `res/drawable-xhdpi/fondo.9.png`. Tiene un borde de 1px con líneas negras:

- Arriba: lo que se estira a lo ancho (a la izquierda y derecha del android).
- Izquierda: lo que se estira a lo alto (solo el cielo, arriba de las antenas).
- Derecha y abajo: el área de contenido, que es toda la imagen.

El cuadro del centro donde está el android no se estira, por eso no se deforma.
Las dos zonas de los lados miden lo mismo (393px) para que el android siempre quede en medio.

En morado lo que se estira para los dos lados, en verde lo que se estira para un solo lado y sin color lo que no se estira:

![zonas del nine-patch](capturas/nine-patch-zonas.png)

## Varias pantallas

- El título y el botón se colocan con guías en porcentaje (`Guideline` del `ConstraintLayout`), así guardan la proporción en cualquier tamaño.
- Los tamaños están en `dimens.xml`:
  - `values` para teléfono
  - `values-land` para horizontal (sube el título y el botón para que no tapen al android)
  - `values-sw600dp` para tablet de 7"
  - `values-sw720dp` para tablet de 10"
- Los textos van en `sp` y los tamaños en `dp`.

Vertical y horizontal:

![orientacion](capturas/orientacion.png)

Tablet de 7" y de 10":

![tablets](capturas/tablets.png)

Pantalla grande / TV:

![tv](capturas/tv.png)

## Cómo correrlo

Abrir la carpeta en Android Studio y darle Run, o desde la terminal:

```
./gradlew assembleDebug
```
