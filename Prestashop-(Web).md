# Descripción

<div class=text-justify>

PrestaShop es un e-commerce Open source, que provee muchas funcionalidades para la creación de una tienda online. Está escrito en PHP y es altamente personalizable, soporta muchos servicios de pago, está traducido en muchos lenguajes y su diseño es responsivo.

</div>

## Arquitectura

<div class=text-justify>

La arquitectura de la aplicación cuenta con dos contenedores, uno de estos es un servidor web que ejecuta PHP 5.6+ y el otro almacena la base de datos de MySQL 5.0+. Prestashop utiliza el mismo principio del estilo de arquitectura MVC, donde cuenta con tres capas. Una capa de objetos/datos que permite controlar las interacciones con la base de datos (es decir, los modelos), otra capa para controlar los datos y sincronizar la interacción entre la vista y el modelo (los controladores) y, finalmente, se cuenta con la capa de diseño que es la interfaz con la que los usuarios realizan las interacciones (la vista).

</div>


<div style="text-align:center">
<img src="https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/imagesBitacora/arq_prestashop.png" alt="Arquitectura de Prestashop"/>
</div>


# Contexto de ejecución del proceso de pruebas

## Horas persona

La dedicación de horas por persona para esta aplicación esta distribuida cómo indica la siguiente tabla. 

|      Persona      | Horas |
|:-----------------:|:-----:|
| Cristian Martinez |   2H  |
|    Michel López   |   2H  |
|  Miller Trujillo  |   2H  |
|    Steven Erira   |   2H  |
|       Total       |   8H  |

## Horas máquina

Ahora bien, el equipo cuenta con tan solo cuatro máquinas, donde se espera que cada máquina trabaje el doble de las horas de la persona.

|        Máquina       | Horas |
|:--------------------:|:-----:|
| Pc Cristian Martinez |   4H  |
|    Pc Michel López   |   4H  |
|  Pc Miller Trujillo  |   4H  |
|    Pc Steven Erira   |   4H  |
|         Total        |  16H  |

## Infraestructura disponible

|        Máquina       |    Marcar   | Procesador | RAM  | Almacenamiento |
|:--------------------:|:-----------:|------------|------|----------------|
| Pc Cristian Martinez | Macbook Pro |     i5     | 12GB |       1TB      |
|    Pc Michel López   |     Asus    |     i5     |  6GB |      700GB     |
|  Pc Miller Trujillo  | Macbook Pro |     i7     | 16GB |      256GB     |
|    Pc Steven Erira   |     Asus    |     i7     |  8GB |       1TB      |

## Herramientas a usar

- Cypress
- Google Lighthouse
- JMeter
- Pruebas de unidad ya escritas en los repositorios

## Dinero disponible

Sin presupuesto.

# Objetivos del proceso de pruebas

- Probar aspectos funcionales de la aplicación.
- Probar aspectos no funcionales de la aplicación. 
- Encontrar defectos sobre la aplicación bajo pruebas.
- Realizar pruebas exploratorias.

# Funcionalidades a probar

- Agregar un producto
- Buscar un producto
- Agregar un producto al carrito

## Diagrama de flujo de la aplicación

![Diagrama de flujo de la aplicación](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/imagesBitacora/MapaPrestashop.png)

# Tipos y niveles de pruebas a realizar

- Pruebas unitarias
    - Unidad
- Pruebas E2E
    - Sistema
    - Aceptación
- Pruebas de carga
    - Sistema
    - Aceptación
- 
