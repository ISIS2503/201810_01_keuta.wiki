Welcome to the 201810_01_keuta wiki!


**Bitácora 16 de Feb. de 2018**
 
Idea 1:
¿Cuál es la idea?
Tener un censo para identificar las horas en las que las personas salen del conjunto en forma masiva, y en caso de que en el barrio se considere zona roja informarle a la policía (con la autorización del cliente) para que realice una ronda por la zona para garantizar la seguridad de los residentes.
¿Cómo las extensiones impactan los casos de uso?
Esta idea afecta los casos de uso del administrador debido a que es necesario manejar la información adquirida.


**Bitácora 23 de Feb. de 2018**

Se definen los mensajes enviados por los dispositivos para que sean de la forma "dd_MM_YYYY_hh:mm:ss_idDispositivo_<msj>".
El procesamiento de los errores se hará en el dispositivo dada su capacidad de computo actual y la necesidad de tener reacciones en el menor tiempo posible de las entidades físicas. 
Los tópicos van a ser de la forma "idConjunto/tipo/#residencia/dispositivo" en dónde los tipos son: "Normal", "Sospechoso", "Nopermitida" y "PuertaAbierta". 


**Bitácora 6 de Abr. de 2018**

Se modifican los mensajes enviados por los dispositivos para que sean de la forma "remitente;destinatario;Asunto;<cuerpo del mensaje>". Debido a que los mensajes tienen como motivo dar a conocer la existencia de una alerta debido a un evento anormal en la cerradura, el asunto del mensaje se define genericamente como alerta de cerradura, de modo que la forma será:
"remitente;destinatario;'Alerta de cerradura';<cuerpo del mensaje>". 
Por otra parte, los tópicos serán ahora de la forma "prioridad/idconjunto/#residencia/dispositivo" en dónde las prioridades tomarán los posibles valores: "alta", "media", "baja".
Prioridad baja: La batería baja
Prioridad media: Puerta abierta
Prioridad alta: Clave errada (indica un intento de acceso erroneo)

Un ejemplo de un tópico es el siguiente: alta/conjunto1/1/c1
el dispositivo c1 (c ya que es una cerradura) que pertenece a la vivienda 1 del conjunto1
