# Descripción

<div class=text-justify>
Wikipedia es una enciclopedia libre, políglota y editada de manera colaborativa. Es administrada por la Fundación Wikimedia, una organización sin ánimo de lucro cuya financiación está basada en donaciones. Sus más de 50 millones de artículos en 300 idiomas han sido redactados en conjunto por voluntarios de todo el mundo,5​ lo que suma más de 2000 millones de ediciones, y permite que cualquier persona pueda sumarse al proyecto6​ para editarlos, a menos que la página se encuentre protegida contra vandalismos para evitar problemas y/o trifulcas. Actualmente cuentan con una aplicación móvil con versiones para Android y iOS.
</div>

## Arquitectura

La aplicación está escrita en Swift siguiendo el estilo de arquitectura MVC impuesto por Apple, este modelo cuenta con tres capas: Una capa de objetos/datos que permite controlar las interacciones con la base de datos (es decir, los modelos), otra capa para controlar los datos y sincronizar la interacción entre la vista y el modelo (los controladores) y, finalmente, se cuenta con la capa de diseño que es la interfaz con la que los usuarios realizan las interacciones (la vista). La aplicación funciona como cliente que interactúa con el contenido de Wikipedia a través de una [API de MediaWiki](https://www.mediawiki.org/wiki/API:Main_page). El código es Open Source y puede descargarse para contribuir con las funcionalidades actuales de la aplicación. 

![Arquitectura de la aplicación](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Art/model_view_controller_2x.png)

# Contexto de ejecución del proceso de pruebas

## Horas persona

La dedicación de horas por persona para esta aplicación esta distribuida cómo indica la siguiente tabla. 

|      Persona      | Horas |
|:-----------------:|:-----:|
| Cristian Martinez |   4H  |
|  Miller Trujillo  |   4H  |
|       Total       |   8H  |

## Horas máquina

Ahora bien, el equipo cuenta con tan solo 2 máquinas, donde se espera que cada máquina trabaje el doble de las horas de la persona.

|        Máquina       | Horas |
|:--------------------:|:-----:|
| Pc Cristian Martinez |   8H  |
|  Pc Miller Trujillo  |   8H  |
|         Total        |  16H  |

## Infraestructura disponible

|        Máquina       |    Marcar   | Procesador | RAM  | Almacenamiento |
|:--------------------:|:-----------:|------------|------|----------------|
| Pc Cristian Martinez | Macbook Pro |     i5     | 12GB |       1TB      |
|  Pc Miller Trujillo  | Macbook Pro |     i7     | 16GB |      256GB     |

El equipo cuenta solo con 2 máquinas Apple donde se correrán las pruebas de la aplicación.

## Herramientas a usar

- Pruebas de unidad ya escritas en los repositorios
- [XCTest](https://developer.apple.com/documentation/xctest)

## Dinero disponible

Sin presupuesto.

# Objetivos del proceso de pruebas

- Probar aspectos funcionales de la aplicación. 
- Encontrar defectos sobre la aplicación bajo pruebas.
- Realizar pruebas exploratorias.

# Funcionalidades a probar

- Buscar y seleccionar un artículo
- Realizar login
- Crear una cuenta
- Cambiar idioma de la aplicación
- Cambiar idioma del artículo
- Esconder una tarjeta
- Guardar artículo
- Editar artículo
- Borrar historial
- Guardar un lugar
- Ir al artículo de un lugar

## Diagrama de flujo de la aplicación

![Diagrama de flujo](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/diagramas-wikipedia-ios/diagrama-interaccion-wikipedia-ios.svg)

# Tipos y niveles de pruebas a realizar

- Pruebas unitarias
    - Unidad
- Pruebas E2E
    - Sistema
    - Aceptación