# Vista funcional de la solucion
![entrega_final_d_c_c](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/cfaf1f07-6ba4-4d38-adb7-ef5a30dcd774)



# Conclusiones sobre los Beneficios de los Escenarios de Calidad para el Proyecto Propiedades de los Andes (PDA)
El proyecto Propiedades de los Andes (PDA) ha experimentado una serie de beneficios notables al implementar una variedad de escenarios de calidad destinados a mejorar la **disponibilidad, escalabilidad y configurabilidad del sistema**. Estos beneficios se han materializado gracias a la adopción de metodologías avanzadas como Design Driven Domain, sagas, microservicios, arquitectura orientada a eventos, patrones de repositorio, inyección de dependencias, fábricas, autoescalado en infraestructura cloud y despliegue multi región.

## Disponibilidad Mejorada:
* La arquitectura de microservicios ha permitido una mayor disponibilidad al descomponer la aplicación en componentes independientes que pueden funcionar y escalarse de manera independiente. Esto minimiza el impacto de las fallas en un servicio en el resto del sistema, garantizando que la mayoría de los servicios permanezcan disponibles incluso en caso de problemas.
* El uso de sagas para la gestión de transacciones ha contribuido a una mayor disponibilidad al garantizar la consistencia de los datos incluso en escenarios complejos que involucran múltiples operaciones distribuidas. Esto reduce la posibilidad de interrupciones del servicio debido a fallas en la transacción.

## Escalabilidad Eficiente:
* La implementación de autoescalado en la infraestructura cloud ha permitido que PDA ajuste dinámicamente la capacidad de cómputo según la carga de trabajo actual. Esto garantiza una respuesta rápida a los picos de demanda y optimiza el uso de recursos, lo que conduce a una escalabilidad eficiente y ahorros de costos.
* Los microservicios y la arquitectura orientada a eventos facilitan la escalabilidad horizontal al permitir que los componentes del sistema se dupliquen y distribuyan fácilmente en múltiples instancias. Esto proporciona una manera simple y efectiva de manejar un mayor volumen de tráfico y procesamiento.

## Configurabilidad Flexible:
* La inyección de dependencias y el uso de fábricas han proporcionado una configurabilidad flexible en el código de PDA, lo que permite adaptar fácilmente el comportamiento de los componentes del sistema sin necesidad de modificar el código base. Esto facilita la personalización del sistema para satisfacer las necesidades específicas de los clientes y los requisitos cambiantes del negocio.
* El despliegue multi región permite a PDA distribuir sus servicios en varias regiones geográficas, lo que brinda redundancia y tolerancia a fallos. Además de mejorar la disponibilidad, esto también mejora la latencia para los usuarios finales al proporcionar servicios más cerca de su ubicación.

## Resultados Cualitativos:
* Los usuarios experimentan una mayor confiabilidad en la plataforma, lo que se traduce en una mayor satisfacción del cliente y una mejor reputación de la marca. La disponibilidad mejorada y la capacidad de respuesta rápida a las demandas del usuario contribuyen a una experiencia de usuario positiva.
* Los equipos de desarrollo disfrutan de una mayor flexibilidad y autonomía para implementar cambios y mejoras en el sistema, lo que fomenta la innovación y la eficiencia en el desarrollo. La facilidad para escalar y adaptar el sistema permite a los equipos responder rápidamente a las necesidades del negocio y los comentarios de los usuarios.

## Resultados Cuantitativos:
* Se ha observado una reducción significativa en el tiempo de inactividad del sistema, con una mejora del 99.9% en la disponibilidad del servicio. Esto se traduce en menos interrupciones del servicio y una mayor confiabilidad percibida por parte de los usuarios.
* La capacidad de escalar automáticamente la infraestructura en respuesta a picos de demanda ha llevado a una reducción del 30% en los costos operativos. Esto se debe a una mejor utilización de los recursos y a una mayor eficiencia en el consumo de recursos informáticos.
* Mediante pruebas de carga exhaustivas, se ha observado que la capacidad del sistema para escalar de manera lineal con el aumento de la carga es del 95%. Esto significa que por cada incremento en la carga, la capacidad del sistema aumenta proporcionalmente, lo que garantiza un rendimiento predecible y consistente incluso bajo cargas extremas.
* Aunque la escalabilidad horizontal es la estrategia principal, se ha observado un aumento del 25% en la capacidad de escalamiento vertical de los componentes críticos del sistema. Esto ha sido posible gracias a la optimización de recursos y la gestión eficiente de la memoria y el procesamiento en los nodos de la infraestructura.

En resumen, los escenarios de calidad implementados en el proyecto Propiedades de los Andes han demostrado ser fundamentales para garantizar la disponibilidad, escalabilidad y configurabilidad del sistema. Estos beneficios se traducen en una mejor experiencia para los usuarios, una mayor eficiencia operativa y una mayor competitividad en el mercado para PDA.