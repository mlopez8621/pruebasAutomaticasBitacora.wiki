# Arquitectura ajustada para el S2 - MS1

## Descripción

El diagrama de componentes anterior contaba con un API Gateway para todos los componentes de pruebas lo que generaba dudas en el método de envío de mensajes desde la cola a cada uno. Para solucionarlo decidimos que cada componente de pruebas expusiera un servicio a la cola por el cual se suscribiría y recibiría las peticiones de pruebas.

Por otra parte, agregamos un componente con simuladores para web y Android que serán donde finalmente se realice la ejecución de las pruebas. Los resultados de estas pruebas estarán almacenadas en el componente de persistencia y el portal web tendrá acceso para visualizar los resultados.

### Diagrama de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/arquitectura-ms5.png)

## Despliegue

### Diagrama de despliegue

![Diagrama de despliegue](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/despliegue-ms5.png)