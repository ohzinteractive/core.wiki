## Generales
- Un `gltf + bin` no se puede decodificar con `DRACO`.

## Blender
- Blender usa el sistema de coordenadas "right hand". Esto significa que el eje Z apunta para arriba. Esto es un problema, porque en WebGL, el eje Y apunta para arriba. (Falta definir que se debe hacer para tener esto en cuenta).

- Si se importa una escena u objeto (glb) dentro de una escena existente, y esta escena ya tiene objetos, Blender renombra a los objetos nuevos si los nombres que vienen ya estan utilizados. Por ejemplo, si en la escena tengo un cubo llamado "cubo", luego importo un glb con un mesh llamado "cubo", el nuevo mesh se renombra a "cubo001" (siendo 001 una secuencia de numeros).

## Cinema 4D

## Maya

