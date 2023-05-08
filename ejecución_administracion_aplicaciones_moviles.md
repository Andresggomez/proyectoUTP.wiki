# Ejecución de la administración de aplicaciones móviles

## Introducción
Este módulo proporciona una introducción a la Administración de Aplicaciones Móviles (MAM) y cubre varias consideraciones clave para implementar MAM, incluyendo ventajas, desafíos y casos de uso. También se introduce la administración de MAM en Configuration Manager, se aprende a configurar directivas MAM y a usar la consola de Configuration Manager para administrar directivas de protección de aplicaciones. Además, se aprende a usar Intune para MAM y a implementar y administrar directivas MAM en Intune para distintas plataformas. 

También se exploran diferentes características y funcionalidades de MAM, como la protección de datos, la administración de aplicaciones y las directivas de acceso condicional. Al final del módulo, se adquiere conocimiento completo de la administración de aplicaciones móviles y se aprende a implementar y administrar de forma eficaz las directivas MAM en Configuration Manager e Intune para proteger las aplicaciones móviles y los datos de la organización.


### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Explicación de la administración de aplicaciones móviles
* Descripción de las consideraciones sobre las aplicaciones en MAM
* Explicación del uso de Configuration Manager para MAM
* Uso de Intune para MAM
* Implementación y administración de directivas MAM

## Unidad 2: Examen de la administración de aplicaciones móviles
La Administración de Aplicaciones Móviles (MAM) de Intune es un conjunto de características de administración de Intune que permite publicar, insertar, configurar, proteger, supervisar y actualizar aplicaciones móviles para los usuarios. 

La MAM protege los datos de la empresa dentro de una aplicación mediante directivas de protección de aplicaciones de Microsoft Intune, que ayudan a proteger los datos de la empresa y a evitar la pérdida de datos. La MAM sin inscripción de dispositivos permite a los administradores de TI administrar aplicaciones usando MAM y directivas de protección de aplicaciones en dispositivos que no estén inscritos con MDM de Intune. 

Las ventajas de usar directivas de protección de aplicaciones son la protección de datos de la empresa a nivel de aplicación, la no afectación de la productividad del usuario final y la capacidad de proteger los datos de la compañía sin tocar los datos personales. Además, MDM garantiza que los dispositivos estén protegidos y se pueden implementar aplicaciones administradas en el dispositivo y controlar el uso compartido de datos entre aplicaciones.

## Unidad 3: Examen de consideraciones para la administración de aplicaciones móviles
En resumen, el artículo destaca las ventajas de la administración de aplicaciones móviles (MAM, por sus siglas en inglés) habilitadas para aplicaciones administradas con Intune. 

Algunas de las ventajas incluyen la capacidad de restringir la función de copiar y pegar y guardar como, configurar vínculos web para que se abran dentro de la aplicación Intune Managed Browser, permitir el uso de varias identidades y acceso condicional de nivel de aplicación, aplicar directivas de prevención de pérdida de datos y habilitar la protección de aplicaciones en dispositivos administrados con herramientas EMM de terceros. Además, Intune proporciona un informe de directivas de protección de aplicaciones que facilita el seguimiento de las directivas de protección de aplicaciones.

## Unidad 4: Preparar aplicaciones de línea de negocio para las directivas de protección de aplicaciones
La herramienta de ajuste de aplicaciones de Intune y el SDK para aplicaciones de Intune son herramientas que permiten habilitar aplicaciones para usar directivas de protección de aplicaciones. La herramienta de ajuste de aplicaciones es adecuada para aplicaciones internas de línea de negocio y no requiere acceso al código fuente. 

Por otro lado, el SDK de Intune es apropiado para aplicaciones que se encuentran en la App Store de Apple o Google Play Store. En dispositivos BYOD no inscritos en una solución MDM, las directivas de protección de aplicaciones pueden ayudar a proteger los datos empresariales. Las directivas de protección de aplicaciones incluyen directivas de reubicación de datos y opciones de directivas de acceso, como requerir un PIN sencillo para el acceso o bloquear aplicaciones administradas para que no se ejecuten en dispositivos con jailbreak o rooting. Estas directivas ayudan a evitar la fuga de datos de la compañía a aplicaciones y servicios de consumidores y aplican restricciones (Guardar como, Portapapeles, PIN, etc.) a las aplicaciones cliente.

## Unidad 5: Implementación de directivas de administración de aplicaciones móviles en Intune
En resumen, las directivas de protección de aplicaciones en Intune se pueden aplicar tanto a dispositivos administrados como no administrados. Se pueden crear directivas diferentes para cada tipo de dispositivo y se pueden configurar para definir cómo los usuarios interactúan con los datos de las aplicaciones y para establecer requisitos de PIN y credenciales para acceder a las aplicaciones. 

Para crear una directiva de protección de aplicaciones, se deben seguir varios pasos, incluida la selección de la plataforma, la configuración de la protección de datos y la asignación de la directiva a grupos de usuarios. Las directivas existentes se pueden editar y aplicar a usuarios objetivo, pero los usuarios que ya han iniciado sesión en las aplicaciones no verán los cambios durante un período de 8 horas.

## Unidad 6: Administración de directivas de aplicaciones móviles en Intune
El resumen trata sobre la administración de directivas de aplicaciones móviles en Intune. Para supervisar el estado de cumplimiento de las directivas MAM aplicadas a los usuarios, se pueden utilizar tres vistas diferentes: vista resumen, vista detallada y generación de informes. En la vista resumen, se puede encontrar información sobre el número total de usuarios, usuarios con problemas, estado de usuarios para iOS y Android, principales aplicaciones protegidas y configuradas sin inscripción.

En la vista detallada, se pueden buscar y examinar el estado de cumplimiento de un solo usuario, los dispositivos asociados a su cuenta, las aplicaciones con la directiva MAM en el dispositivo, el estado protegido o no protegido de la directiva y la última sincronización con Intune. En la generación de informes, se pueden buscar por usuario o por aplicación y seleccionar el estado de protegido o desprotegido. Los informes incluyen información como el nombre y el estado de la aplicación, los dispositivos asociados a la cuenta, la plataforma y el sistema operativo, las directivas de aplicación asociadas y cuándo se sincronizó por última vez la aplicación con Intune.