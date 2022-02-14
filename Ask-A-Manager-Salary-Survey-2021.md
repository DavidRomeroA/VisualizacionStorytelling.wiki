# Bienvenidos al Wiki

## Introducción

En el presente Wiki se puede encontrar el acceso al Dashboard que resume en cuatro módulos el procesamiento solicitado para el análisis de la encuesta de salarios. Así mismo es posible encontrar la documentación y el paso a paso generado con ayuda del lenguaje Python (gratuito) para facilitar la replicabilidad  de los resultados obtenidos.

## Dashboard

[Dashboard Ask A Manager Survey 2021](https://datastudio.google.com/embed/reporting/df53f408-a285-4d65-a975-c5a955739be6/page/6TklC)

## Documentación

### Variables originales

| Nombre Variable                          | Tipo   | Descripción                                                                                      |
| ---------------------------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| How old are you?                         | Texto  | Rangos de edad de los participantes de la encuesta.                                              |
| Industry                                 | Texto  | Industria con la que se identifican los participantes según la organización a la que pertenecen. |
| Job title                                | Texto  | Nombre del cargo                                                                                 |
| Additional context on job title          | Texto  | Contexto respecto al nombre del cargo                                                            |
| Annual salary                            | Numero | Salario anual percibido en moneda local del participante                                         |
| Other monetary comp                      | Numero | Compensaciones salariales anuales percibidas por el participante                                 |
| Currency                                 | Texto  | Moneda local en la que se perciben los ingresos                                                  |
| Currency - other                         | Texto  | Otras monedas no especificadas en el campo anterior                                              |
| Additional context on income             | Texto  | Contexto relacionado con el ingreso                                                              |
| Country                                  | Texto  | País                                                                                             |
| State                                    | Texto  | Estado (si aplica)                                                                               |
| City                                     | Texto  | Ciudad                                                                                           |
| Overall years of professional experience | Texto  | Años totales de experiencia laboral                                                              |
| Years of experience in field             | Texto  | Años de experiencia en el campo                                                                  |
| Highest level of education completed     | Texto  | Máximo nivel educativo alcanzado                                                                 |
| Gender                                   | Texto  | Género del participante                                                                          |
| Race                                     | Texto  | Raza del participante               

### Variables Modificadas

En esta nuevo mapeo de las variables se realizaron procedimientos de limpieza, selección de elementos y preprocesamiento que se encuentra detallado en el paso a paso del Script de Python. Las variables que más trabajo requirieron para su transformación fueron País, Ciudad, Salarios y Moneda Local. El objetivo de este cambio es permitir una manipulación fluida en Google Data Studio.

| Nombre Variable       | Tipo   | Descripción                                                                                      |
| --------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| How old are you?      | Texto  | Rangos de edad de los participantes de la encuesta.                                              |
| Industry              | Texto  | Industria con la que se identifican los participantes según la organización a la que pertenecen. |
| Currency              | Texto  | Moneda local en la que se perciben los ingresos                                                  |
| Pais\_Modificado      | Texto  | País                                                                                             |
| Ciudad\_Modificado    | Texto  | Ciudad                                                                                           |
| Gender                | Texto  | Género del participante                                                                          |
| Race                  | Texto  | Raza del participante                                                                            |
| Salario\_Pesos        | Numero | Salario anual en COP                                                                             |
| Compensaciones\_Pesos | Numero | Compensaciones anuales en COP                                                                    |
| Total\_Pesos          | Numero | Total Salarios en COP                                                                            |

###  Paso a paso en Script de Python

* Preliminares

La ejecución de la limpieza de los datos ha sido en su inmensa mayoría automatizada, sin embargo, es necesario tener un entorno de ejecución para el archivo Cleaning_Visualization.ipynb que acompaña esta Wiki. Si alguien no tiene conocimiento de este software o como instalarlo aquí comparto un video tutorial de menos de 2 minutos para la instalación del software gratuito necesario:

[Video Instalación Python](https://www.youtube.com/watch?v=z4oJh-ZCB7U)

* Paso a paso

Los detalles los pueden encontrar en el archivo Cleaning_Visualization.ipynb el cual se ejecuta automñaticamente y se encuentra [Aquí](https://github.com/DavidRomeroA/VisualizacionStorytelling/issues/1#issue-1136625709)

El resumen de los 15 pasos (automatizados que se deben realizar para lograr la transformación es:

Paso 1: importación de librerías para trabajo en el curso.
Paso 2 : carga de archivo original.
Paso 3 : identificar distintos países en la base de datos.
Paso 4 : mapear a Excel los distintos países y realizar la manipulación manual.
Paso 5 : leer el archivo manipulado.
Paso 6 : eliminar los registros que no coincidan con el diccionario creado.
Paso 7 : identificar distintas ciudades en la base de datos.
Paso 8: se eliminan aquellas observaciones que no arrojan coincidencias.
Paso 9: crear una nueva columna con las modificaciones de las ciudades basadas en el diccionario creado.
Paso 10: limpiar las columnas de salario anual y compensaciones.
Paso 11: eliminar de la base de datos aquellos registros cuya moneda se defina como 'Other'.
Paso 12: crear un listado de las  tasas de cambio para las distintas monedas existentes.
Paso 13: crear las columnas de salario y compensaciones en pesos Colombianos.
Paso 14: filtrar la base de datos.
Paso 15: exportar la base de datos filtrada para su visualización usando Google Data Studio

