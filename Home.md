# MisEnvios


## Alcance

Crear una app que permita a un usuario cliente contactarse con un usuario cadete con el fin de realizar una compra y que esta sea alcanzada al usuario cliente con el cobro de una comision por el servicio.
Se contempla informar, solamente, cual se la comision sugerida para el cadete y queda totalmente fuera del alcance el manejo de dinero dentro de la aplicacion.

## Historias de usuario

* Como cliente crear un pedido compra y entrega indicando: fecha de transaccion, descripcion detallada del producto (precio, foto, lugar donde se compra, etc) y lugar de entrega
* Como cliente puedo cancelar pedidos sin cadete asignado
* Como cliente recibo notificaciones cuando un cadete se ofrece para realizar un pedido mio
* Como cliente puedo ver estadisticas (pedidos finalizados, perdidos) y calificaciones del cadete
* Como cliente acepto o rechazo una propuesta a mi pedido
* Como cliente veo  la geolocalizacion del cadete mientras este esta asignado a mi pedido
* Como cliente puedo listar todos mis pedidos
* Como cliente me comunico con el cadete asignado 
* Como cliente puedo finalizar un pedido una vez pasado el tiempo estimado de llegada + 30min
* Como cliente acepto/rechazo pedidos de extension de tiempo
* Como cliente se me cancela un pedido una vez pasado el tiempo estimado de llegada
* Como cliente finalizo un pedido con el codigo (3 caracteres) que me da el cadete
* Como cliente califico el servicio del cadete una vez marcado como finalizado el pedido
* Como cliente puedo cambiar mi calificacion una vez y solo si es dentro de las 24hs a partir del tiempo estimado de llegada
* Como cliente soy notificado cuando el cadete me notifica

* Como cadete busco pedidos dado: ubicacion de compra y radio de compra.
* Como cadete en una busqueda puedo agregar: ubicacion de destino y radio de destino
* Como cadete puedo ofrecerme a realizar un pedido indicando monto de comision y tiempo estimado de llegada al destino
* Como cadete puedo cancelar un pedido en cualquier momento de este
* Como cadete califico al cliente una vez marcado como finalizado el pedido
* Como cadete puedo cambiar mi calificacion una vez y solo si es dentro de las 24hs a partir del tiempo estimado de llegada
* Como cadete soy notificado cuando el cliente me notifica
* Como cadete puedo ver las estadisticas y calificaciones del cliente
* Como cadete puedo pedir una extension de tiempo estimado de llegada
* Como cadete recibo un codigo de finalizacion del pedido


## MISC

### Estados del pedido

* Iniciado: A la espera de un cadete
* Aceptado: Se le ha asignado un cadete y se encuentra en proceso

* Finalizado: Ambas partes intercambiarion el codigo de finalizacion. Todo ok. //Los dos se califican mutuamente dentro de las 24hs
* Cancelado: El cadete ha decidido cancelar el pedido   //Los dos pueden comentar pero con calificion neutra
* Perdido: El tiempo estimado de llegada ha expirado y el cadete no ha llegado a destino //No se califica nada. Ya el perdido actua como calificion negativa.
