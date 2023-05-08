# Mantenimiento de perfiles de usuario


## Introducción
En este módulo se explica acerca de los distintos tipos de perfiles de usuario que están disponibles para los dispositivos Windows, así como las ventajas de cada tipo de perfil y cómo cambiar entre ellos. También se enseña sobre el redireccionamiento de carpetas y cómo configurarlo. Finalmente, se presenta una introducción a Enterprise State Roaming y los pasos necesarios para configurarlo en dispositivos de Azure AD.

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Explicar los distintos tipos de perfil de usuario que existen en Windows
* Describir cómo funciona un perfil de usuario.
* Configuración de perfiles de usuario para ahorrar espacio
* Explicar cómo implementar y configurar el redireccionamiento de carpetas
* Explicar qué es Enterprise State Roaming.
* Configurar Enterprise State Roaming para dispositivos de Azure AD

## Unidad 2: Examen del perfil de usuario
Este módulo proporciona una descripción general de los perfiles de usuario en dispositivos Windows. Un perfil de usuario es un conjunto de archivos y carpetas que contiene el estado personalizado de un usuario. Se crea un perfil de usuario cuando un usuario inicia sesión por primera vez en un dispositivo Windows. El perfil de usuario se basa en el perfil de usuario predeterminado y se usa para todos los inicios de sesión posteriores.

Los perfiles de usuario ofrecen varias ventajas, como la capacidad de compartir un dispositivo con otros usuarios y recibir un escritorio personalizado después de iniciar sesión. La configuración del perfil de usuario es única para cada usuario, y los cambios realizados en el perfil de un usuario no afectan a otros usuarios ni a los perfiles de otros usuarios.

Los perfiles de usuario constan de cuatro categorías principales de datos: configuración de usuario, registro de usuario, datos de aplicaciones y datos de usuario. La configuración de usuario describe todas las configuraciones personalizadas que un usuario ha realizado después de instalar el sistema operativo. El registro de usuario es específico de cada usuario y almacena la configuración específica del usuario que ha iniciado sesión actualmente. Los datos de aplicaciones y los datos de usuario son específicos de la aplicación y del usuario, respectivamente.

Cuando un usuario inicia sesión por primera vez en un dispositivo, se crea un nuevo perfil de usuario basado en la configuración del perfil predeterminado. El perfil predeterminado es un perfil de línea base preconfigurado que contiene toda la configuración inicial que se va a incluir siempre que se cree un nuevo perfil.

## Unidad 3: Exploración de los tipos de perfil de usuario
¿Cuáles son los cuatro tipos de perfiles de usuario comunes en Windows y cuáles son sus características?

Los cuatro tipos de perfiles de usuario comunes en Windows son:

Perfil de usuario local: Este tipo de perfil solo está disponible en un solo equipo. Se utiliza cuando un usuario usa un solo equipo. Cada vez que un usuario inicia sesión en el mismo equipo, se creará automáticamente un perfil de usuario local. Si un usuario usa varios equipos, se crearán perfiles de usuario locales independientes en cada equipo.

Perfil de usuario móvil: Este tipo de perfil puede moverse entre equipos que son miembros del dominio. Con los perfiles de usuario móviles, la configuración y los datos del usuario se almacenan en una ubicación de red y localmente en el equipo donde el usuario inicia sesión. Si un usuario inicia sesión en varios equipos al mismo tiempo, los cambios realizados en un equipo reemplazan los cambios realizados en otro equipo. Algunas partes de un perfil de usuario, como los archivos temporales de Internet o AppData\Local, nunca se copian en la ubicación de red aunque se usen perfiles de usuario móviles.

Perfil de usuario obligatorio: Este tipo de perfil es un tipo especial de perfil de usuario preconfigurado que no almacena los cambios de usuario entre los inicios de sesión. Los cambios de usuario se almacenan en la copia local del perfil de usuario, pero no se mantienen después de que un usuario cierre la sesión del equipo.

Perfil de usuario temporal: Este tipo de perfil se emite cada vez que una condición de error impide que se cargue el perfil de un usuario. Los perfiles temporales se eliminan al final de cada sesión y los cambios realizados por el usuario en la configuración de escritorio y en los archivos se pierden cuando el usuario cierra sesión.

## Unidad 4: Examinar las opciones para minimizar el tamaño del perfil de usuario
Este artículo habla sobre las opciones disponibles para limitar el tamaño de los perfiles de usuario en Windows. Los perfiles de usuario pueden contener una gran cantidad de datos de usuario que pueden aumentar rápidamente, lo que puede ser un problema si hay espacio limitado en el disco. Los administradores pueden limitar el tamaño de los perfiles de usuario de varias maneras. 

