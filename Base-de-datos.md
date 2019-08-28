#  Base de datos
# Faltas
## TipoAusencia
En esta tabla se almacenan los tipos de ausencias que se refiere alas llegadas tarde, ausencia con presencia, etc.
#### Atributos
- **idTipoAusencia:** Es el atributo con la que se identifica la ausencia.
- **tipoAusencia:** Es el tipo se ausencia que puede tener el alumno.
- **falta:** Es la falta expresada en decimales o enteros.

## Falta
En esta tabla se almacenan las faltas del alumno y almacenando: la fecha de la falta, el tipo de falta, si esta justificada, el tipo de ausencia y el legajo del alumno.
#### Atributos
- **legajo:** Es el atributo con el que identifica el legajo del alumno.
- **idTipoFalta:** Es el atributo que identifica el tipo de falta.
- **idTipoAusencia:** Es el atributo que identifica el tipo de ausencia.
- **fecha:** Es la fecha de la falta.
- **falta:** Es la falta expresada con valor numerico.
- **justificada:** Expresa si la falta esta justificada o no.
#### Relaciones
- **Legajo:** Es una FK en esta tabla, y PK en la tabla de alumnos.
- **idTipoFalta:** Es una FK en esta tabla, y PK en la tabla tipoFalta. 
- **idTipoAusencia:** Es una FK en esta tabla, y una PK en la tabla tipoAusencia.

## TipoFalta
En esta tabla se almacena los tipos de falta esto se refiere a que materia falto el alumno.
### Atributos
- **idTipoFalta:** Es el atributo que identifica el tipo de falta.
- **tipoFalta:** Es el atributo que expresa la falta.

## AsistenciaCurso
En esta tabla se almacena las asistencias tomadas en el curso a los alumnos.
### Atributos
- **idCurso:** Es el atributo que identifica al curso.
- **fecha:** Es el atributo que contiene la fecha en la que se tomo lista.
- **idTipoFalta:** Es el atributo que contiene si falto o no falto.
#### Relaciones
- **idCurso:** Es una FK en esta tabla, y es PK en la tabla Curso.
- **idTipoFalta:** Es un FK en esta tabla, y es PK en la tabla detipoFalta. 


# Datos Personales
## TipoDocumento
En esta tabla se almacena el tipo de documento que posee la persona.
### Atributos
- **idTipoDocumento:** Es el atributo que contiene el documento expresado con valor numerico.
- **tipoDocumento:** Es el atributo que indica si lapersona es de este pais o no.

# Nacionalidad
En esta tabla se almacena la nacionalidad de los alumnos.
### Atributos
- **idNacionalidad:** Es el atributo que identifica la nacionalidad.
- **Nacionalidad:** Es el atributo que contiene la nacionalidad.

# DominioMail
En esta tabla contiene los dominios de un mail: gmail. yahoo, etc.
### Atributos
- **idDominioMail:** Es el atributo que identifica el dominio del mail.
- **dominio:** Es el atributo que contiene el dominio del mail.

# Domicilio
En esta tabla contiene el lugar en el que esta actualmente viviendo la persona el domicilio.
### Atributos
- **idDomicilio:** Es el atributo que identifica el Domicilio.
- **calle:** Es el atributo que contiene la calle en la que esta hubicado el domicilio.
- **altura:** Es el atributo que contiene la Altura en la que esta hubicadoel domicilio .
- **piso:** Es el atributo que indica el piso del departamento de la persona.
- **departamento:** Es el atributo que contiene el departamento de la persona.
- **codigoPostal:** Es el atributo que contiene el codigo postal del domicilio. 
- **observacionDomicilio:** Especificacion del sub domicilio en casos puntuales.
- **idLocalidad:** Es el atributo que identifica la localidad.
#### Relaciones
- **idLocalidad** Es el FK de esta tabla, y el PK de la tabla localidad.

# Localidad
En esta tabla contiene La localididad en la que se encuentra el domicilio de la persona.
### Atributos
- **idLocalidad:** Es el atributo que identifica la localidad.
- **localidad:** Es el atributo que contiene la localidad.

# Persona
En esta tabla representa a una individuo de la raza humana.
### Atributos
- **idPersona:** Es el atributo que identifica a la persona.
- **idTipoDocumento:** Es el atributo que identifica al tipo de documento.
- **nmrDocumento:** Es el atributo que contiene el numero d documento .
- **idNacionalidad:** Es el atributo que indentifica la nacionalidad de la persona.
- **idDominioMail:** Es el atributo que identifica el dominio del mail de la persona.
- **nombre:** Es el atributo que contiene el nombre de la persona. 
- **apellido:** Esel atributo que contiene el apellido de la persona.
- **nacimiento:** Es el atributo que contiene la fecha del nacimiento de la persona.
- **telefono1:** Es el  numero telefonico de la persona.
- **telefono2:** Es otro numero telefonico de la persona.
- **mail:** Es mail de la persona.
- **idDomicilio:**es el atributo que idenifica el domicilio
#### Relaciones
- **idTipoDocumento** Es una FK de esta tabla, y el PK de la tabla tipoDeDocumento.
- **idDomicilio** Es un FK en esta tabla, y el PK de la tabla Domicilio.
- **idDominioMail** Es una FK en esta tabla, y el PK de la tabla dominioMail.
- **idNacionalidad** Es una FK en esta tabla,y PK en la tabla Ncionalidad.
