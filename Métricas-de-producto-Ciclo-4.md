Las métricas de producto del ciclo 4 para medir el desarrollo del producto en este ciclo son: líneas de código, requerimientos desarrollados, cubrimiento de pruebas y costos de calidad. En esta sección revisaremos las tres primeras, hemos dispuesto de una sección exclusiva para el análisis de costos de calidad que se encuentra en la sección **Calidad Ciclo 4**.

##Lineas de código

En el enlace que se encuentra a continuación se tiene el informe acumulado de líneas de código por cada ciclo del proyecto. 

https://drive.google.com/open?id=1V6CAvhy-IjRVrb-z7g4qCpaDOyupJ2_dtzvC5fcEQTg

En este se puede observar el monto acumulado de las líneas en cada uno de los ciclos y ver cómo hemos crecido durante el proyecto. Vale resaltar que en el ciclo 2 se creció bastante con respecto a los otros debido a los cambios de los templates del proyecto.

Al cierre del proyecto tenemos un proyecto con tamaño de 16,580 LOC, de las cuales 1,966 corresponden a ciclo 4 distribuidas así:

BACK: 1,043 (incrementaron principalmente por pruebas)
REST: 257
FRONT: 666

##Desarrollo de requerimientos

De acuerdo con el proceso de estimación, los requerimientos del ciclo 4 tenían un tiempo de 52.6 horas, mientras que los de back tendría un tiempo total de 186.2 horas. Los tiempos reales de acuerdo con el registro en youtrack son de 40 y 70 respectivamente. Se debe continuar afinando el proceso tanto de estimación como de registro.

Para este ciclo teníamos un total de **7 requerimientos y 3 Controles de Cambio**. De estos desarrollos planeados quedaron faltantes dos controles de cambio para un alcance del **80%** de los requerimientos planteados para el ciclo. Lamentablemente nuestro compañero Jonathan no cumplio con sus requerimientos para este ciclo y por lo tanto tampoco las pruebas de los mismos, lo que afectó el cumplimiento de nuestros objetivos.

##Cubrimiento de pruebas

De acuerdo con el registro de SonarQube, logramos la meta de **cubrimiento de pruebas de Back del 70%** al alcanzar un **71.8%**. Debemos seguir trabajando en las pruebas de Jersey y Selenium, las cuales generaron varios conflictos en su ejecución por cuenta de configuraciones requeridas en stormpath y podam.

##Anotaciones

El equipo de soporte logró implementar una herramienta de automatización para generar una métrica de líneas de código a partir de anotaciones. La empezamos a utilizar con éxito en el equipo.