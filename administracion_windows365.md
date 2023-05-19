# Administración de Windows 365

## Introducción

En este módulo, aprenderás a administrar Windows 365, la solución de administración de PC en la nube de Microsoft. Windows 365 proporciona una experiencia de Windows 11 personalizada y segura en cualquier dispositivo y lugar. A lo largo del módulo, te familiarizarás con las principales características de Windows 365, aprenderás a configurar y administrar el servicio, y descubrirás cómo proteger los equipos Windows 365 para los usuarios. Ya sea que seas nuevo en Windows 365 o tengas experiencia previa, este módulo te brindará los conocimientos y habilidades necesarios para administrar y optimizar eficientemente tu entorno de Windows 365.

###  Objetivos de aprendizaje: 

* Describir las principales características de Windows 365.
* Describir la experiencia de administración de Windows 365.
* Describir el modelo de seguridad de Windows 365.
* Describir las opciones de implementación de Windows 365.
* Describir el modelo de licencia de Windows 365.

## Unidades 2: Exploración de Windows 365

Windows 365 es un servicio basado en la nube que simplifica la creación y administración de máquinas virtuales. Cada PC en la nube asignada a un usuario proporciona un dispositivo Windows dedicado. Windows 365 ofrece ventajas como mayor productividad, seguridad mejorada y colaboración fluida a través de Microsoft 365. Hay dos ediciones disponibles: Windows 365 Business, diseñado para empresas más pequeñas, y Windows 365 Enterprise, para organizaciones más grandes. 

Cada edición tiene diferencias en términos de capacidad, compra y licencias, administración, acceso de usuario final y seguridad. Los usuarios pueden acceder a sus PC en la nube a través del portal de Windows 365 o utilizando el cliente de Escritorio remoto en diferentes plataformas. Windows 365 proporciona una solución flexible y escalable para satisfacer las necesidades cambiantes de las organizaciones.

## Unidad 4: Administración de Windows 365

La administración de Windows 365 implica las siguientes acciones:

Acciones remotas: La mayoría de las acciones remotas disponibles para dispositivos físicos también se aplican a los PC en la nube. Estas incluyen reiniciar, sincronizar, cambiar nombre, examen rápido, examen completo y actualización de Windows Defender.

Reaprovisionamiento: La acción remota de reaprovisionamiento permite restablecer un PC en la nube a su estado inicial. Los datos de usuario, las aplicaciones y las personalizaciones dependen de la configuración y las directivas vigentes. Se recomienda hacer una copia de seguridad antes de iniciar el reaprovisionamiento.

Cambio de tamaño: La acción remota de cambio de tamaño permite actualizar la RAM, la CPU y el almacenamiento de un PC en la nube. Esta acción es útil cuando los requisitos del usuario cambian con el tiempo. Tenga en cuenta que solo se puede aumentar el almacenamiento y no se puede reducir a un tamaño inferior.

Para realizar el reaprovisionamiento de un PC en la nube, sigue estos pasos:

Inicia sesión en el Centro de administración de Microsoft Endpoint Manager.
Selecciona Dispositivos > Todos los dispositivos > elige un PC en la nube > Reaprovisionar.
Confirma la acción y comienza el proceso de reaprovisionamiento.
Para cambiar el tamaño de un PC en la nube, se requieren los siguientes pasos:

El administrador debe tener los roles de Administrador global o Administrador del servicio Intune en Azure AD.
El PC en la nube debe estar en estado de aprovisionado.
El usuario debe cerrar sesión y guardar su trabajo, ya que el cambio de tamaño desconecta la sesión.
Inicia sesión en el Centro de administración de Microsoft Endpoint Manager.
Selecciona Dispositivos > Todos los dispositivos > elige un PC en la nube > Cambiar tamaño.
Selecciona la opción de cambio de tamaño deseada y confirma la acción.
Es importante tener en cuenta las licencias disponibles y la disponibilidad de almacenamiento al realizar el cambio de tamaño. Si no hay suficientes licencias, se debe adquirir más antes de realizar la operación.


