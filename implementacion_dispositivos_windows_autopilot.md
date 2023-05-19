# Implementación de dispositivos con Windows Autopilot


## Introducción
El proceso tradicional de implementación de nuevos dispositivos solía implicar borrar el sistema operativo preinstalado y reemplazarlo con una imagen de la organización. Sin embargo, con la introducción de Windows 11 en los dispositivos OEM, el sistema operativo ya viene preinstalado. Aunque utilizar la imagen de OEM directamente no es práctico, Windows 10 ha introducido un nuevo proceso llamado Windows Autopilot. Este proceso elimina la necesidad de crear, administrar e implementar grandes imágenes a través de la red. En lugar de eso, Autopilot se encarga de configurar automáticamente los dispositivos de acuerdo con las políticas y configuraciones establecidas por la organización.

### Objetivos: Después de completar este módulo, podrá

* Explicación de las ventajas de la implementación moderna para nuevos dispositivos.
* Descripción del proceso de preparación para una implementación de Autopilot.
* Descripción del proceso de registro de dispositivos en Autopilot.
* Descripción de los diferentes métodos y escenarios de las implementaciones de Autopilot.
* Descripción de cómo solucionar problemas habituales de Autopilot.
* Descripción del proceso de implementación mediante métodos tradicionales.

## Unidad 2: Uso de Autopilot para la implementación moderna
El uso de Autopilot para la implementación moderna de dispositivos ofrece numerosas ventajas sobre los métodos de implementación tradicionales. Windows Autopilot, basado en la nube, permite configurar y preconfigurar dispositivos nuevos y existentes con Windows 11 o versiones posteriores sin necesidad de utilizar imágenes de Windows ni personalizar las implementaciones con controladores.

Algunas de las ventajas de Autopilot son:

Eliminación de la necesidad de utilizar imágenes: Ya no es necesario crear y mantener imágenes de Windows para implementar dispositivos. Autopilot permite configurar los dispositivos directamente sin necesidad de una imagen específica.

Simplificación de la configuración: La configuración de implementaciones con Autopilot es más sencilla en comparación con los métodos tradicionales de creación y administración de imágenes.

Ahorro de ancho de banda: Al no requerir imágenes, Autopilot evita el consumo intensivo de ancho de banda que se produce en los métodos tradicionales de implementación.

Windows Autopilot se basa en la nube y utiliza Azure AD Premium y Microsoft Intune. Permite unir dispositivos a Azure AD automáticamente, inscribir los dispositivos de los usuarios en servicios MDM, restringir la creación de cuentas de administrador y personalizar la experiencia de instalación sin interacción (ZTI) para adaptarla a las necesidades de la organización.

Autopilot se puede utilizar tanto en dispositivos nuevos adquiridos a un fabricante de equipos originales (OEM) como en dispositivos existentes que requieren actualización. Con Autopilot, es posible reconfigurar dispositivos con Windows 11 o versiones posteriores para cumplir con los requisitos de la organización, incluyendo la instalación de aplicaciones específicas y cambios de edición.

Aunque Windows 11 y versiones posteriores siguen admitiendo la implementación tradicional basada en imágenes, Autopilot ofrece una alternativa más moderna y eficiente. Las organizaciones tienen la opción de seguir utilizando la implementación basada en imágenes o adoptar métodos de implementación modernos como Autopilot para agilizar y simplificar el proceso de implementación de dispositivos.


## Unidad 3: Examen de los requisitos de Windows Autopilot
Windows Autopilot es un servicio que simplifica la implementación de dispositivos conocidos. Para utilizarlo, se deben cumplir los siguientes requisitos:

Dispositivos con Windows 10 preinstalado: Windows Autopilot transforma una instalación existente de Windows 10 o 11 al proporcionar opciones de configuración durante la fase de instalación inicial. Los dispositivos pueden ser nuevos con un sistema operativo preinstalado o existentes configurados para iniciar la configuración inicial.

Ediciones compatibles: Windows Autopilot es compatible con las ediciones Pro, Enterprise o Education de Windows 10. No se puede utilizar en dispositivos con la edición Home ni en versiones anteriores a la actualización Creators Update.

Conectividad a Internet: Windows Autopilot es un servicio en la nube y requiere que los dispositivos estén conectados a Internet. Además, se necesita una resolución de nombres DNS adecuada y acceso a los puertos 80 (HTTP), 443 (HTTPS) y 123 (UDP/NTP).

Uso de Azure AD: Windows Autopilot depende de Microsoft Store para Empresas o Intune, ambos requieren Azure AD. Los dispositivos implementados se unen automáticamente a Azure AD. Para la inscripción automática en una solución de administración de dispositivos móviles, como Intune, se necesita Azure AD Premium P1 o P2.

Intune o Microsoft Store para Empresas: Es necesario cargar información específica del dispositivo en Intune o Microsoft Store para Empresas y configurar la implementación de Windows Autopilot en al menos uno de estos servicios en la nube.

Servicio de administración de dispositivos móviles (opcional): Windows Autopilot une automáticamente los dispositivos a Azure AD. Para administrar estos dispositivos, se puede configurar Azure AD para inscribirlos automáticamente en Intune u otro servicio de administración de dispositivos móviles. Se requiere acceso a ciertas direcciones URL desde los dispositivos Windows Autopilot registrados.

