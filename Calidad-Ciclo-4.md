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

Los costos de calidad asociados a estos cambios es alrededor de 11 horas en corrección de defectos y unas 8 horas en revisión de código.

Corrección de defectos | Inspección de código | Inspección de Requerimientos|Total
:--:|:--:|:--:|:--:
 11 |7|1| 19 horas

##Análisis de Sonar

El análisis realizado a continuación es con valores de Sonar tomados el día **Martes 11 de Noviembre.**

**1.Tamaño**

A la fecha especificada el **total de líneas de código analizadas** fueron 10855. Además se cuenta con 207 ficheros del proyecto,  34 directorios y finalmente se tiene 16522 líneas de código del proyecto. 

A manera de estructura se cuenta con 960 métodos, 157 clases, 3601 sentencias y 507 accesores del proyecto.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/LOC4.PNG)

**2. Complejidad**

Según la Complejidad ciclomática: métrica del software que proporciona una medición cuantitativa de la complejidad lógica de un programa.

Se juzga que el riesgo actual del proyecto se tiene que:

**Método:** 2.3  -> Programa Simple, sin mucho riesgo

**Clases:**  6.4 -> Programa Simple, sin mucho riesgo

**Archivos:** 7.4 -> Programa Simple, sin mucho riesgo

Estos valores **aumentaron** con respecto a los datos obtenidos en el cierre del ciclo 2.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Complejidad4.PNG)

**3. Documentación**
Se tiene que el 62,4% del código se encuentra documentado, resaltando que se tienen 1724 líneas de comentarios.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Doc3.PNG)

**4. Deuda Técnica**

Actualmente, el proyecto se encuentra con calificación A con un Ratio de deuda Técnica del 0,7% (disminuyó con respecto al ciclo 3), lo cual indica la relación existente entre la deuda técnica actual y el esfuerzo de reiniciar el proyecto. El tiempo para dar solución a la deuda es de 4 días con 6 horas (Factor que también disminuyó).

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Debt4.PNG)

Se tiene que:

**1. Bloqueante:** no tenemos problemas bloqueantes.

**2. Crítica:** no tenemos problemas críticos.

**3. Mayor:** se presentan 118 errores, relacionados con duplicación de algunas sentencias de código e issues relacionados bloques comentados en el código y cobertura de pruebas. Lo cual disminuyó en gran cantidad.

**4. Menor:** tenemos 14 errores. Factor que disminuyó en gran cantidad con respecto al ciclo 3.

**5. Info:** no tenemos problemas de tipo info.

Finalmente se muestra un gráfica del comportamiento de la deuda técnica en el transcurso del tiempo.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Debt4-Piramide.PNG)

**5. Cobertura de código con la implementación de pruebas**

Se hizo un trabajo fuerte en el equipo para lograr tener más del **70%** de cobertura del código. Según la métrica en sonar se tiene un **73,3%** de cobertura de código, ***77,6%* de cobertura de líneas de código. Todos los tests realizados tienen una ejecución exitosa. Lamentablemente no pudimos avanzar correctamente con las pruebas de servicios y Selenium por lo que nos concentramos en que a nivel de backend se superara lo esperado.

El total de TESTS elaborado es de **265**.

![](https://github.com/MISO4203-201520/wiki-MpCellphone/blob/master/Test.PNG)