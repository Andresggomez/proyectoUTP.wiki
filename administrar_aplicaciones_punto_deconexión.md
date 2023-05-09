# Administrar aplicaciones de punto de conexión

## Introducción

### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Explicar cómo administrar aplicaciones en Intune.
* Comprender cómo administrar aplicaciones en dispositivos no inscritos.
* Comprender cómo implementar aplicaciones de Microsoft 365 mediante Intune.
* Aprenda a configurar y administrar el modo IE en Microsoft Edge.
* Obtenga información sobre las opciones de inventario de aplicaciones en Intune.

## Unidad 2: Administrar aplicaciones con Intune

El proceso de implementación de aplicaciones con Intune implica varias consideraciones y configuraciones. Primero, asegúrese de que Intune admita el tipo de instalación de la aplicación que desea implementar y que la aplicación se pueda instalar sin la intervención del usuario. Luego, cree grupos de Azure AD basados en usuarios o dispositivos y agregue la aplicación a Intune. Al agregar la aplicación, debe configurar los requisitos de instalación, las reglas de detección y los argumentos de la línea de comandos. A continuación, asigne la aplicación a los grupos de usuarios o dispositivos. Configure directivas para administrar las características de la aplicación y proteger los datos. Supervise los resultados de la implementación de la aplicación y verifique el estado de instalación de la aplicación por dispositivo o por usuario.

También puede crear sus propias categorías de aplicaciones en Intune para organizar las aplicaciones de una manera que tenga más sentido para su organización. Las aplicaciones se asignan a grupos de Azure AD y puede elegir un tipo de asignación, como Disponible, No aplicable, Requerido, Desinstalación, Disponible para dispositivos inscritos, Disponible con o sin inscripción. Las opciones de asignación dependerán del estado de inscripción de los dispositivos con Intune.

## Unidad 3: Administrar aplicaciones en dispositivos no inscritos
El artículo trata sobre la administración de aplicaciones en dispositivos no inscritos en Intune. Se menciona que hay diferentes formas de hacer que las aplicaciones estén disponibles para los usuarios, incluyendo el suministro de Intune como requerido o disponible, o que los usuarios las descarguen directamente de tiendas públicas. Las aplicaciones descargadas de tiendas públicas no se administran, mientras que las asignadas por Intune sí lo son.

Se explica que una aplicación no administrada es cualquier aplicación disponible en Windows, Android e iOS, y que Intune no tiene control sobre la distribución, la administración o el borrado selectivo de estas aplicaciones. Por otro lado, una aplicación administrada es aquella para la que Intune administra todo el ciclo de vida, incluyendo su implementación, la administración de actualizaciones y la eliminación selectiva.

Intune también admite la implementación de aplicaciones en dispositivos no inscritos, lo que significa que se pueden asignar aplicaciones iOS y Android a dispositivos que no estén inscritos en Intune. Sin embargo, para recibir actualizaciones de aplicaciones en dispositivos no inscritos, los usuarios de los dispositivos deben dirigirse al Portal de empresa de su organización e instalar manualmente las actualizaciones de aplicaciones.

Para implementar una aplicación en un dispositivo no inscrito, es necesario seguir varios pasos en el Centro de administración de Endpoint Administrator, que incluyen seleccionar una aplicación existente que admita la asignación a dispositivos no inscritos, agregar un grupo o todos los usuarios, revisar y guardar la asignación.

Se recomienda inscribir siempre los dispositivos en Intune siempre que sea posible, ya que esto proporcionará toda la funcionalidad de administración de Intune. Aunque la asignación de aplicaciones a dispositivos no inscritos puede ser útil en escenarios BYOD, se debe tener en cuenta que las aplicaciones descargadas de tiendas públicas no se administran y que Intune MAM proporciona una capa adicional de protección de datos para las aplicaciones administradas.


## Unidad 4: Implementar aplicaciones de Microsoft 365 con Intune
La guía de implementación de aplicaciones de Microsoft 365 con Intune describe cómo instalar aplicaciones de Office 365 en dispositivos que ejecutan Windows o macOS mediante el tipo de aplicación de Microsoft 365. Este tipo de aplicación permite la asignación de aplicaciones sin necesidad de descargar los archivos de instalación ya que están presentes en Intune. Además, también es posible instalar aplicaciones para el cliente de escritorio de Microsoft Project Online y Microsoft Visio Pro para Microsoft 365, si se poseen sus licencias.

