# Implementación de métodos de implementación dinámica

## Introducción
El proceso de aprovisionamiento dinámico en Windows Autopilot simplifica las implementaciones de nuevos dispositivos al permitir la configuración rápida y automática de Windows, la activación de la suscripción, la configuración de paquetes y la unión a Azure AD con inscripción automática de MDM. Estas transformaciones incluyen:

Activación de la suscripción de Windows: Permite a los usuarios actualizar de Windows Pro a Windows Enterprise sin necesidad de ingresar una clave de producto o reiniciar el dispositivo.

Configuración del paquete de aprovisionamiento: Con el Diseñador de configuración de Windows, se pueden crear paquetes de configuración que se implementan en los dispositivos de los usuarios para configurar aplicaciones y opciones específicas en esos dispositivos.

Unión a Azure AD con inscripción automática de MDM: Los usuarios pueden ingresar los detalles de su cuenta profesional o educativa, lo que permite que su dispositivo se una automáticamente a Azure AD y se inscriba en MDM. Luego, el dispositivo se configura según las directivas de MDM establecidas por la organización.

Estas transformaciones facilitan y agilizan la configuración inicial de los dispositivos, asegurando que tengan la edición correcta de Windows, la configuración adecuada y las aplicaciones necesarias. Esto es especialmente útil en implementaciones de dispositivos nuevos comprados directamente a un OEM, donde no es necesario restablecer una imagen de Windows existente.

### Objetivos : Después de completar este módulo, podrá

* Describir el funcionamiento de la activación de suscripciones.
* Describir las ventajas de los paquetes de aprovisionamiento.
* Explicar cómo crea el Diseñador de configuraciones de Windows los paquetes de aprovisionamiento.
* Describir las ventajas de usar la inscripción de MDM con la unión a Azure AD.

## Unidad 2: Examen de la activación de la suscripción

La activación de la suscripción en Windows es un proceso necesario para cumplir con los requisitos de licencia y garantizar la integridad del software. Hay tres métodos principales de activación: Retail, OEM y Licencias por volumen de Microsoft (activación por volumen).

En entornos empresariales, se utilizan tres tipos principales de modelos de activación por volumen: el Servicio de administración de claves (KMS), la Clave de activación múltiple (MAK) y la Activación basada en Active Directory. Estos modelos permiten la activación de sistemas en la red de manera automática o mediante claves de producto específicas.

La activación de suscripción es un método que permite transformar dispositivos Windows Pro en dispositivos Windows Enterprise sin necesidad de crear una nueva imagen ni reiniciar el dispositivo. Se pueden implementar licencias de Windows Enterprise a través de la activación de suscripción en función del tipo de contrato, ya sea un Contrato Enterprise (EA) o mediante la compra a un proveedor de soluciones en la nube (CSP).

Para implementar la activación de suscripción, se deben cumplir ciertos requisitos, como tener instaladas y activadas las ediciones de Windows Pro, Pro Education, Enterprise o Education en los dispositivos, disponer de una instancia de Azure AD para la administración de identidades, y que los dispositivos estén unidos a Azure AD o Azure AD híbrido.

Con la activación de suscripción, los usuarios pueden actualizar sus dispositivos de Windows Pro a Windows Enterprise sin necesidad de ingresar una clave de producto ni reiniciar los equipos. La activación de suscripción se realiza a través de un Contrato Enterprise o un Contrato de productos y servicios de Microsoft (MPSA), o mediante una suscripción a Enterprise E3 a través de un CSP.

También se puede utilizar la activación de la suscripción para clientes virtualizados (VDA) en plataformas como Microsoft Azure. Para habilitar esta activación, las máquinas virtuales deben ejecutar Windows 11 Pro, ser miembros de un dominio de AD DS o estar unidas a Azure AD, y estar hospedadas por un Qualified Multitenant Hoster (QMTH).

Además, la activación heredada permite que las máquinas virtuales hereden el estado de activación de su host de Windows, lo que simplifica el proceso de activación en entornos virtualizados.

## Unidad 3: Implementación mediante paquetes de aprovisionamiento
La implementación mediante paquetes de aprovisionamiento es un método para aplicar opciones de configuración a dispositivos Windows 10 o posterior. Estos paquetes se crean con la herramienta Diseñador de configuración de Windows (WCD) y contienen la configuración que se desea aplicar a los dispositivos.

Los paquetes de aprovisionamiento permiten modificar una instalación de Windows y configurar diversas opciones en tiempo de ejecución sin necesidad de reinstalar el sistema operativo. Se pueden utilizar para configurar la interfaz de usuario de Windows, agregar archivos o aplicaciones adicionales, ajustar la configuración de la conectividad, administrar certificados, cumplir con directivas de seguridad, entre otros.

Al utilizar un paquete de aprovisionamiento, se evita tener que implementar una nueva imagen personalizada de Windows, lo que resulta más rápido debido a los tamaños de archivo más pequeños.

En un paquete de aprovisionamiento, se pueden configurar opciones como ComputerAccount, Certificados, EditionUpgrade, Carpetas, Directivas, entre otras. Por ejemplo, se puede especificar el nombre de un equipo Windows, el dominio al que pertenece, la unidad organizativa (UO) en la que se desea crear la cuenta de equipo, y la cuenta de usuario que se utilizará para agregar el equipo al dominio.