Cumplir con estos requisitos permitirá aprovechar Windows Autopilot para una implementación y administración eficientes de dispositivos en la organización.


## Unidad 4: Preparación de id. de dispositivo para Autopilot
Después de cumplir con los requisitos previos, la preparación de los identificadores de dispositivo para Autopilot implica los siguientes pasos:

Obtener los identificadores de hardware de los dispositivos que se desean implementar en el servicio en la nube.

Cargar los identificadores de hardware en Microsoft Store para Empresas o Microsoft Intune mediante la importación de un archivo CSV proporcionado por el fabricante o generando un archivo específico del dispositivo utilizando un script de Windows PowerShell.

Crear un perfil de implementación de Windows Autopilot para configurar la forma en que se implementarán los dispositivos.

Aplicar el perfil de implementación de Windows Autopilot a los dispositivos o grupos de dispositivos correspondientes.

Si se desea administrar Windows Autopilot en Intune, es necesario configurar la inscripción automática de la administración de dispositivos móviles de los dispositivos Windows 11 miembros de Azure AD. Esto se puede hacer a través de la configuración en Azure Portal, seleccionando Azure Active Directory, luego Movilidad (MDM y MAM) y Microsoft Intune.

La carga del archivo CSV específico del dispositivo se realiza en Microsoft Store para Empresas o Microsoft Intune, según la elección de la plataforma de administración. Al cargar el archivo CSV, se puede agregar los dispositivos a un grupo de implementación existente, crear un nuevo grupo de implementación o agregar los dispositivos sin usar grupos.

En Intune, se puede realizar la importación del archivo CSV siguiendo los pasos de ir a Dispositivos > Inscribir dispositivos > Dispositivos y seleccionar Importar. Después de importar el archivo, se debe realizar la sincronización para ver los nuevos dispositivos.

En determinadas circunstancias, es posible importar el hash de dispositivo directamente en Intune en lugar de generar un archivo CSV. Esto puede ser útil en escenarios de prueba o cuando se están creando lotes de máquinas por técnicos in situ. Se puede realizar utilizando un símbolo de sistema de PowerShell en el dispositivo Autopilot y ejecutando comandos específicos.

La preparación adecuada de los identificadores de dispositivo es esencial para el proceso de implementación de Autopilot, y permite una implementación y administración eficientes de los dispositivos en la organización.


## Unidad 5: Implementación del registro de dispositivos y personalización lista para usar
Una vez cargados los identificadores de dispositivo, se pueden crear perfiles de implementación de Windows Autopilot y aplicarlos a los dispositivos de destino. El proceso de creación del perfil implica seleccionar un modo de implementación (controlada por el usuario o autoimplementación) y configurar opciones de configuración rápida, como idioma, teclado, términos de licencia, configuración de privacidad y cuenta de usuario. Una vez creado el perfil, se puede asignar a dispositivos o grupos de dispositivos.

La aplicación del perfil de implementación se realiza seleccionando el perfil correspondiente en el portal de Intune y asignándolo a los grupos deseados. Una vez aplicado el perfil, Windows Autopilot toma el control de la fase de configuración de OOBE en los dispositivos, simplificando la experiencia del usuario y preconfigurando opciones que de otro modo aparecerían durante la configuración predeterminada de OOBE. Esto permite a los empleados configurar rápidamente los dispositivos y unirse a Azure AD, sin convertirse en administradores locales del dispositivo.

Windows Autopilot facilita la implementación y personalización lista para usar de dispositivos Windows conocidos, permitiendo a los administradores controlar la fase de configuración de OOBE y simplificando la experiencia del usuario. Se puede administrar Windows Autopilot en Microsoft Store para Empresas o en Intune, y ofrece la posibilidad de inscribir automáticamente los dispositivos en soluciones de administración de dispositivos móviles, como Intune.

Es importante destacar que Windows Autopilot no permite el aprovisionamiento avanzado, pero se puede utilizar soluciones de administración de dispositivos móviles como Intune para llevarlo a cabo. Además, la implementación de Windows Autopilot evita que los usuarios se conviertan en administradores locales del dispositivo durante la fase de configuración de OOBE, lo que puede ser beneficioso para la seguridad y administración de los dispositivos.

## Unidad 6: Examen de escenarios de Autopilot
El examen de escenarios de Autopilot abarca diferentes modos de implementación que ofrece Windows Autopilot. Estos modos permiten una configuración y aprovisionamiento eficientes de dispositivos Windows, ya sea de forma controlada por el usuario o automáticamente, así como el restablecimiento de los dispositivos. Aquí hay un resumen de los diferentes escenarios de Autopilot:

Modo controlado por el usuario de Windows Autopilot:
Este modo está diseñado para transformar dispositivos nuevos con Windows 10 o versiones posteriores en un estado listo para usar sin la intervención del personal de TI. El proceso es sencillo y puede ser realizado por cualquier persona. Los pasos incluyen desempaquetar el dispositivo, conectarlo a una red, especificar la dirección de correo electrónico y la contraseña de la cuenta de la organización, entre otros.

