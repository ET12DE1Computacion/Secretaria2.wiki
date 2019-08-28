#  Base de datos
### Faltas
## TipoAusencia
En esta tabla se almacenan los tipos de ausencias que se refiere a las distintas asignaturas que el alumno cursa actualmente.
#### Atributos
- **idTipoAusencia:** Es el atributo con la que se identifica la ausencia.
- **tipoAusencia:** Es el tipo se ausencia que puede tener el alumno.
- **falta:** Es la falta expresada en decimales o enteros.

#Falta
En esta tabla se almacenanlas faltas del almuno y almacenando: la fecha de la falta, el tipo de falta, si esta justificada, el tipo de ausencia y el lehajo del alumno.
###Atributos
- #####legajo: Es el atributo con el que identifica el legajo del alumno.
- #####idTipoFalta: Es el atributo que identifica el tipo de falta.
- #####idTipoAusencia: Es el atributo que identifica el tipo de ausencia.
- #####fecha: Es la fecha de la falta.
- #####falta: Es la falta expresada con valor numerico.
- #####justificada: Expresa si la falta esta justificada o no.
