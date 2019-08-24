# Descripción

PrestaShop es un e-commerce Open source, que provee muchas funcionalidades para la creación de una tienda online. Está escrito en PHP y es altamente personalizable, soporta muchos servicios de pago, está traducido en muchos lenguajes y su diseño es responsivo.

## Arquitectura

La arquitectura de la aplicación cuenta con dos contenedores, uno de estos es un servidor web que ejecuta PHP 5.6+ y el otro almacena la base de datos de MySQL 5.0+. Prestashop utiliza el mismo principio del estilo de arquitectura MVC, donde cuenta con tres capas. Una capa de objetos/datos que permite controlar las interacciones con la base de datos (es decir, los modelos), otra capa para controlar los datos y sincronizar la interacción entre la vista y el modelo (los controladores) y, finalmente, se cuenta con la capa de diseño que es la interfaz con la que los usuarios realizan las interacciones (la vista).

<div style="text-align:center"><img src="https://raw.githubusercontent.com/mlopez8621/pruebasAutomaticasBitacora/master/imagesBitacora/arq_prestashop.png" alt="Arquitectura de Prestashop"/></div>



