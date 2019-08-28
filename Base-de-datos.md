#  Base de datos
### Faltas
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

### Datos Personales
## tipoDocumento
En esta tabla se almacena el tipo de documento que posee la persona.
### Atributos
- **idTipoDocumento:** Es el atributo que contiene el documento expresado con valor numerico.
- **tipoDocumento:** Es el atributo que indica si lapersona es de este pais o no.