El siguiente diagrama de Casos de Uso, ilustra las principales funcionalidades implementadas por la aplicación:

1) Registrar clientes o abonados de facturación
2) Registrar Estratos de Facturación
3) Generar Factura de Venta de Servicios Públicos
4) Caso de Uso No. 4: Generar reporte de facturación mensual de clientes
5) Reportar de forma interoperable la facturación mensual a otras Entidades de Servicios Públicos (Servicio Web)

El objetivo de estos casos de uso es darle la funcionalidad total a la aplicación la cual es permitir ejecutar las tareas principales del modelo de negocio las cuales son las que cada caso de uso indica en su nombre, permitir el registro de clientes o abonados de facturación, registrar estratos de facturación, generar facturas de ventas de servicios públicos y reportes mensuales de estas junto con el reporte de las mismas a otras entidades prestadoras de servicios públicos.

ACTORES 

Para todos los casos de uso tenemos un actor común el cual es un usuario que sera el que la empresa decida poner a cargo de cada proceso de negocio, a excepción del ultimo caso de uso el cual tiene otro actor relacionado el cual se establece por la necesidad de otras entidades de servicios públicos de consultar reportes mensuales.

PRECONDICIONES y POSTCONDICIONES

En los casos de uso 1 y 2 tenemos como precondición el ingreso de los datos para el registro de información de cada caso de uso por parte del usuario. Postcondición el usuario ha ingresado la información correctamente.
  
En el caso de uso numero 3 tenemos como precondición que los casos de uso numero 1 y 2 de hayan completado de forma correcta para poder contar con los datos necesarios para generar la factura de venta de los servicios públicos. Como postcondición las facturas de han generado correctamente

En el caso de uso numero 4 tenemos como precondición que el caso numero 3 haya generado su proceso correctamente ya que en base a este se generara el reporte mensual. Postcondición reporte generado correctamente.

En el caso de uso numero 5 tenemos como precondicion que el caso de uso numero 4 se haya completado su condición final que es la de mostrar reportes mensuales, para generar como postcondición permitir la consulta por medio del servicio WEB, reportes mostrados con satisfacción. 

FLUJO BÁSICO DE EVENTOS

El flujo básico de eventos es el presentado por el orden de los casos de uso y el mostrado por medio de las pre y post condiciones primero de deben aplicar los casos de uso uno y dos cuando se generen ambas postcondiciones, se permitirá la ejecución del caso de uso número 3 cuando y con su postcondicion completada, se podrán aplicar los casos de uso 4 y 5 respectivamente. 

![Diagrama de casos de uso](<a href="https://ibb.co/hsUq7m"><img src="https://preview.ibb.co/bTPOSm/Use_Cases.jpg" alt="Use_Cases" border="0"></a>)
 