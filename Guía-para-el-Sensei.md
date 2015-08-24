El sitio de administración que maneja Django se basa en **_aplicaciones_** las cuales son como _módulos de la plataforma_, tu cuenta tiene acceso a dos módulos, el módulo de **students** y el módulo de **attendances**.

# Students

El módulo de **students** es el que contiene toda la información de nuestros usuarios, eres libre y tienes los permisos para poder cambiar dicha información así que editemos las cosas con cuidado.

### Cosas que puedes hacer
* Puedes listar a todos los usuarios, puedes filtrarlos por programa, o puedes hacer búsquedas entre ellos basados en un _nombre_, un _email_ o un _numero telefónico_.
* Puedes editar la información de un usuario, tal como el **programa al que pertenece**, la escuela en la que estudia/estudiaba, el trabajo en el que labora/laboraba, su edad, el estado de residencia, sus redes sociales, el email e incluso su nombre.

### Reglas para editar y agregar des estudiantes.
* Sólo puede haber un hacker con el mismo nombre, mail o número telefónico.
* Revisa antes que el hacker no exista, el sistema de búsqueda es lo bastante maduro para encontrarlo por ti.
* Un hacker puede tener más de una escuela, sólo recuerda, una escuela tiene especialidad así que si no existe la escuela con la especialidad en la que estudia el hacker, puedes y debes crear una nueva.
* Un hacker puede tener más de un trabajo, sólo recuerda que un trabajo pertenece a un área laboral, de manera que el trabajo podría ser CTO en **startup_chingona** y el área de trabajo podría también ser **tecnología** o **emprendimiento**. Siéntete libre de registrar nuevos trabajos y áreas laborales.
* Un hacker puede estar en más de un programa, esto sucede debido a que tenemos hackers que van a volver a tomar otro batch pero en otro programa. Ten cuidado cuando cambies a un hacker de cinta.

#Attendances

El módulo **attendances** es el encargado de llevar el seguimiento de los hackers tras cada sesión dada. En pocas palabras, de pasar lista.

La mayor parte de la interacción la harás en la URL [http://devf-users.devf.mx/attendance/](http://devf-users.devf.mx/attendance/) pero si necesitas cambiar algo en el tiempo, puedes hacerlo en la consola de administración.

### [http://devf-users.devf.mx/attendance/](http://devf-users.devf.mx/attendance/) 
Esta URL sólo funciona por día, así que en el transcurso del día deberás marcar quienes de tus hackers si llegaron a la sesión y quienes no. **NO VAYAS A OLVIDAR HACERLO**. En la URL tenemos tres estados: **It's here**, **It's not here** y **We don't know!**. Al final del día no debe quedar ni un hacker en el estado **We don't know!** ya que eso arruinaría los conteos finales y las estadísticas.

#Preguntas frecuentes

##### ¿Cómo entrar a la plataforma de administrador?
Visita http://devf-users.devf.mx/admin/ para iniciar sesión

##### ¿Qué debo hacer una vez que inicié sesión?
* Cambia la contraseña en [este link.](http://devf.dev:8000/admin/password_change/)

##### ¿Cómo cambio mi username?
* Contacta a un superusuario