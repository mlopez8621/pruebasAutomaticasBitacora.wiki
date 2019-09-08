# Arquitectura ajustada para el MS3

## Descripción

El patrón pipeline propuesto en el micro-sprint pasado generaba dependencias innecesarias sobre las pruebas, llevando a que pudiesen ocurrir tiempos muertos en las pruebas, pues obligaba que las primeras fases (pruebas unitarias) fuesen correctas para poder seguir adelante. Por tanto, decidimos optar un estilo de arquitectura micro-servicios que permita que las pruebas se ejecuten de manera independiente. Además, agregamos una cola de mensajes para poder recibir y administrar peticiones de manera asíncrona. De igual manera, teniendo en cuenta la necesidad de almacenar y visualizar los resultados de las pruebas ejecutadas decidimos agregar una base de datos y un tablero de control.

### Diagrama de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/arquitectura-ms5.png.png)

## Despliegue

### Diagrama de despliegue

![Diagrama de despliegue](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/despliegue.png)