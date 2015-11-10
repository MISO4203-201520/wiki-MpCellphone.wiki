Para el ciclo 4, la calidad se trabajó desde dos aspectos: planeación y corrección de defectos.

**Inspecciones**
Aprovechamos la actividad de incrementar la cobertura de pruebas para realizar inspección individual de código. Esto nos permitió encontrar defectos, en especial sobre métodos que aún no se usaban desde las capas de front y de servicios. Se priorizó y corrigió los más relevantes dejando otros de menor impacto para más adelante.

Realizamos nuevamente inspección de requerimientos y encontramos que a pesar de haber realizado esta actividad en el ciclo 3, encontramos un requerimiento para ciclo 4 que debió ser re-definido previo al desarrollo.

Con relación a las inspecciones concluimos que es una actividad muy necesaria en los proyectos de desarrollo. Estamos seguros que el tiempo invertido es menor al que posiblemente tuviéramos que utilizar para rediseñar y corregir funcionalidades incompletas o con ambigüedades.

**Corrección de defectos**
Se corrigieron los defectos encontrados en el ciclo 3, en especial relacionado con los siguientes temas:

* Persistir información en stormpath
* Ajustes al módulo de pagos
* Ajustes al módulo de comentarios

Los anteriores ajustes estaban incluidos en el plan de trabajo y en algunos casos, consumieron más tiempo de lo presupuestado. Debemos mejorar más en la estimación.

##Análisis de Sonar

El análisis realizado a continuación es con valores de Sonar tomados el día **Martes 11 de Noviembre.**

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

Actualmente, el proyecto se encuentra con calificación A con un Ratio de deuda Técnica del 0,9% (disminuyó con respecto al ciclo 2), lo cual indica la relación existente entre la deuda técnica actual y el esfuerzo de reiniciar el proyecto. EL tiempo para dar solución a la deuda es de 5 días (Factor que también disminuyo).

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Debt3.PNG)

Se tiene que:

**1. Bloqueante:** no tenemos problemas bloqueantes.

**2. Crítica:** no tenemos problemas críticos.

**3. Mayor:** se presentan 117 errores, relacionados con duplicación de algunas sentencias de código e issues relacionados bloques comentados en el código y cobertura de pruebas. Lo cual disminuyo en gran cantidad.

**4. Menor:** tenemos 24 errores. Factor qeu disminuyó en gran cantidad con respecto al ciclo 2.

**5. Info:** no tenemos problemas de tipo info.

Finalmente se muestra un gráfica del comportamiento de la deuda técnica en el transcurso del tiempo.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/PiramideDebt3.PNG)

**5. Cobertura de código con la implementación de pruebas**

Se hizo un trabao fuerte en el equipo para lograr tener más del **50%** de cobertura del código. Según la metrica en sonar se tiene un **58,8%** de cobertura de código, ***65,6%* de cobertura de líneas de código. Todos los tests realizados tienen una ejecución exitosa.

EL total de TESTS elaborado es de **247**.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/CoberturaCodigo.PNG)