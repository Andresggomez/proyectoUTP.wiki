# Descripción de los servicios de almacenamiento de Azure

## Introducción

En este módulo, se le presentarán los servicios de Azure Storage. Obtendrá información sobre la cuenta de Azure Storage y cómo se relaciona con los distintos servicios de almacenamiento que hay disponibles. También descubrirá los niveles de almacenamiento de blobs, las opciones de redundancia de datos y las formas de mover datos o incluso infraestructuras completas a Azure.

Objetivos de aprendizaje
Después de completar este módulo, podrá:

 - Comparación de los servicios de almacenamiento de Azure.
 - Describir los niveles de almacenamiento.
 - Describir las opciones de redundancia.
 - Describir las opciones de la cuenta de almacenamiento y los tipos de almacenamiento.
 - Identificar opciones para mover archivos, incluidos AzCopy, Explorador de Azure Storage y Azure File Sync.
 - Descripción de las opciones de migración, incluidas Azure Migrate y Azure Data Box

***

## Unidad 2

Azure Storage es un servicio de almacenamiento de objetos que ofrece un espacio de nombres único para los datos de Azure Storage que son seguros, de alta disponibilidad, duraderos y escalables de forma masiva. Al crear una cuenta de almacenamiento, se debe seleccionar el tipo de cuenta que determina los servicios de almacenamiento y las opciones de redundancia que afectan a los casos de uso. Se ofrecen seis opciones de redundancia, como LRS, GRS, RA-GRS, ZRS, GZRS y RA-GZRS.

Además, cada cuenta de almacenamiento tiene un nombre de cuenta único en Azure que combina con el punto de conexión del servicio de Azure Storage para formar los puntos de conexión de la cuenta de almacenamiento. Los nombres de las cuentas de almacenamiento deben tener entre 3 y 24 caracteres y solo pueden incluir números y letras en minúscula. El nombre de la cuenta debe ser único dentro de Azure para permitir un espacio de nombres único y accesible en Azure.

***

## Unidad 3

Azure Storage ofrece varias opciones de redundancia para proteger los datos de los usuarios de errores y desastres. La redundancia garantiza que la cuenta de almacenamiento cumpla sus objetivos de disponibilidad y durabilidad. Al elegir una opción de redundancia, se debe buscar un equilibrio entre bajo costo y alta disponibilidad, y se deben considerar factores como la replicación de datos en la región primaria, la protección frente a desastres regionales y el acceso a los datos replicados en la región secundaria.

En la región primaria, el almacenamiento con redundancia local (LRS) replica los datos tres veces dentro de un único centro de datos, mientras que el almacenamiento con redundancia de zona (ZRS) replica los datos en tres zonas de disponibilidad. ZRS es más adecuado para escenarios que requieren alta disponibilidad.

En una región secundaria, se puede optar por copiar los datos de la cuenta de almacenamiento en una región secundaria que esté a cientos de kilómetros de distancia de la región primaria. Azure Storage ofrece dos opciones para copiar los datos en una región secundaria: almacenamiento con redundancia geográfica (GRS) y almacenamiento con redundancia de zona geográfica (GZRS).

***

## Unidad 4

Azure Storage ofrece opciones de redundancia para garantizar que los datos estén protegidos de eventos imprevistos y planeados. Algunos factores a considerar al elegir una opción de redundancia son la replicación de datos en la región primaria, la protección frente a desastres regionales y la necesidad de acceso de lectura a los datos replicados en la región secundaria.

En la región primaria, los datos se replican tres veces y se ofrecen dos opciones: almacenamiento con redundancia local (LRS) y almacenamiento con redundancia de zona (ZRS). LRS replica los datos tres veces dentro de un único centro de datos en la región primaria, mientras que ZRS replica los datos en tres zonas de disponibilidad de Azure en la región primaria, lo que proporciona mayor durabilidad y alta disponibilidad.

En el caso de las aplicaciones que requieren alta durabilidad, se puede optar por copiar los datos en una región secundaria que esté a cientos de kilómetros de distancia de la región primaria. Azure Storage ofrece dos opciones para copiar los datos en una región secundaria: almacenamiento con redundancia geográfica (GRS) y almacenamiento con redundancia de zona geográfica (GZRS). GRS es similar a LRS en dos regiones, y GZRS es similar a ZRS en la región primaria y LRS en la región secundaria.

