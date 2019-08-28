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

## asistenciaCurso
En esta tabla se almacena las asistencias tomadas en el curso a los alumnos.
### Atributos
- **idCurso:** Es el atributo que identifica al curso.
- **fecha:** Es el atributo que contiene la fecha en la que se tomo lista.
- **idTipoFalta:** Es el atributo que contiene si falto o no falto.
#### Relaciones
- **idCurso:** Es una FK en esta tabla, y es PK en la tabla Curso.
- **idTipoFalta:** Es un FK en esta tabla, y es PK en la tabla detipoFalta. 

## tipoFalta
En esta tabla se almacena los tipos de falta esto se refiere a que materia falto el alumno.
### Atributos
- **idTipoFalta:** Es el atributo que identifica el tipo de falta.
- **tipoFalta:** Es el atributo que expresa la falta.



# Datos Personales
## tipoDocumento
En esta tabla se almacena el tipo de documento que posee la persona.
### Atributos
- **idTipoDocumento:** Es el atributo que contiene el documento expresado con valor numerico.
- **tipoDocumento:** Es el atributo que indica si lapersona es de este pais o no.