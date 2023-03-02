# Capítulo 6 Capa de enlace de datos
## 6.1 Propósito de la capa de enlace de datos

La capa de enlace de datos es la capa 2 del modelo OSI y se encarga de preparar los datos de red para la red física. Esta capa permite que las capas superiores accedan a los medios y controla cómo los datos se colocan y reciben en los medios. Además, intercambia tramas entre puntos finales a través de los medios de red, recibe datos encapsulados y realiza la detección de errores y rechaza cualquier trama dañada.

La capa de enlace de datos es esencial en redes de equipos, ya que permite que los protocolos de capa de red se conecten con todos los tipos de medios que puedan existir a lo largo de la ruta de envío y se adapten a nuevas tecnologías de red o medio IP.

En los estándares IEEE 802 LAN/MAN, la capa de enlace de datos consta de dos subcapas: Control de enlace lógico (LLC) y Control de acceso a medios (MAC). La subcapa LLC se comunica entre el software de red en las capas superiores y el hardware del dispositivo en las capas inferiores, mientras que la subcapa MAC implementa la interfaz entre el medio físico y la capa LLC.
***

## 6.2 Topologías física y lógica

En este tema se explica la diferencia entre la topología física y la topología lógica de una red. La topología física se refiere a la forma en que los dispositivos de red están conectados físicamente, mientras que la topología lógica se refiere a la forma en que los datos se transfieren a través de la red. La capa de enlace de datos trabaja con la topología lógica para controlar el acceso de datos a los medios. 

En la figura, se muestra un ejemplo de una topología física y una topología lógica de una pequeña red. La topología física muestra la ubicación y conexión de los dispositivos, mientras que la topología lógica muestra la dirección IP y los esquemas de direccionamiento de los dispositivos. La topología lógica es importante para determinar el tipo de trama de red y el control de acceso a los medios que se utilizará.

En las redes de acceso basadas en controversias, como las LAN inalámbricas y las LAN Ethernet de topología de bus y con un hub, los dispositivos deben gestionar cuándo pueden enviar y qué sucede cuando múltiples dispositivos envían al mismo tiempo. Estas redes funcionan en modo semidúplex, lo que significa que solo un dispositivo puede enviar o recibir a la vez. Si dos dispositivos transmiten al mismo tiempo, se produce una colisión, que es detectada por la NIC a través del proceso de detección de colisiones (CD) de CSMA/CD.

Por otro lado, las redes inalámbricas utilizan el acceso múltiple / detección de colisión de detección de portadora (CSMA/CA), que utiliza técnicas adicionales para evitar colisiones, ya que no siempre son detectables en entornos inalámbricos. Cada dispositivo que transmite incluye la duración que necesita para la transmisión, lo que permite que otros dispositivos inalámbricos sepan durante cuánto tiempo el medio no estará disponible.

Las redes LAN Ethernet con switches no utilizan sistemas por contención porque el switch y la NIC de host operan en modo dúplex completo, lo que permite que los dispositivos envíen y reciban al mismo tiempo y mejora el rendimiento de la red.
***

## 6.3 Trama de enlace de datos

El texto describe la trama de vínculo de datos y su movimiento a través de una red. La capa de enlace de datos prepara los datos encapsulados para el transporte a través de los medios locales encapsulándolos con un encabezado y un trailer para crear una trama. Todos los protocolos de capa de enlace de datos encapsulan los datos dentro del campo de datos de la trama, pero la estructura de la trama y los campos contenidos en el encabezado y tráiler varían según el protocolo. 

La trama tiene tres partes básicas: encabezado, datos y tráiler. La detección de errores se utiliza para determinar si la trama llegó sin errores. Los campos de la trama incluyen indicadores de arranque y detención de trama, direccionamiento, tipo, control, datos y detección de errores. El FCS proporciona un método para que el nodo receptor determine si la trama se recibió sin errores.
***


