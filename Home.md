Welcome to the 201810_01_keuta wiki!


Bitácora 16 de Feb. de 18
 

Idea 1:
¿Cuál es la idea?
Tener un censo para identificar las horas en las que las personas salen del conjunto en forma masiva, y en caso de que en el barrio se considere zona roja informarle a la policía (con la autorización del cliente) para que realice una ronda por la zona para garantizar la seguridad de los residentes.
¿Cómo las extensiones impactan los casos de uso?
Esta idea afecta los casos de uso del administrador debido a que es necesario manejar la información adquirida.

Bitácora 23 de Feb. de 18

Se definen los mensajes enviados por los dispositivos para que sean de la forma "dd_MM_YYYY_hh:mm:ss_idDispositivo_<msj>".
El procesamiento de los errores se hará en el dispositivo dada su capacidad de computo actual y la necesidad de tener reacciones en el menor tiempo posible de las entidades físicas. 
Los tópicos van a ser de la forma "idConjunto/tipo/#residencia/dispositivo" en dónde los tipos son: "Normal", "Sospechoso", "Nopermitida" y "PuertaAbierta". 