# Describir los componentes arquitectónicos principales de Azure

En este módulo se explican los componentes básicos de la infraestructura de Microsoft Azure. 
Obtendrá información sobre la infraestructura física y cómo se administran los recursos, y tendrá la oportunidad de crear un recurso de Azure.

Objetivos de aprendizaje
Al finalizar este módulo, podrá hacer lo siguiente:

 - Describir las regiones de Azure, los pares de regiones y las regiones soberanas
 - Describir las zonas de disponibilidad
 - Describir los centros de datos de Azure
 - Describir los recursos y grupos de recursos de Azure
 - Describir las suscripciones
 - Describir los grupos de administración
 - Describir la jerarquía de grupos de recursos, suscripciones y grupos de administración

***

## Unidad 2

Azure es un conjunto de servicios en la nube de Microsoft que ofrece la libertad de compilar, administrar e implementar aplicaciones en una red global masiva mediante herramientas y plataformas favoritas. 

Azure ofrece la innovación continua de Microsoft, la capacidad de crear según términos propios, el funcionamiento sin problemas en el entorno híbrido y la confianza en la nube respaldada por un equipo de expertos y cumplimiento proactivo de confianza para las empresas consolidadas, los gobiernos y las nuevas empresas. 

Con más de 100 servicios, Azure permite hacer desde ejecutar las aplicaciones existentes en máquinas virtuales hasta explorar nuevos paradigmas de software, como bots inteligentes y realidad mixta. Los servicios de Azure incluyen inteligencia artificial (IA) y aprendizaje automático (ML), soluciones de almacenamiento y soluciones que no son factibles sin la potencia de la nube.

***

## Unidad 3

Azure requiere una suscripción para crear y utilizar sus servicios. Puede crear una cuenta de Azure para obtener una suscripción y crear recursos de Azure dentro de cada suscripción. 

También puede optar por una cuenta gratuita antes de actualizar a una suscripción que le permita pagar por los servicios de Azure. En los ejercicios de Microsoft Learn se utiliza una tecnología llamada espacio aislado que crea una suscripción temporal para que pueda crear recursos de Azure para la duración del módulo de Learn. 

**El espacio aislado es un método preferido ya que permite crear y probar recursos de Azure sin costo alguno.**

***

## Unidad 4

### Ejercicio: Exploración del espacio aislado de Learn

## Tarea 1: Uso de la CLI de PowerShell
Una vez que se inicie el espacio aislado, la mitad de la pantalla estará en modo de interfaz de línea de comandos (CLI) de PowerShell. Si está familiarizado con PowerShell, puede administrar el entorno de Azure mediante comandos de PowerShell.

Puede saber que está en modo de PowerShell por las letras "PS" que aparecen delante del directorio en la línea de comandos.

***

## Tarea 2: Uso de la CLI de BASH
Si está más familiarizado con BASH, puede usar el comando BASH en su lugar mediante el cambio a la CLI de BASH.

Escriba bash para cambiar a la CLI de BASH.

Puede saber que está en modo BASH por el nombre de usuario que se muestra en la línea de comandos. Será nombre_de_usuario@azure.

Al igual que en el modo PowerShell de la CLI, puede usar las letras az para iniciar un comando de Azure en el modo BASH. Intente ejecutar una actualización en la CLI con az upgrade.

Puede volver al modo de PowerShell si escribe pwsh en la línea de comandos de BASH.

***
## Tarea 3: Uso del modo interactivo de la CLI de Azure

Otra manera de interactuar consiste en usar el modo interactivo de la CLI de Azure. Esto cambia el comportamiento de la CLI para parecerse más a un entorno de desarrollo integrado (IDE). El modo interactivo proporciona autocompletar, descripciones de comandos e incluso ejemplos. Si no está familiarizado con BASH y PowerShell, pero quiere usar la línea de comandos, el modo interactivo puede ayudarle.

Escriba az interactive para entrar en modo interactivo.

Decida si quiere enviar datos de telemetría y escriba SÍ o NO.

Es posible que tenga que esperar uno o dos minutos para permitir que el modo interactivo se inicialice por completo. Después, escriba la letra "a" y la finalización automática debería empezar a funcionar. Si la finalización automática no funciona, borre lo que ha escrito, espere un poco más y vuelva a intentarlo.

Una vez que se inicialice puede usar las teclas de dirección o tabulaciones para ayudar a completar los comandos. El modo interactivo está configurado específicamente para Azure, por lo que no es necesario escribir az para iniciar un comando (pero puede hacerlo si quiere o tiene la costumbre de usarlo). Vuelva a intentar los comandos upgrade o version, pero esta vez sin az delante.

***

## Tarea 4: Uso de Azure Portal

Durante los ejercicios del espacio aislado también tendrá la opción de usar Azure Portal. Debe usar el vínculo proporcionado en el ejercicio para acceder a Azure Portal. Con el vínculo proporcionado, en lugar de abrir el portal personalmente, se asegura de usar la suscripción correcta y poder completar el ejercicio como quiera.

Inicie sesión en [Azure Portal](https://portal.azure.com/learn.docs.microsoft.com) para comprobar la interfaz web de Azure. Una vez en el portal, puede ver todos los servicios que ofrece Azure, así como echar un vistazo a los grupos de recursos, etc.

***

## Unidad 5

El artículo explica los principales componentes arquitectónicos de Microsoft Azure, que se dividen en infraestructura física e infraestructura de administración. 

La infraestructura física comienza con los centros de datos que se agrupan en regiones de Azure y Azure Availability Zones para lograr resistencia y confiabilidad. 

Las zonas de disponibilidad son centros de datos separados físicamente dentro de una región de Azure que se configuran para constituir un límite de aislamiento. 

Los pares de región se utilizan para proporcionar una mayor resistencia en caso de que un evento afecte a varias zonas de disponibilidad en una sola región.

Azure asigna y controla los recursos de forma inteligente dentro de cada región para garantizar que las cargas de trabajo están bien compensadas. Además, se mencionan los servicios de Azure que admiten zonas de disponibilidad y la importancia de duplicar los servicios y la transferencia de datos entre zonas de disponibilidad.

***

## Unidad 6 

La infraestructura de administración en Azure incluye recursos, grupos de recursos, suscripciones y cuentas. 

Los recursos son los bloques de creación básicos en Azure, que pueden ser máquinas virtuales, redes virtuales, bases de datos, etc. 

Los grupos de recursos son agrupaciones de recursos que facilitan la gestión y organización de los mismos. 

Las suscripciones son unidades de administración, facturación y escala, que permiten organizar los grupos de recursos y facilitan la facturación. 

Una cuenta de Azure puede tener varias suscripciones, cada una con límites de facturación y control de acceso distintos. 

Es posible crear suscripciones adicionales con fines de administración de recursos o facturación, lo que permite separar entornos, estructuras organizativas o costos. 

Al crear recursos, es conveniente pensar en la estructura del grupo de recursos y de la suscripción que mejor se adapte a las necesidades.

***

