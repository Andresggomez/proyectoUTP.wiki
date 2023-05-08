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