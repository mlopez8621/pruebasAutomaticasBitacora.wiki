# Descripción

<div class=text-justify>

K-9 Mail es un cliente de correo electrónico de código abierto centrado en facilitar la tarea de analizar grandes volúmenes de correo electrónico.

El cliente de correo electrónico convencional de Google para Android siempre se ha sentido como un ciudadano de segunda clase en comparación con la aplicación GMail de la compañía. Tiene una interfaz de usuario muy limitada, carece de funciones básicas como soporte para mover mensajes entre carpetas y no es particularmente confiable. Google ha tardado en abordar las debilidades del programa y no parece notar la mayoría de las quejas.

Afortunadamente, hay una buena bifurcación de terceros llamada K-9. No es particularmente bonito, pero es altamente funcional y está bien mantenido. K-9 se basa en el cliente de correo original Android de Google y se distribuye de manera similar bajo la licencia Apache de código abierto, pero tiene un montón de características adicionales.

K-9 admite IMAP IDLE para mensajes push. También le da al usuario un control detallado sobre el comportamiento de recuperación de mensajes push y de sondeo, con varias opciones de configuración que se pueden configurar por cuenta y por carpeta. También le da un poco más de control sobre las notificaciones, incluida la opción de tener un tono de notificación separado para cada cuenta. También puede configurar un rango de "tiempo de silencio" durante el cual no desea ninguna notificación intrusiva.

</div>

![Imagen 1][1]  ![Imagen 2][2]

 [1]: https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail1.png?raw=true
 [2]: https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail2.png?raw=true "scaphandre"

<div style="text-align:center">
<img src="https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail1.png?raw=true" alt="K-9 Mail"/>
</div>
<div style="text-align:center">
<img src="https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail2.png?raw=true" alt="K-9 Mail"/>
</div>

## Arquitectura

<div class=text-justify>


</div>


<div style="text-align:center">
<img src="" alt="K-9 Mail"/>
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
