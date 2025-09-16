# TRABAJO PRÁCTICO 3

## 1. Configuración inicial del proyecto

**Crear una organización en Azure DevOps**  
Para crear la organización entré a la pantalla principal de Azure DevOps, y con el botón *Create organization* generé mi propia organización, a la cual nombré **Ingeniería de Software III - Reyna Agustin**.

**Crear un proyecto con la metodología ágil que consideres apropiada**  
Dentro de la organización, creé un nuevo proyecto con el botón *New Project*. Lo llamé **Ingeniería de Software III**. Lo configuré como privado y con la metodología ágil **Agile**, que se ajusta a un desarrollo iterativo con historias de usuario y tareas técnicas.

**Configurar los equipos y áreas del proyecto**  
Fui a *Project settings → Teams* y allí creé dos equipos de trabajo: **Backend** y **Frontend**.  

---

## 2. Gestión del trabajo con Azure Boards

**Crear un Epic que represente una funcionalidad completa**  
En *Boards → Work items* creé un nuevo Work Item de tipo Epic, al que llamé **Gestión de usuarios del sistema**, que agrupa la funcionalidad general de registro, login y actualización de perfil de los usuarios.

**Crear 3 User Stories relacionadas con el Epic**  
Dentro del Epic, en *Related Work → Add link → Child*, agregué 3 historias de usuario:  
- **Registro**: permitir a un usuario registrarse en el sistema.  
- **Login**: permitir iniciar sesión con credenciales válidas.  
- **Actualizar perfil**: permitir modificar datos del perfil del usuario.  

**Crear 2 Tasks por cada User Story**  
En cada User Story, en la sección *Related Work → Add link → Child → Task*, agregué dos tareas:  

- **Registro**  
  - Implementar endpoint de registro en backend  
  - Diseñar formulario de registro en frontend  

- **Login**  
  - Implementar endpoint de login  
  - Diseñar formulario de login  

- **Actualizar perfil**  
  - Implementar endpoint para actualizar datos del usuario  
  - Diseñar formulario de edición de perfil  

**Crear 2 Bugs de ejemplo**  
Desde *Boards → Work items*, creé dos Bugs de ejemplo:  
- *Formulario de registro acepta mail sin @*  
- *Error al ingresar contraseña incorrecta, no muestra mensaje de error*  

**Configurar un Sprint de 2 semanas**  
En *Project settings → Project configuration → Iterations* configuré **Sprint 1** con duración de dos semanas (del 15 de septiembre al 29 de septiembre).

**Asignar los Work Items al Sprint**  
Finalmente, en cada User Story, Task y Bug modifiqué el campo *Iteration Path* y seleccioné **Sprint 1**, de modo que todos quedaran dentro del mismo Sprint.  
Así fue posible verlos en *Boards → Sprints → Taskboard* y en la vista *Backlog*.

---

## 3. Control de versiones con Azure Repos

**Importar o crear un repositorio con código de una aplicación**  
En *Repos* usé la opción *Import repository* y traje un repositorio básico  de ejemplo. De esta manera pude trabajar sobre código real en lugar de un repo vacío.

**Configurar políticas de branch para la rama principal**  
En *Project settings → Repos → Repositories → Branches → Policies*, seleccioné la rama **main** y configuré:  
- Requerir Pull Request para integrar cambios (bloqueando push directo).  
- Requerir al menos **1 reviewer** para aprobar el merge.  

**Crear al menos 2 branches de feature**  
En *Repos → Branches* usé *New branch* para crear dos ramas nuevas a partir de `main`:  
- `feature/registro`  
- `feature/login`  

**Realizar cambios y crear Pull Requests**  
Desde la interfaz web cambié a cada branch e hice cambios mínimos en los archivos (agregando comentarios en el código/README).  
Luego, desde *Repos → Pull requests*, abrí un PR desde cada branch hacia `main`. El sistema aplicó las políticas configuradas y me pidió al menos un revisor.  
Finalmente aprobé los PRs y completé el merge, validando el flujo de trabajo:  
- desarrollo en ramas de feature,  
- revisión obligatoria,  
- integración a main solo mediante Pull Requests.  

---