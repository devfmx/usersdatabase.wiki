El sitio de administración que maneja Django se basa en aplicaciones las cuales son como módulos de la plataforma, tu cuenta tiene acceso a todos los módulos.

# Attendance y Students

Puedes hacer todo lo que un Sensei puede hacer tal cuál como está descrito [aquí](https://github.com/devfmx/usersdatabase/wiki/Gu%C3%ADa-para-el-Sensei) más la posibilidad de crear nuevos **Batch** y nuevos **Programas** (cintas). Es tu responsabilidad como super usuario crear los programas y batches necesarios para que los Senseis puedan comenzar a registrar gente cómo debe de ser.

# Authentication and Authorization

Este es un módulo nativo de Django en el que puedes crear nuevos usuarios y grupos, en la plataforma existe un grupo llamado **Senseis** con todos los permisos ya configurados.

### Creación de nuevos Senseis.
* Ingresa a **Users** dentro del grupo **Authentication and Authorization** y selecciona crear nuevo usuario.
* Deberás configurarle una contraseña provisional y agregar todos sus datos básicos como **email** y **nombre**.
* Marca la casilla **Staff status**.
* Selecciona el grupo **Senseis** y agrégalo al usuario.

