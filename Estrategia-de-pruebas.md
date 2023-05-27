# Resumen de la estrategia de pruebas. 

La estrategia completa, usando el formato dado en el curso, se puede encontrar en: 


## Objetivos

Esta estrategia tiene en cuenta la disponibilidad de varios ingenieros automatizadores durante ocho semanas, al igual que la posibilidad de usar tiempo de máquina y algunos recursos adicionales (como API para generación de datos), de manera que se puedan realizar varios tipos de pruebas. Los objetivos son: 

* **OBJ-1**: Mejorar la calidad de la aplicación y la experiencia de usuario al identificar y corregir errores de funcionalidad y usabilidad en los diferentes módulos de Ghost. 

* **OBJ-2**: Disminuir riesgos de bloqueo de la aplicación por acciones de los usuarios, mediante la verificación de validaciones de datos (con datos generados a-priori y aleatoriamente) y respuesta a eventos aleatorios. 

* **OBJ-3**: Garantizar la correcta visualización de la aplicación (“cross-browser visual testing”) en los navegadores más usados actualmente: Chrome, Safari, Edge y Firefox, cada uno en la última versión y las tres anteriores (StatCounter, 2023). 

* **OBJ-4**: Contribuir a la liberación más rápida y con mejor calidad (sin errores de regresión) de nuevas versiones de Ghost mediante el desarrollo de un conjunto de pruebas automatizadas. 

## Presupuesto

<html>
<body>
<!--StartFragment-->

Recursos Humanos
--
  | Cantidad | Horas dedicadas por unidad | Valor Hora | Valor Total
Ingeniero automatizador senior | 4 | 64 | US$8.54 | US$2186.24
Recursos Computacionales
Amazon AWS r6g.xlarge | 1 | 400 | US$0.2016 | US$80,64
Amazon AWS a1.2xlarge | 1 | 40 | US$0.2040 | US$8.16
API de Mockaroo | 1 | - | US$60.00 | US$60.00
 
TOTAL | US$ 2335.04

<!--EndFragment-->
</body>
</html>


## TNT (Técnicas, Niveles y Tipos) de pruebas

<html>
<body>
<!--StartFragment--><a class="CID5a44f3ff-47a1-40a1-8e87-7e9f98ada41d" data-sessionid="733bd306-d151-e5d5-339b-e7b0e4ca7897" data-shapeids="7" data-slideid="" style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"> </a><div style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Nivel​ | Tipo​ | Técnica​ | Objetivos​
-- | -- | -- | --
Unidad​ | Pruebas estáticas.​ | Análisis estático de código con por lo menos dos analizadores (automatizado).​ | OBJ-2 y OBJ-4​
Integración​ | Pruebas funcionales de caja negra basadas en escenarios (positivos y negativos).​ | API de automatización, usando un framework como Cypress con mocks o stubs.​ | OBJ-1 y OBJ-4​
Sistema​ | End-to-End (funcionales de caja negra basadas en escenarios)​De reconocimiento​Validación de datos (basadas en experiencia y frontera).​ | Para las pruebas End-to-End se usará API de automatización.​Para las pruebas de reconocimiento se usarán librerías para pruebas aleatorias y sistemáticas.​Para la generación de datos se usarán estrategias a-priori, pseudo-aleatoria y aleatoria.​ | OBJ-1, ​OBJ-2 y OBJ-4​
Aceptación​ | Pruebas exploratorias y pruebas de regresión visual ​ | Las pruebas exploratorias se realizarán de forma manual.  Las pruebas de regresión usarán API de automatización. ​ | OBJ-1 y OBJ-3​

</div><!--EndFragment-->
</body>
</html>

## Distribución de esfuerzo

La distribución del esfuerzo que se desea lograr es similar a la de trofeo "Testing Trophy" (Dodds, s.f.), pero con algunos elementos de cono de helado: tiene una base de análisis estático, luego pruebas de integración y de sistema automatizadas y, por último, un conjunto de pruebas de aceptación (manuales y automatizadas).  

