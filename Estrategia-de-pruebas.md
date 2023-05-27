**Objetivos**

Esta estrategia tiene en cuenta la disponibilidad de varios ingenieros automatizadores durante ocho semanas, al igual que la posibilidad de usar tiempo de máquina y algunos recursos adicionales (como API para generación de datos), de manera que se puedan realizar varios tipos de pruebas. Los objetivos son: 

* OBJ-1: Mejorar la calidad de la aplicación y la experiencia de usuario al identificar y corregir errores de funcionalidad y usabilidad en los diferentes módulos de Ghost. 

* OBJ-2: Disminuir riesgos de bloqueo de la aplicación por acciones de los usuarios, mediante la verificación de validaciones de datos (con datos generados a-priori y aleatoriamente) y respuesta a eventos aleatorios. 

* OBJ-3: Garantizar la correcta visualización de la aplicación (“cross-browser visual testing”) en los navegadores más usados actualmente: Chrome, Safari, Edge y Firefox, cada uno en la última versión y las tres anteriores (StatCounter, 2023). 

* OBJ-4: Contribuir a la liberación más rápida y con mejor calidad (sin errores de regresión) de nuevas versiones de Ghost mediante el desarrollo de un conjunto de pruebas automatizadas. 

 
Implementamos una estrategia integral que involucró la realización de análisis estáticos y pruebas de frontera. Estas pruebas se llevaron a cabo utilizando datos pseudoaleatorios generados con la ayuda de la librería Faker.js, lo que nos permitió simular escenarios variados y evaluar exhaustivamente el comportamiento de nuestro sistema en diferentes situaciones.

El análisis estático nos ayudó a identificar posibles vulnerabilidades y defectos en el código fuente de nuestra aplicación. Mediante la revisión minuciosa de nuestro código, pudimos detectar y corregir errores potenciales antes de que se manifestaran como problemas reales durante la ejecución.

Por otro lado, las pruebas de frontera nos permitieron evaluar los límites y capacidades de nuestro sistema. Utilizando datos generados pseudoaleatoriamente con Faker.js, pudimos explorar los extremos de nuestros campos y funciones, comprobando cómo nuestro sistema respondía ante valores límite y situaciones inusuales. Esto nos permitió identificar posibles errores de validación, desbordamientos o comportamientos inesperados en nuestro sistema.

Esta estrategia integral nos brindó una visión holística de la calidad de nuestro sistema, ayudándonos a detectar y corregir defectos antes de que llegaran a los usuarios finales. Al utilizar datos pseudoaleatorios generados con Faker.js, pudimos obtener una amplia variedad de casos de prueba sin la necesidad de utilizar datos reales sensibles.

En resumen, esta estrategia integral de análisis estáticos y pruebas de frontera, respaldada por la generación de datos pseudoaleatorios con Faker.js, nos permitió mejorar la calidad y confiabilidad de nuestro sistema. Continuaremos implementando este enfoque en futuras iteraciones del desarrollo, asegurándonos de brindar a nuestros usuarios una experiencia excepcional y libre de problemas.

<html>
<body>
<!--StartFragment-->

Tipo de recurso | Cantidad | Horas dedicadas (semanal por persona) | Experiencia
-- | -- | -- | --
Ingeniero automatizador senior | 4 | 8 | Dos años de experiencia en el sector Experiencia con pruebas exploratorios manuales Experiencia con herramientas de automatización de pruebas: Cypress Kraken Conocimiento de la aplicación y del negocio

<!--EndFragment-->
</body>
</html>

https://uniandes-my.sharepoint.com/:w:/r/personal/l_carrillog_uniandes_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7B1664824A-F068-4A24-8EFF-6739DFD4AF75%7D&file=estrategia-pruebas.docx&action=default&mobileredirect=true 