***

## Unidad 5

Azure Storage es una plataforma de servicios de almacenamiento en la nube que ofrece varias opciones para almacenar y administrar diferentes tipos de datos. Entre los servicios disponibles se encuentran Azure Blobs, Azure Files, Azure Queues y Azure Disks. 

Azure Blobs es una solución de almacenamiento de objetos para la nube, no estructurada y escalable que puede almacenar grandes cantidades de datos como datos de texto o binarios, lo que la hace muy conveniente para la visualización de imágenes, el almacenamiento de archivos, el streaming de audio y vídeo, el almacenamiento de datos para copias de seguridad y restauración, recuperación ante desastres y archivado, y para el almacenamiento de datos para análisis en local o en un servicio hospedado de Azure. 

Los datos almacenados en la nube pueden crecer a un ritmo exponencial, por lo que resulta útil organizarlos en función de atributos como la frecuencia de acceso y el período de retención planeada. 

Azure Storage ofrece diferentes niveles de acceso para el almacenamiento de blobs que ayudan a equilibrar los costos de almacenamiento con las necesidades de acceso. Además, los servicios de Azure Storage son duraderos, altamente disponibles, seguros, escalables, administrados y accesibles desde cualquier parte del mundo. 

Se puede acceder a los objetos de Blob Storage desde cualquier lugar del mundo a través de HTTP o HTTPS y existen diferentes bibliotecas cliente disponibles para varios lenguajes.

***

## Unidad 6

### Ejercicio: Creación de un blob de almacenamiento


Para crear un blob de almacenamiento en Azure, sigue estos pasos:

1. Inicia sesión en tu cuenta de Azure Portal (portal.azure.com).
2. Selecciona "Almacenamiento" en el menú de la izquierda.
3. Selecciona la cuenta de almacenamiento que deseas utilizar o crea una nueva.
4. Haz clic en "Contenedores de Blob" en el menú de la izquierda.
5. Selecciona el contenedor de blob en el que deseas crear un nuevo blob.
6. Haz clic en "Subir" en la parte superior de la pantalla.
7. Selecciona los archivos que deseas cargar en el blob.
8. Haz clic en "Subir" para subir los archivos al contenedor de blob.

***

## Unidad 7

El artículo presenta dos opciones para migrar datos a Azure: Azure Migrate y Azure Data Box.

Azure Migrate es un servicio que ayuda a migrar infraestructuras, aplicaciones y datos desde un entorno local a la nube de Azure. Incluye una plataforma de migración unificada, herramientas integradas y la capacidad de evaluar y migrar la infraestructura local a Azure. Las herramientas de Azure Migrate incluyen Azure Migrate: Discovery and Assessment, Azure Migrate: Server Migration, Data Migration Assistant, Azure Database Migration Service y Web App Migration Assistant.

Azure Data Box es un servicio de migración física que ayuda a transferir grandes cantidades de datos de forma rápida, económica y confiable. La transferencia de datos segura se acelera mediante el envío de un dispositivo de almacenamiento propietario de Data Box que tiene una capacidad de almacenamiento utilizable máxima de 80 terabytes. Data Box se transporta hacia y desde el centro de datos a través de un transportista regional. Data Box es ideal para transferir tamaños de datos con más de 40 TB en escenarios sin conectividad de red limitada y se puede utilizar para migraciones únicas, cargas periódicas y recuperación ante desastres.

***

## Unidad 8

Azure ofrece varias herramientas para mover archivos, incluyendo AzCopy, Explorador de Azure Storage y Azure File Sync. 

AzCopy es una utilidad de línea de comandos que se puede utilizar para copiar, cargar, descargar y sincronizar archivos entre cuentas de almacenamiento de Azure o entre proveedores de nube.

 El Explorador de Azure Storage es una aplicación independiente que proporciona una interfaz gráfica para administrar archivos y blobs en la cuenta de almacenamiento de Azure. 

Azure File Sync permite centralizar los archivos compartidos en Azure Files y mantener la flexibilidad, el rendimiento y la compatibilidad de un servidor de archivos de Windows. Con Azure File Sync, se pueden usar diferentes protocolos para acceder a los datos, tener múltiples cachés en todo el mundo y configurar la nube por niveles para optimizar el acceso a los archivos.

