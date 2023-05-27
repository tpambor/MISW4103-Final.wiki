## Resultados Semana 8

Durante la octava semana de nuestro proyecto, implementamos una estrategia integral para mejorar la calidad y confiabilidad de nuestro sistema. Para ello, se implementaron análisis estáticos y pruebas de frontera utilizando datos pseudoaleatorios generados con la librería Faker.js.

El análisis estático nos ayudó a identificar posibles vulnerabilidades y defectos en el código fuente de nuestra aplicación. Mediante la revisión minuciosa de nuestro código, pudimos detectar y corregir errores potenciales antes de que se manifestaran como problemas reales durante la ejecución.

Por otro lado, las pruebas de frontera nos permitieron evaluar los límites y capacidades de nuestro sistema. Utilizando datos generados pseudoaleatoriamente con Faker.js, pudimos explorar los extremos de nuestros campos y funciones, comprobando cómo nuestro sistema respondía ante valores límite y situaciones inusuales. Esto nos permitió identificar posibles errores de validación, desbordamientos o comportamientos inesperados en nuestro sistema, sin la necesidad de utilizar datos reales sensibles.

Esta estrategia integral nos brindó una visión holística de la calidad de nuestro sistema, ayudándonos a detectar y corregir defectos antes de que llegaran a los usuarios finales. En resumen, esta estrategia de análisis estáticos y pruebas de frontera, respaldada por la generación de datos pseudoaleatorios con Faker.js, nos permitió mejorar la calidad y confiabilidad de nuestro sistema. Continuaremos implementando este enfoque en futuras iteraciones del desarrollo, asegurándonos de brindar a nuestros usuarios una experiencia excepcional y libre de problemas.

En total, se crearon 7 escenarios en Cypress para la edición de perfiles y la creación de etiquetas.

![image](https://github.com/tpambor/MISW4103-Final/assets/1694425/90840b69-a3b5-4243-8c56-0c61b258e9ff)

Durante este proceso, se identificaron y documentaron varios hallazgos significativos relacionados con los límites de los campos de nuestra aplicación. Estos hallazgos fueron registrados como problemas (issues) en nuestro sistema de seguimiento, lo que nos permitirá abordarlos y solucionarlos de manera eficiente en las próximas etapas del desarrollo, se identificaron y reportaron 3 defectos en el sistema, que se registraron como los [Issues](https://github.com/tpambor/MISW4103-Final/issuess) 50, 51 y 52.

El enfoque en la identificación de límites nos permitirá fortalecer nuestro sistema, garantizando que pueda manejar adecuadamente los datos y las operaciones dentro de los rangos previstos. Esto nos ayudará a prevenir posibles errores, comportamientos inesperados y vulnerabilidades de seguridad que podrían afectar la experiencia de nuestros usuarios.

Estos problemas destacaron el límite superior en campos como contraseña, confirmación de contraseña y Tags.

![image](https://github.com/tpambor/MISW4103-Final/assets/1694425/6dccd837-e9c1-4863-8f16-e78151705bcd)

El objetivo principal de estas pruebas fue garantizar que los límites establecidos en dichos campos fueran manejados correctamente por la aplicación, evitando así posibles errores o comportamientos inesperados que podrían afectar la experiencia del usuario.

Como resultado de estas pruebas, el equipo identificó los límites de los campos y los reportó como hallazgos en forma de problemas (issues) en el sistema. Estos problemas serán abordados y resueltos en futuras iteraciones del desarrollo.

El equipo está comprometido en mejorar continuamente el sistema, trabajando en la resolución de estos problemas y en la implementación de mejoras generales. El objetivo final es brindar a los usuarios una experiencia confiable y sólida al interactuar con la aplicación, asegurándose de que los límites en los campos estén adecuadamente gestionados y proporcionando una plataforma segura y eficiente.