La guía también incluye limitaciones y advertencias que deben ser consideradas, como la posibilidad de que la instalación no se realice correctamente si alguna aplicación de Office está abierta cuando Intune instala el conjunto de aplicaciones, o que Intune no admite la instalación de aplicaciones de Microsoft 365 desde Microsoft Store en un dispositivo al que ya se le hayan implementado aplicaciones de Microsoft 365 con Intune.

La guía proporciona un paso a paso sobre cómo implementar aplicaciones de Microsoft 365 con Intune, incluyendo cómo iniciar sesión en el Centro de administración de Endpoint Administrator, seleccionar todas las aplicaciones, elegir el tipo de aplicación de Microsoft 365, configurar el conjunto de aplicaciones, seleccionar las aplicaciones de Microsoft 365 que se desean incluir, elegir la arquitectura, el canal de actualización, y la opción de quitar otras versiones.

## Unidad 5: Herramientas de implementación de Aplicaciones Microsoft 365 adicionales
Este artículo presenta algunas opciones adicionales para la implementación de Aplicaciones Microsoft 365 en dispositivos Windows y macOS, además de Intune. Estas opciones son adecuadas para organizaciones que necesitan un control más completo sobre la implementación. Se presentan tres herramientas: Administrador de configuración, Herramienta de implementación de Office y Herramienta de personalización de Office. Configuration Manager es útil para organizaciones que ya lo usan para distribuir y administrar software. 

La Herramienta de implementación de Office (ODT) es una buena opción para organizaciones que no tienen Configuration Manager pero que aún quieren administrar su implementación. La Herramienta de personalización de Office es una nueva herramienta basada en la nube que permite personalizar fácilmente la implementación de Aplicaciones Microsoft 365. Finalmente, los usuarios también pueden descargar aplicaciones de Microsoft 365 desde el portal de Microsoft 365, pero esto implica la menor cantidad de control administrativo.

## Unidad 6: Configurar el modo Internet Explorer de Microsoft Edge
Microsoft Edge es el explorador predeterminado en Windows 11 y versiones posteriores, pero algunas aplicaciones web heredadas aún requieren Internet Explorer 11 (IE11). Para abordar esto, Microsoft Edge incluye un modo IE que permite a las organizaciones usar ambos motores de renderizado en un solo explorador. Los sitios que requieren el motor de IE11 se pueden configurar específicamente para usar el modo IE, mientras que todos los demás sitios se representarán como sitios web modernos. 

El modo IE admite la mayoría de la funcionalidad de IE11, incluidos los controles ActiveX y las directivas de grupo que afectan a la configuración de seguridad. Sin embargo, algunas funcionalidades, como las barras de herramientas de IE y las herramientas de desarrollo de IE11, no son compatibles con el modo IE. El modo IE se puede habilitar en Microsoft Edge mediante Intune, y se deben configurar las listas de sitios para usar IE11 en lugar del motor de renderizado de Microsoft Edge. Hay varias herramientas, como Enterprise Mode Site List Manager, para ayudar a crear estas listas de sitios.

## Unidad 7: Revisión del inventario de aplicaciones
El Centro de administración de Endpoint Manager de Intune ofrece varias formas de supervisar el estado de las aplicaciones asignadas a usuarios o dispositivos. En la página de información general de Aplicaciones, se puede encontrar una lista de todas las aplicaciones asignadas y su estado de asignación. En la página Licencias de aplicación de la sección Monitor de aplicaciones, se enumeran las aplicaciones de la Microsoft Store o Business, junto con la información de licencia de las aplicaciones. 

En la página de aplicaciones detectadas, también en la sección Monitor de aplicaciones, se enumeran todas las aplicaciones detectadas por Intune en el último inventario de hardware, y se puede ver en cuántos dispositivos está instalada una aplicación determinada. Finalmente, en la página de estado de instalación de la aplicación, también en la sección Monitor de aplicaciones, se enumeran todas las aplicaciones de Intune con errores de usuario y dispositivo enumerados junto a la aplicación. Es posible exportar esta información a un archivo CSV para su posterior procesamiento.
