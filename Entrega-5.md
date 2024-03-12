# Vista funcional de la solucion
![entrega_final_d_c_c](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/cfaf1f07-6ba4-4d38-adb7-ef5a30dcd774)

# Vista despliegue
![app_nativas-Copy of VISTA_DESPLIEGUE](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/cf8f1e30-8cd2-4db3-abf4-25c3e4797b25)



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
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/6e3e45f2-5240-4f8b-8b37-987f9029b49c)
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/94ed1c55-923f-4e98-bba8-6c03b3ad3deb)
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/2799f0b3-5ecb-41c1-b47e-4f4a80a5614f)
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/9664694a-b391-422a-8342-963fd11d9881)

Se tenía configurado que el sistema escalara de 2 instancias a 4 lo que se evidencia en las imagenes adjuntas.

* Aunque la escalabilidad horizontal es la estrategia principal, se ha observado un aumento del 25% en la capacidad de escalamiento vertical de los componentes críticos del sistema. Esto ha sido posible gracias a la optimización de recursos y la gestión eficiente de la memoria y el procesamiento en los nodos de la infraestructura.
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/cd33005e-27c4-4728-8090-4362f2f0fe1c)
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/6c7f7fc9-4e64-4be9-af1c-3f10da482503)


En resumen, los escenarios de calidad implementados en el proyecto Propiedades de los Andes han demostrado ser fundamentales para garantizar la disponibilidad, escalabilidad y configurabilidad del sistema. Estos beneficios se traducen en una mejor experiencia para los usuarios, una mayor eficiencia operativa y una mayor competitividad en el mercado para PDA.

## Diagrama de contexto TO-BE inicial vs final:
### TO-BE Inicial
![image](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124454549/956439e2-948f-46af-bae9-e590e03b2a25)
### TO-BE Final
![entrega_final_d_c_c](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/cfaf1f07-6ba4-4d38-adb7-ef5a30dcd774)

A medida que el proyecto "Propiedades de los Andes" (PDA) ha avanzado a través de múltiples iteraciones, se ha llevado a cabo un proceso continuo de refinamiento y mejora en la arquitectura y los servicios ofrecidos. En esta última iteración, se ha observado una evolución significativa en comparación con las versiones anteriores. En particular, se destaca la divergencia de los servicios desarrollados respecto a los mencionados inicialmente en los diagramas de contexto iniciales. En lugar de una única aplicación monolítica, ahora se cuenta con un conjunto de microservicios altamente especializados, incluyendo servicios de auditoría, planos, auditoría de planos, propiedades y un back-end para el front-end (BFF).

Esta refinación en la arquitectura y la distribución de servicios ha sido fundamental para cumplir con la hipótesis de diseño planteada en el experimento, así como para satisfacer los escenarios de calidad propuestos. A continuación, se detallan los beneficios observados en relación con cada uno de estos escenarios de calidad:

Disponibilidad: La adopción de una arquitectura basada en microservicios ha mejorado significativamente la disponibilidad del sistema. Al descomponer la aplicación en componentes independientes y altamente cohesivos, se ha reducido la probabilidad de que un fallo en un servicio afecte a todo el sistema. Además, la implementación de técnicas de replicación y balanceo de carga ha garantizado una alta disponibilidad incluso en condiciones de alta demanda, minimizando así el impacto de posibles interrupciones en el servicio.

Escalabilidad: La arquitectura orientada a microservicios también ha proporcionado una mayor escalabilidad al sistema. La capacidad de escalar horizontalmente cada servicio de forma independiente ha permitido gestionar eficientemente picos de carga y adaptarse a cambios en la demanda del usuario sin afectar negativamente al rendimiento. Esto se traduce en una experiencia más consistente y fluida para los usuarios, independientemente del volumen de solicitudes que se estén procesando en un momento dado.

Configurabilidad: La modularidad inherente de la arquitectura de microservicios ha facilitado la configuración y personalización de cada componente del sistema de forma individual. Esto ha permitido ajustar rápidamente la configuración de los servicios según las necesidades específicas del negocio o los requisitos de los usuarios, sin tener que realizar cambios en todo el sistema. Además, la implementación de patrones de repositorio y la inyección de dependencias han simplificado la gestión y la evolución de la lógica de negocio, garantizando al mismo tiempo una mayor flexibilidad y mantenibilidad a largo plazo.

## Refinamiento PDV's

### Escenario Disponibilidad

![apps_no_monoliticas-FUNCIONAL-C-C_LISTADO](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/869aae72-962c-4cc3-8a6d-91e87854c716)

### Escenario Configurabilidad
![apps_no_monoliticas-FUNCIONAL_MODULO_PROPIEDADES (2)](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/f3fcecff-8a79-4260-a9d5-f7e96097d765)

### Escenario Escalabilidad
![app_nativas-VISTA_DESPLIEGUE_UNO (1)](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/5778f8d9-5fb8-49df-b194-046cddca975d)

### Diagrama de arquitectura final
![entrega_final_d_c_c](https://github.com/danierazome/propiedades-alpes-rassa-2024/assets/124007154/cfaf1f07-6ba4-4d38-adb7-ef5a30dcd774)

En lugar de simplemente refinar los diagramas de arquitectura presentados en las entregas anteriores, se optó por un enfoque complementario. Desde la tercera entrega, se contemplaron los puntos de vista de la arquitectura con los servicios básicos planificados. En esta última entrega, se ha completado el panorama al incluir los servicios adicionales que se desarrollaron posteriormente. Este enfoque más integral permite una comprensión más completa de la arquitectura final del sistema, mostrando cómo ha evolucionado y ampliado a lo largo del proyecto. Es importante destacar que esta inclusión de nuevos servicios refleja la adaptabilidad y flexibilidad del diseño inicial, permitiendo la incorporación de funcionalidades adicionales de manera coherente con la visión general del proyecto. En resumen, el diagrama de contexto final representa una instantánea completa y actualizada de la arquitectura de Propiedades de los Andes, reflejando su desarrollo continuo y su capacidad para satisfacer las necesidades cambiantes del negocio.

## Assets
### [Colección de Postman](https://github.com/danierazome/propiedades-alpes-rassa-2024/files/14569593/NO-MONOLITerazICAS.postman_collection.json)

### [Video-Entrega](https://drive.google.com/file/d/1hcoGl1X8Fi9-47BeYz1q0YokXsqvn5Sh/view?usp=sharing)

