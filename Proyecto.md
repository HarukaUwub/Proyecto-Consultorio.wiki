## Proyecto

### Diagrama de Flujo

![Diagrama de Flujo](https://docs.google.com/document/d/1-H4d6dogYX1havRqWCMpJL6rDbYR-DxhDldwz_mqyHg/edit?usp=sharing)

### Clases

- **Main:** Clase principal que contiene el punto de entrada del programa. Gestiona la interacción con el usuario y las operaciones del sistema.

- **User:** Clase base que representa a un usuario genérico. Contiene propiedades como `identifier` y `password`, así como sus getters y setters.

- **Administrador:** Subclase de `User` que representa a un administrador del sistema.

- **Doctor:** Subclase de `User` que representa a un doctor. Además de las propiedades heredadas, tiene propiedades adicionales como `name` y `specialty`.

- **Patient:** Subclase de `User` que representa a un paciente. Además de las propiedades heredadas, tiene una propiedad adicional `name`.

- **Appointment:** Subclase de `User` que representa una cita médica. Además de las propiedades heredadas, tiene propiedades adicionales como `doctorId`, `patientId`, `dateTime` y `reason`.