Una opción es utilizar cuotas para limitar el espacio disponible para un usuario en un volumen o en una carpeta compartida donde se almacena el perfil de usuario móvil. Otra opción es redirigir carpetas que normalmente contienen archivos de usuario grandes y se almacenan en el perfil de usuario fuera del perfil de usuario. 

También se puede usar la configuración de directiva de grupo para limitar los tamaños de perfil de usuario, lo que permite decidir el tamaño máximo del perfil y crear un mensaje único que los usuarios obtengan cuando sus perfiles superen el límite. Finalmente, los usuarios pueden tener perfiles de usuario más pequeños si almacenan archivos de datos fuera de sus perfiles de usuario, por ejemplo, en una carpeta compartida dedicada o en la carpeta principal.

## Unidad 5: Implementación y configuración del redireccionamiento de carpetas
El redireccionamiento de carpetas es una herramienta de configuración de directivas de grupo que permite a los administradores redirigir carpetas individuales de un perfil de usuario a una ubicación de red independiente. Esto permite que el contenido de la carpeta redirigida esté disponible en cualquier equipo del dominio sin necesidad de copiar datos localmente. Los administradores pueden redirigir 13 carpetas en perfiles de usuario, como el escritorio, el menú de inicio y documentos. 

Las carpetas redirigidas se almacenan en un recurso compartido de red y los usuarios acceden a ellas de manera transparente, de la misma manera que cuando se almacenan en un perfil de usuario local. Además, el redireccionamiento de carpetas proporciona varias ventajas, como la posibilidad de establecer cuotas y permisos en las carpetas redirigidas, la capacidad de hacer copias de seguridad del contenido de la carpeta redirigida de manera centralizada y la capacidad de acceder a versiones anteriores de los archivos redirigidos. Para configurar el redireccionamiento de carpetas, los administradores pueden modificar la configuración de Directivas\Configuración de Windows\Redirección de carpetas en la parte Configuración del usuario de la directiva de grupo.

## Unidad 6 : Sincronización del estado de usuario con Enterprise State Roaming
Enterprise State Roaming (ESR) es una característica de Windows que permite a los empleados de una empresa acceder a sus datos y configuraciones desde cualquier dispositivo con Windows 10. ESR sincroniza la configuración de las aplicaciones de la Plataforma Universal de Windows (UWP) y Windows, pero no sincroniza los datos de las aplicaciones de escritorio. ESR está diseñado para separar los datos empresariales y privados, y los datos sincronizados se cifran automáticamente mediante Azure Rights Management. 

Los datos de ESR se mantienen en la misma región geográfica y se eliminan después de 90 días de inactividad. OneDrive se usa junto con ESR para sincronizar los archivos de los usuarios y proporcionar una experiencia perfecta al usar diferentes dispositivos. ESR no proporciona una solución para sincronizar todos los datos de un perfil de usuario, en particular, los datos de aplicación asociados a las aplicaciones de escritorio.

## Unidad 7: Configuración de Enterprise State Roaming en Azure
Enterprise State Roaming es un servicio de Azure que permite a los usuarios de una organización sincronizar la configuración y los datos de aplicaciones en distintos dispositivos. Al habilitar este servicio, la organización recibe automáticamente una licencia gratuita para la protección con Azure Rights Management desde Azure Information Protection, que cifra y descifra la configuración de la empresa y los datos de las aplicaciones sincronizadas.

Para habilitar Enterprise State Roaming, se debe iniciar sesión en Azure Portal, seleccionar Azure Active Directory y luego Enterprise State Roaming. Es necesario autenticar los dispositivos con una identidad de Azure AD y configurar dispositivos unidos a Active Directory local para que puedan usar el servicio.

Los datos que se sincronizan incluyen la configuración de Windows, como opciones de personalización, configuración de Internet Explorer, contraseñas, preferencias de idioma y características de facilidad de acceso, y los datos de aplicaciones que se escriben en una carpeta de itinerancia. Estos datos se almacenan en la región de Azure que mejor se alinee con el valor de país o región establecido en la instancia de Azure Active Directory.

Es posible visualizar el estado de sincronización de dispositivos por usuario en Azure Portal y se pueden eliminar los datos sincronizados manualmente o automáticamente después de un período de retención de un año. La eliminación puede ser explícita, cuando un administrador elimina un usuario o directorio, o por obsolescencia, cuando los datos no han sido accedidos durante un año.
