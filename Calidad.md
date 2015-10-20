El análisis realizado a continuación es con valores de Sonar tomados el día **Martes 20 de Octubre.**

**1.Tamaño**

A la fecha especificada el **total de líneas de código analizadas** fueron 9392. Además se cuenta con 182 ficheros del proyecto,  29 directorios y finalmente se tiene 14605 lineas de código del proyecto. 

A manera de estructura se cuenta con 810 métodos, 141 clases, 3051 sentencias y 458 accesores del proyecto.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Lineas%20Codigo3.PNG)

**2. Complejidad**

Según la Complejidad ciclomática: métrica del software que proporciona una medición cuantitativa de la complejidad lógica de un programa.

Se juzga que el riesgo actual del proyecto se tiene que:

**Método:** 2.3  -> Programa Simple, sin mucho riesgo

**Clases:**  6.4 -> Programa Simple, sin mucho riesgo

**Archivos:** 7.4 -> Programa Simple, sin mucho riesgo

Éstos valores **aumentaron** con respecto a los datos obtenidos en el cierre del ciclo 2.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Complejidad3.PNG)

**3. Documentación**
Se tiene que el 61,8% del código se encuentra documentado, resaltando que se tienen 1205 líneas de comentarios.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Doc3.PNG)

**4. Deuda Técnica**

Actualmente, el proyecto se encuentra con calificación A con un Ratio de deuda Técnica del 1,2%, lo cual indica la relación existente entre la deuda técnica actual y el esfuerzo de reiniciar el proyecto. EL tiempo para dar solución a la deuda es de 5 días y 4h, en este aspecto consideramos que es manejable para el equipo y se puede dar solución en el nuevo ciclo del proyecto. Se nos incremento en 4 días con respecto al ciclo 1 debido al incremento de manejo de excepciones, principales bugs que están siendo reportados en Sonar.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Debt3.PNG)

Se tiene que:

**1. Bloqueante:** no tenemos problemas bloqueantes

**2. Crítica:** existen 27 errores críticos los cuales hacen referencia al manejo de throw y exceptions.

**3. Mayor:** se presentan 161 errores, relacionados con duplicación de algunas sentencias de código e issues relacionados bloques comentados en el código.

**4. Menor:** tenemos 110 errores relacionados con la forma como se hace el return de algunos atributos.

**5. Info:** existen 3 relacionados con la forma como se realizan los comentarios.

Finalmente se muestra un gráfica del comportamiento de la deuda técnica en el transcurso del tiempo.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/PiramideDebt3.PNG)

**5. Cobertura de código con la implementación de pruebas**

Se hizo un trabao fuerte en el equipo para lograr tener más del **50%** de cobertura del código. Según la metrica en sonar se tiene un **58,8%** de cobertura de código, ***65,6%* de cobertura de líneas de código. Todos los tests realizados tienen una ejecución exitosa.

EL total de TESTS elaborado es de **247**.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/CoberturaCodigo.PNG)