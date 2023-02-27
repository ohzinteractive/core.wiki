## Nombrado
- Escribir el nombre de los assets (texturas, modelos, etc) siempre en minúscula y la separación de las palabras siempre con guión bajo.
- **Carácteres prohibidos**: espacios, mayusculas, guiones medios (-), numeros al inicio del nombre, tildes.

Ejemplo 1:
- ❌ `03_short_back_and_sides_Bake.png`
- ✅ `avatar_03_short_back_and_sides.png`
- ✅ `avatar_03.png`

Notas:
- Comenzar el nombre del archivo con número no es compatible en algunos navegadores.
- El 03 por si solo no es muy representativo.
- La palabra Bake es redundante. Ahora si tuvieramos varias texturas con el mismo nombre, donde una es el color, otra el normal, roughness, etc. Ahi si se podria especificar. (pero en minúcula).
- Si avatar_03 tiene una sola textura, es valido escribir lo minimo posible.

Ejemplo 2: 
- ❌ `text_hair04_mediumlengthfade.png`
- ✅ `hair_04_medium_length_fade.png`
- ✅ `hair_04.png`

Notas: 
- La palabra text es redundante.
- Es preferible tener todas las palabras separadas con `_` que algunas si y otras no. Queda mas facil de leer.
- Si hair_04 tiene una sola textura, es valido escribir lo minimo posible.

Ejemplo 3:
- ❌ `hair-3 Back_side.png`
- ✅ `hair_3_back_side.png`
- ✅ `hair_3.png`
- ✅ `hair_03.png`

Notas: 
- Se está utilizando guion medio, espacio y mayúscula.
- Si hair_3 tiene una sola textura, es valido escribir lo minimo posible.

## Generales
- Un `gltf + bin` no se puede decodificar con `DRACO`.
- `Animation Layer` no soporta nombres mayores a 13 carácteres.

## Blender
- Blender usa el sistema de coordenadas "right hand". Esto significa que el eje Z apunta para arriba. Esto es un problema, porque en WebGL, el eje Y apunta para arriba. (Falta definir que se debe hacer para tener esto en cuenta).

- Si se importa una escena u objeto (glb) dentro de una escena existente, y esta escena ya tiene objetos, Blender renombra a los objetos nuevos si los nombres que vienen ya estan utilizados. Por ejemplo, si en la escena tengo un cubo llamado "cubo", luego importo un glb con un mesh llamado "cubo", el nuevo mesh se renombra a "cubo001" (siendo 001 una secuencia de numeros).

## Cinema 4D

## Maya