![image](https://github.com/tpambor/MISW4103-Final/assets/26026771/058f09b8-fd3d-4fc5-b9d0-4ee542c8a5f3)

Se busca aprovechar la experiencia que tienen los ingenieros, para poder consolidar una base de pruebas automatizadas que sea de gran utilidad para la empresa y le permita ahorrar esfuerzos en las pruebas cuando se realicen cambios o nuevas versiones del programa. Se contempla el desarrollo de pruebas de reconocimiento, de extremo a extremo, pruebas de validación de datos (robustez, frontera) y pruebas de regresión visual. Esto se complementa con análisis estático de código, para verificar la calidad del código (buscando facilitar el mantenimiento) y para identificar posibles vulnerabilidades. En el nivel de aceptación se consideran unas pruebas manuales, principalmente pruebas exploratorias, para ir complementado el inventario de pruebas (que se puede usar luego en las automatizadas) y también contemplar aspectos de usabilidad.

<html>
<body>
<!--StartFragment-->

Semana | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 | Servidor AWS  r6g.xlarge | Servidor AWS  a1.2xlarge
-- | -- | -- | -- | -- | -- | --
Uno | Definir estrategia pruebas y realizar pruebas exploratorias para complementar inventario de pruebas. | Definir estrategia pruebas y realizar pruebas de frontera para complementar inventario de pruebas. | Configurar entorno de pruebas (repositorio consolidado, ajustes en herramientas, seguimiento issues). | Configurar los analizadores estáticos, ejecutarlos y analizar los resultados. |   | Configurar y realizar análisis estático (8 horas).
Dos | Configurar, ejecutar y analizar resultados pruebas de reconocimiento aleatorias con monkey-cypress. | Configurar, ejecutar y analizar resultados pruebas de reconocimiento aleatorias con monkey-cypress. | Configurar, ejecutar y analizar resultados pruebas de reconocimiento sistemáticas con RIPuppet | Configurar, ejecutar y analizar resultados pruebas de reconocimiento sistemáticas con RIPuppet | Correr pruebas de reconocimiento (120 horas) |  
Tres | Escribir y ejecutar pruebas de integración en Cypress (módulos del administrador). | Escribir y ejecutar pruebas de integración en Cypress (módulos del publicador). | Diseñar pruebas de integración y configurar los mocks y stubs. | Diseñar pruebas de integración y configurar los mocks y stubs. |   | Correr pruebas de integración (32 horas)
Cuatro | Diseñar y desarrollar pruebas e2e usando Cypress (módulos del publicador). | Diseñar y desarrollar pruebas e2e usando Cypress (módulos del publicador). | Diseñar y desarrollar pruebas e2e usando Kraken (módulos del publicador). | Diseñar y desarrollar pruebas e2e usando Kraken (módulos del publicador). | Correr pruebas e2e (32 horas) |  
Cinco | Diseñar y desarrollar pruebas e2e usando Cypress (módulos del administrador). | Diseñar y desarrollar pruebas e2e usando Cypress (módulos del administrador). | Diseñar y desarrollar pruebas e2e usando Kraken (módulos del administrador). | Diseñar y desarrollar pruebas e2e usando Kraken (módulos del administrador). | Correr pruebas e2e (32 horas) |  
Seis | Configurar API para generación de datos pseudo-aleatorios en Mockaroo y  ajustar pruebas en Cypress para el uso de este API. | Ajustar pruebas en Cypress para usar datos aleatorios con faker.js | Ajustar pruebas en Kraken para usar datos aleatorios con faker.js | Ajustar pruebas en Kraken para usar datos a-priori (scenario outline). | Correr pruebas de validación de datos (80 horas) |  
Siete | Ajustar pruebas para tomar screenshots en Cypress. | Elaborar script para realizar reporte de pruebas de regresión visual con ResembleJS. | Ajustar configuración del entorno de pruebas para diferentes navegadores y versiones de Ghost. Configurar GitHub actions. | Ajustar pruebas para tomar screenshots en Kraken. | Correr pruebas de regresión visual (120 horas) |  
Ocho | Realizar pruebas extra, elaborar informe final. | Realizar pruebas extra, elaborar informe final. | Realizar pruebas extra, elaborar informe final. | Realizar pruebas extra, elaborar informe final. | Correr pruebas extra (16 horas) |  

<!--EndFragment-->
</body>
</html>

El diagrama de Gantt se puede observar en: [Diagrama-Gantt](https://github.com/tpambor/MISW4103-Final/blob/main/Estrategia/diagramaGantt.pdf)