Modo autoimplementable de Windows Autopilot:
En este modo, los dispositivos se implementan sin interacción del usuario o con una interacción mínima. El proceso de instalación se realiza sin contacto y muestra una página de estado durante la configuración. Una vez completada la configuración, el dispositivo está listo para las credenciales de Azure AD.

Autopilot para dispositivos existentes:
Este escenario permite reutilizar dispositivos con Windows 8.1 y transformarlos en dispositivos controlados por el usuario de Autopilot utilizando Configuration Manager. Se requiere la creación de perfiles de Autopilot en Intune y la generación de un archivo de configuración JSON. Luego, se utiliza una secuencia de tareas en Configuration Manager para implementar la imagen en el dispositivo.

Windows Autopilot para la implementación aprovisionada previamente:
A partir de Windows 10 versión 1903, Autopilot también permite aprovisionar previamente dispositivos Windows para que estén completamente configurados y listos para su uso. En este caso, las tareas que consumen mucho tiempo, como la instalación de aplicaciones y políticas, son realizadas por el equipo de TI antes de que el usuario final conecte y encienda el dispositivo. Este proceso reduce el tiempo de implementación y mejora la experiencia del usuario.

Restablecimiento de Windows Autopilot:
El restablecimiento de Windows Autopilot permite volver a configurar dispositivos a su estado inicial sin tener que reimplementar una imagen de Windows. Hay dos escenarios de restablecimiento: local y remoto. El restablecimiento local se realiza presionando una combinación de teclas en la pantalla de bloqueo, mientras que el restablecimiento remoto se realiza a través de la consola de administración de Intune.

Estos diferentes escenarios de Autopilot brindan flexibilidad y eficiencia en la implementación, aprovisionamiento y restablecimiento de dispositivos Windows en un entorno empresarial.

## Unidad 7: Solución de problemas de Windows Autopilot
La solución de problemas de Windows Autopilot implica verificar varios factores clave. Aquí tienes un resumen de los puntos importantes a considerar:

Configuración: Asegúrate de que Azure AD y Microsoft Intune (o un servicio MDM equivalente) estén configurados correctamente según los requisitos de configuración de Windows Autopilot.

Conectividad de red: Verifica si el dispositivo puede acceder a los servicios necesarios según los requisitos de red de Windows Autopilot.

Comportamiento de OOBE de Autopilot: Confirma si se mostraron las pantallas de configuración rápida esperadas y si se personalizó la página de credenciales de Azure AD con los detalles específicos de la organización.

Problemas de unión a Azure AD: Comprueba si el dispositivo pudo unirse correctamente a Azure AD.

Problemas de inscripción de MDM: Asegúrate de que el dispositivo pudo inscribirse en Microsoft Intune (o un servicio MDM equivalente).

Para solucionar problemas durante la configuración rápida (OOBE) de Autopilot, hay diferentes mecanismos disponibles según la versión de Windows:

Puedes utilizar el seguimiento de eventos para Windows (ETW) para capturar información detallada de Autopilot y los componentes relacionados. Los archivos de seguimiento de ETW se pueden ver mediante Windows Performance Analyzer u otras herramientas similares.

La configuración del perfil de Autopilot se almacena en el registro del dispositivo en la ruta HKLM\SOFTWARE\Microsoft\Provisioning\Diagnostics\Autopilot. Puedes revisar esta configuración para obtener más detalles.

Windows agrega entradas de registro de eventos relacionadas con la configuración del perfil de Autopilot y el flujo de OOBE. Puedes utilizar el Visor de eventos para ver estos registros en Registros de aplicaciones y servicios -> Microsoft -> Windows -> Provisioning-Diagnostics-Provider -> Autopilot. Los eventos registrados pueden variar según el escenario y la configuración del perfil.

Windows Autopilot ahora incluye una función llamada "Diagnostics de Windows Autopilot" que proporciona técnicas de solución de problemas más sencillas en un formato fácil de leer. Puedes ejecutar esta función desde un comando de PowerShell en el dispositivo.

Para solucionar problemas de unión a Azure AD, verifica los permisos de Azure AD y asegúrate de que la configuración permita a los usuarios unir dispositivos. Además, comprueba si el usuario ha alcanzado el límite de dispositivos permitidos para unir según la configuración de Azure AD.

Si encuentras problemas con la inscripción de Intune, puedes consultar un artículo específico para obtener ayuda. Los problemas comunes incluyen licencias incorrectas o ausentes asignadas al usuario, así como un exceso de dispositivos inscritos para el usuario.

En el caso de problemas al importar dispositivos mediante un archivo CSV, si aparece un error "400" con el mensaje de error "No se puede convertir el literal '[DEVICEHASH'" al tipo esperado 'Edm.Binary'", es posible que el hash de dispositivo dentro del archivo esté dañado o no se haya completado correctamente. Es posible que debas realizar una pequeña modificación en el archivo.

Recuerda consultar los recursos adicionales de Microsoft para obtener más información y ayuda específica sobre la solución de problemas de Windows Autopilot.
