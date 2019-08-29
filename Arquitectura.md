# Arquitectura propuesta en el MS2

# Descripción

Para la arquitectura del proyecto decidimos utilizar un patrón de pipeline, donde cada componente se hará responsable de efectuar algún tipo de prueba, siguiendo lo recomendado por la [pirámide de pruebas de Alister Scott](https://watirmelon.blog/testing-pyramids/). Por tanto, los pipelines siempre iniciarán con las pruebas unitarias.

### Diagrama de componentes

![Diagrama de componentes](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/miso4208-architecture.png)

## Despliegue

En cuanto al despliegue, se decidió utilizar un cluster de servidores de automatización. En este caso, Jenkins, que permitan ejecutar los diferentes pipelines. Además, se considero pertinente utilizar un balanceador de carga que utilice la técnica [Least Connection](https://kemptechnologies.com/load-balancer/load-balancing-algorithms-techniques/) para poder mejorar el rendimiento del cluster. Además, al utilizar un cluster, se favorece la Escalabilidad e incluso se podría agregar redundancia pasiva para el balanceador de carga en pro de mejorar la disponibilidad del servicio. Sin embargo, no se considera que sea un atributo de calidad crítico en este caso.

### Diagrama de despliegue

![Diagrama de despliegue](https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/arquitectura/miso4208-despliegue.png)

# Arquitectura MS3

# Descripción

### Diagrama de componentes

## Despliegue

### Diagrama de despliegue