Los paquetes de aprovisionamiento se exportan a un archivo .ppkg, que se puede cifrar y firmar para garantizar su autenticidad. Para aplicar el paquete, se ejecuta el archivo .ppkg a través de la aplicación Configuración o utilizando el cmdlet Add-ProvisioningPackage de Windows PowerShell.

Estos paquetes son útiles para organizaciones que no cuentan con una herramienta de administración centralizada, y también son beneficiosos en escenarios donde la conectividad a Internet es limitada o no confiable, ya que se pueden aplicar sin conexión.

En resumen, los paquetes de aprovisionamiento son una forma ágil y eficiente de aplicar opciones de configuración a dispositivos Windows sin tener que reinstalar el sistema operativo, lo que los hace especialmente útiles en entornos con recursos limitados o conectividad irregular.


## Unidad 4: Implementación mediante paquetes de aprovisionamiento
El Diseñador de configuración de Windows es una herramienta incluida en el Windows Assessment and Deployment Kit (Windows ADK) que permite crear paquetes de aprovisionamiento.

El Diseñador de configuración de Windows cuenta con asistentes que facilitan la configuración de diversas opciones, como:

Configuración de un dispositivo: Permite asignar un nombre de dispositivo, introducir la clave de producto para actualizar Windows, configurar el uso compartido y eliminar el software preinstalado.

Configuración de la red: Permite establecer la conexión a una red inalámbrica.

Administración de cuentas: Permite inscribir el dispositivo en Active Directory Domain Services (AD DS), inscribirlo en Azure AD o crear una cuenta de administrador local.

Inscripción masiva en Azure AD: Permite inscribir el dispositivo en Azure AD antes de utilizar el Diseñador de configuraciones de Windows.

Agregar aplicaciones: Permite instalar aplicaciones mediante el paquete de aprovisionamiento.

Adición de certificados: Permite incluir un archivo de certificado en el paquete de aprovisionamiento.

Configuración de la cuenta de pantalla completa y la aplicación: Permite crear una cuenta local para ejecutar una aplicación en modo de pantalla completa y especificar la aplicación que se ejecutará en ese modo.

Configuración de los ajustes comunes de pantalla completa: Permite establecer el modo tableta, configurar las pantallas de bienvenida y apagado, y desactivar la configuración de tiempo de espera.

Los paquetes de aprovisionamiento creados con el Diseñador de configuración de Windows se pueden aplicar durante la implementación de Windows 11 o después de la instalación del sistema operativo.

Por otro lado, el método de aprovisionamiento dinámico de Azure AD/MDM permite unir dispositivos a Azure AD automáticamente y realizar la inscripción automática de los dispositivos de los usuarios en servicios MDM (Mobile Device Management). Con Azure AD/MDM, se pueden configurar los dispositivos unidos mediante directivas MDM, lo que incluye la aplicación de directivas corporativas, la gestión de aplicaciones y más.

Los requisitos para implementar el modelo de implementación de Azure AD/MDM son tener Windows 10/11 Pro o Enterprise Edition, una instancia de Azure AD para la administración de identidades y una MDM adecuada, como Microsoft Intune.

## Unidad 5: Uso de la unión a Azure AD con inscripción automática de MDM
La unión de un dispositivo a Azure AD con inscripción automática de MDM es un método de implementación dinámica que se puede utilizar tanto para dispositivos propiedad de la organización como para dispositivos propiedad del usuario (BYOD).

En el caso de dispositivos propiedad de la organización, en lugar de unir un dominio mediante un controlador de dominio tradicional, el dispositivo se inscribe mediante la unión a Azure AD. Esto simplifica la implementación y ofrece nuevas opciones de implementación. Los usuarios pueden inscribir automáticamente un equipo comprado en una tienda utilizando sus propias credenciales. Durante el proceso de inscripción, se pueden aplicar directivas y configuraciones organizativas para garantizar que el dispositivo cumpla con los requisitos establecidos, y se puede denegar la inscripción si no se cumplen dichos requisitos. Este proceso es más rápido y sencillo que requerir que un usuario restaure la imagen inicial del dispositivo, y puede convertirse en un proceso estándar para el aprovisionamiento de dispositivos de TI, en lugar de ser un caso excepcional.

En el caso de escenarios relacionados con la propiedad del usuario, la inscripción de MDM proporciona una forma sencilla para que los usuarios y proveedores utilicen sus dispositivos personales para acceder a los recursos y aplicaciones de la organización. Los usuarios pueden agregar su cuenta profesional de Microsoft a Windows y disfrutar de un método de acceso más sencillo y seguro a las aplicaciones y recursos de la organización. El equipo de TI puede aplicar directivas específicas, que los usuarios pueden aceptar o rechazar, pero que deben aceptar para obtener acceso a los recursos.

Al igual que con los dispositivos propiedad de la organización, el enfoque de MDM aplica el cumplimiento de las directivas corporativas, agrega o elimina aplicaciones, entre otras funciones. Además, MDM puede informar sobre la conformidad de un dispositivo con Azure AD, lo que permite que Azure AD facilite el acceso a recursos corporativos o aplicaciones protegidas solo a través de Azure AD para dispositivos que cumplan con las directivas establecidas.

