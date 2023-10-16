### 1. Actualizar branch main 
- `git pull origin main`

### 2. Crear un branch desde main
- `git checkout -b feature/xxx`
- El nombre del branch puede ser `feature/xxx-xxx` o `bug/xxx-xxx`.

### 3. Trabajar dentro del nuevo branch
- Se pueden crear tantos commits como sea necesario.
- Es preferible varios commits con pequeños cambios que un gran commit para una feature general (es mas facil de revisar y de navegar por el historial en el futuro).
- El nombre del commit es importante. Haciendo pequeños commits, el nombre debe describir lo que hacen los cambios dentro del commit.
- Siempre que sea posible, separar los commits de desarrollo WebGL (Shaders, Materiales, Escenas), del desarrollo general (integración). De esta manera es mas facil la revisión y la asignación de revisores.

### 4. Crear un Pull Request desde el branch hacia `main`
- Es válido crear un Pull Request de una funcionalidad no terminada. Por ejemplo si se necesita una revisión temprana, o asistencia de otro miembro del equipo.
- Relacionado a lo anterior, un Pull Request abierto puede tener varias iteraciones de revisión. Por lo tanto se puede seguir realizando commits en el branch una vez que el Pull Request este abierto. El Pull Request abierto se actualiza automaticamente cada vez que se pushea en el branch.
- Solo debe haber un Pull Request por branch.

### 5. Revisar y aprobar Pull Request:
- Una vez que el Pull Request está listo para ser revisado (o en el caso de necesitar una revision temprana), se debe asignar al revisor o los revisores correspondientes. En nuestro caso:
  - Desarrollo relacionado a WebGL: Rama (@ramirofages).
  - Desarrollo general: Fede (@fedegratti).
- Los revisores pueden:
  - Aprobar y mergear el Pull Request sin dejar feedback.
  - Aprobar y mergear el Pull Request dejando algún comentario de sugerencia para el futuro.
  - Solicitar cambios en el código, dejando comentarios explicativos y posibles sugerencias.
- Solo los revisores están autorizados a mergear el pull request a `main`, excepto que los revisores especifiquen lo contrario.
- Una vez que el Pull Request es aceptado y mergeado, el branch correspondiente es borrado de Github, por lo tanto también debería ser borrado localmente (o al menos se deberia dejar de utilizar).
