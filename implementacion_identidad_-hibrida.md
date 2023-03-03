# Implementación de la identidad híbrida


## Introducción
La identidad híbrida es el proceso de conectar su instancia de Active Directory local con Azure Active Directory. De este modo, se permite que una sola cuenta tenga acceso a los recursos locales y en la nube. También hay muchas otras ventajas de seguridad.

### Escenario
Un ingeniero de seguridad usa la identidad híbrida para compartir la identidad, la autenticación y el acceso entre recursos locales y en la nube; trabajará en tareas como:

1. Conectar la instancia de AD local con Azure AD.
2. Seleccione la mejor opción de autenticación en función de las necesidades de los usuarios y sus objetivos de seguridad.
3. Configure las opciones de autenticación para crear el entorno más seguro.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Configuración e implementación de Azure AD Connect
- Configuración de la sincronización de hash de contraseña
- Implementación de la autenticación transferida
- Seleccione y configure el método de autenticación óptimo en función de su posición de seguridad.
- Implementación de la escritura diferida de contraseñas
***

## Unidad 2
### Implementación de Azure AD Connect
Azure AD Connect es una herramienta que permite integrar los directorios locales con Azure Active Directory, lo que proporciona una identidad común para los usuarios de aplicaciones de Microsoft 365, Azure y SaaS integradas con Azure AD. Esta herramienta ofrece diversas características, como la sincronización de hash de contraseña, la autenticación de paso a través, la integración de federación, la sincronización y el seguimiento de estado. 

La integración de directorios locales con Azure AD aumenta la productividad de los usuarios, pero también crea el desafío de garantizar que el entorno sea correcto para el acceso confiable a los recursos. 

Azure AD Connect Health es una herramienta que proporciona una sólida supervisión de la infraestructura de identidad local para mantener una conexión confiable con Microsoft 365 y Microsoft Online Services. Para usar AD Connect Health, se debe instalar un agente en cada uno de los servidores de sincronización locales.

***

## Unidad 3
### Exploración de las opciones de autenticación
En resumen, la elección del método de autenticación adecuado es crucial para las organizaciones que se trasladan a la nube, ya que controla el acceso a todos los datos y recursos en la nube. 

La identidad es fundamental para la seguridad de TI, y la autenticación es la base del acceso a la nube y controla el acceso a las aplicaciones en la nube. Azure AD admite dos métodos de autenticación: autenticación en la nube y autenticación federada. 

La autenticación en la nube administra el proceso de inicio de sesión del usuario y puede sincronizar la contraseña de Azure AD o utilizar autenticación transferida de Azure AD. 

La autenticación federada cede el proceso de autenticación a un sistema de autenticación de confianza y proporciona requisitos adicionales de autenticación avanzada.
***

## Unidad 4
### Configuración de la sincronización de hash de contraseña (PHS)

La sincronización de hash de contraseña (PHS) es una característica que sincroniza las contraseñas de usuario de Active Directory local con una instancia de Azure AD en la nube. Permite a los usuarios iniciar sesión en servicios de Azure AD, como Microsoft 365 y Azure AD DS, utilizando la misma contraseña que usan para iniciar sesión en Active Directory local.

El componente de sincronización de contraseñas toma el hash de contraseña del usuario de Active Directory local, lo cifra y lo pasa a Azure como una cadena cifrada. Azure descifra el hash cifrado y almacena el hash de contraseña como un atributo de usuario en Azure AD. Cuando el usuario inicia sesión en un servicio de Azure, el cuadro de diálogo de desafío de inicio de sesión genera un hash de la contraseña del usuario y lo compara con el de la cuenta de ese usuario en Azure AD. Si los dos hashes coinciden, el usuario recibe acceso al recurso.

Es importante tener en cuenta que se trata de un mismo inicio de sesión, no de un inicio de sesión único. La sincronización de hash de contraseñas mejora la productividad de los usuarios y reduce los costos de soporte técnico. También proporciona una alternativa sencilla a una implementación de AD FS.
***

## Unidad 5
### Implementación de autenticación transferida (PTS)

