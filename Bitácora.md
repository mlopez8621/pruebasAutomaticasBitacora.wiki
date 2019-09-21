# Sprint 1

## Micro Sprint 1

* **[Inicio, 18/08/2019]** 
    - Definir las aplicaciones bajo pruebas.
      - Realizamos un análisis de las aplicaciones propuestas y elegimos 1 aplicación web y 2 aplicaciones móviles:
        - PrestaShop (web)
        - Wikipedia (móvil)
        - K-9 Mail (móvil)
    - Descargar y ejecutar las aplicaciones escogidas y empezar a explorar sus funcionalidades.
      - Para la puesta en marcha de las aplicaciones, fue necesario revisar su documentación y validar las configuraciones 
        necesarias para ejecutarlas. En el caso de PrestaShop se descargaron los contenedores de aplicación y base de 
        datos; posteriormente se ejecutó el proceso de instalación de la herramienta. Para Wikipedia fue necesario clonar 
        el repositorio y ejecutarlo con Xcode usando un simulador para un Iphone XSmax. Finalmente para K-9 Mail se clonó 
        el repositorio con sus librerías y se instaló la aplicación en un Samsung SM-A600GN.

## Micro Sprint 2

* **[Definición, 24/08/2019]** 
    - Identificar la arquitectura de la aplicaciones bajo pruebas.
      - Realizamos una investigación a profundidad de las aplicaciones elegidas en el Micro Sprint 1 para indagar sobre la 
        arquitectura de las mismas; se documentó esta información en la Wiki y definimos estrategias de trabajo dentro del 
        grupo dado que contamos con aplicaciones para iOS y Android. Durante ese proceso identificamos que 2 integrantes 
        cuentan con equipos Apple que pueden encargarse de ejecutar las pruebas necesarias para iOS dadas las 
        restricciones de los mismos.

    - Definir la arquitectura del proyecto.
      - Inicialmente indagamos sobre las fortalezas y conocimientos de los integrantes del grupo para definir que estilo 
        de arquitectura que podemos aplicar para el proyecto y plantear una propuesta inicial. Se propuso un patrón de 
        arquitectura del tipo Pipeline que ejecuta las pruebas teniendo en cuenta la pirámide de pruebas de Alister Scott.
        Adicionalmente se propuso un diagrama de despliegue compuesto por un cluster de servidores de automatización en 
        este caso Jenkins que permite ejecutar los diferentes pipelines, además se propuso un balanceador de carga que 
        permita mejorar el rendimiento de la aplicación.

    - Definir las estrategias de pruebas
      - En las estrategias de pruebas se definieron realizar pruebas unitarias, pruebas E2E y pruebas no funcionales. 
        Analizamos las herramientas de pruebas y se hizo una propuesta inicial con Cypress, Xctest y Expresso para las 
        pruebas E2E y para las pruebas no funcionales Jmeter y Lighthouse.

## Micro Sprint 3

* **[Ajustes, 28/08/2019]** 

    - Cambiar el patrón pipeline escogido en la arquitectura
      - Después de recibir la retroalimentación acerca de la entrega pasada, nos dimos cuenta que efectivamente 
        teníamos un gran problema con nuestra arquitectura. Ya que, al tener un patrón de pipeline, las pruebas 
        generarían dependencia entre ellas para ser ejecutadas y podría llegar a generar tiempos muertos debido a 
        la necesidad de las correcciones de los desarrolladores.

# Sprint 2

## Micro Sprint 1

* **[Inicio, 07/09/2019]** 
    - Ajuste de la arquitectura.
      - Ajuste del diagrama de componentes.
      - Ajuste el diagrama de despliegue.
    - Definición de la tecnología a usar.
      - Back-end : Python
      - Front-end : Angular


## Micro Sprint 2

* Decidimos implementar la cola de mensajes utilizando RabbitMQ

## Micro Sprint 3

* Pensamos utilizar [docker-android](https://github.com/budtmo/docker-android) para poder desplegar emuladores de android y efectuar pruebas sobre estos. Sin embargo, no pudimos hacer uso de esto ya que desplegarlo en máquinas virtuales no fue posible, al parecer por la necesidad de gpu.