El PTS (Pass-through Authentication) de Azure AD es una alternativa a la sincronización de hash de contraseñas de Azure AD y permite que los usuarios inicien sesión tanto en aplicaciones locales como en la nube con la misma cuenta de usuario y contraseña. Con PTS, la autenticación se valida directamente con la instancia local de Active Directory de la organización. 

Esta característica es gratuita y se puede habilitar a través de Azure AD Connect. Además, se integra con características de acceso condicional y la administración de contraseñas de autoservicio basada en la nube, y protege las cuentas locales frente a ataques de fuerza bruta a las contraseñas en la nube. PTS no requiere un servicio de federación y permite que una organización use otras características de Azure AD, como la administración de contraseñas, el control de acceso basado en rol, las aplicaciones publicadas y las directivas de acceso condicional.
***

## Unidad 6
### Implementación de la federación con Azure AD

La federación es una colección de dominios que han establecido confianza. El nivel de confianza puede variar, pero normalmente incluye la autenticación y casi siempre la autorización. Una federación típica podría incluir un número de organizaciones que han establecido confianza para el acceso compartido a un conjunto de recursos.
***

## Unidad 7
### Exploración del árbol de decisión de autenticación

Este artículo se centra en la importancia de elegir el método de autenticación adecuado al trasladar las aplicaciones a la nube. La autenticación es esencial para controlar el acceso a los datos y recursos en la nube, y es la base para otras características avanzadas de seguridad y experiencia de usuario en Azure AD. El artículo describe dos métodos de autenticación: autenticación en la nube y autenticación federada. También proporciona un árbol de decisión para ayudar a las organizaciones a elegir el método de autenticación adecuado para sus necesidades.

Si se elige la autenticación en la nube, Azure AD controlará el proceso de inicio de sesión de los usuarios. La sincronización de hash de contraseña de Azure AD y la autenticación de paso a través de Azure AD son dos opciones disponibles. Con la sincronización de hash de contraseña, se sincronizan las contraseñas de los usuarios con Azure AD para permitir un inicio de sesión único completo. La autenticación de paso a través de Azure AD utiliza una instancia local de Servicios de federación de Active Directory (AD FS) para validar la contraseña del usuario.

Si se elige la autenticación federada, Azure AD deja el proceso de autenticación en manos de un sistema de autenticación de confianza, como una instancia local de AD FS, para validar la contraseña del usuario. El sistema de autenticación puede proporcionar requisitos adicionales de autenticación avanzada, como la autenticación basada en tarjetas inteligentes o la autenticación multifactor de terceros.

El árbol de decisión proporcionado en el artículo ayuda a las organizaciones a elegir el método de autenticación adecuado para sus necesidades. Al responder una serie de preguntas de decisión, se puede determinar si la autenticación en la nube o la autenticación federada es la opción correcta. Las preguntas incluyen si se requieren políticas de seguridad de Active Directory a nivel de usuario, si se requieren características de inicio de sesión específicas y si se requiere Azure AD Identity Protection. Es importante tener en cuenta que el árbol de decisión es solo un punto de partida y que puede haber otras opciones o combinaciones de opciones disponibles.

***
<br>
![az500-authentication-decision-tree-710a71fc](https://user-images.githubusercontent.com/53285339/222826659-37070280-165f-4f2b-a9cd-cc223bf8ab71.png)

<br>

***

## Unidad 8
### Configurar la escritura diferida de contraseñas

La escritura diferida de contraseñas es una característica habilitada con Azure AD Connect que permite que los cambios de contraseña en la nube se vuelvan a escribir en un directorio local existente en tiempo real. 

Ofrece la aplicación de las directivas de contraseña de las instancias locales de Active Directory Domain Services, información sin demora, admite cambios de contraseña desde el panel de acceso y Microsoft 365, admite la escritura diferida de contraseñas cuando un administrador las restablece desde Azure Portal, y no requiere ninguna regla de firewall entrante. Es necesario configurar Azure AD Connect para usar el autoservicio de restablecimiento de contraseña (SSPR).
***