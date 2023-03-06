# Diseño de una estrategia de gobernanza empresarial


## Introducción
La primera parte del inquilino seguro de Azure de su organización está configurada, pero debe supervisarla y mantenerla. La gobernanza empresarial es el proceso de poner en marcha herramientas, sistemas y procesos estratégicos para mantener la seguridad y el buen funcionamiento de sus sistemas.

### Escenario
Un ingeniero de seguridad utiliza herramientas y directivas de gobernanza empresarial para administrar y mantener una solución segura de Azure; algunas tareas comunes son:

1. Diseño de una jerarquía de acceso seguro de Azure.
2. Uso de RBAC y Azure Policy para controlar y administrar el acceso.
3. Creación de planos técnicos de implementaciones seguras que se pueden reutilizar.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Explicación del modelo de responsabilidad compartida y cómo afecta a la configuración de seguridad
* Creación de directivas de Azure para proteger las soluciones
* Configuración e implementación del acceso a servicios mediante RBAC
***

## Unidad 2
### Revisión del modelo de responsabilidad compartida

En este artículo se aborda el modelo de responsabilidad compartida en la nube, ya que la seguridad del entorno operativo ahora es una preocupación compartida por los proveedores de servicios en la nube y los clientes. Se explica que existen distintos ámbitos de responsabilidad según los tipos de servicios que se utilicen y se muestra una ilustración que representa las distintas zonas de responsabilidad. Se destaca que, independientemente del tipo de implementación de nube, el cliente es el propietario de los datos y las identidades y es responsable de ayudar a protegerlos, así como de la administración de acceso. Es importante comprender la división de responsabilidades entre el proveedor de servicios en la nube y el cliente para garantizar que se proporcionen los controles de seguridad adecuados.
***

## Unidad 3
### Exploración de las ventajas de la seguridad en la nube de Azure

El uso de tecnologías en la nube ofrece ventajas para resolver los desafíos de seguridad de la información que se presentan en entornos locales con recursos limitados. Al transferir las responsabilidades de seguridad al proveedor de nube, las organizaciones pueden obtener mayor cobertura de seguridad y reasignar sus recursos y presupuestos a otras prioridades empresariales. Además, las funcionalidades de seguridad basadas en la nube y la inteligencia en la nube pueden mejorar la detección de amenazas y el tiempo de respuesta. En resumen, el enfoque habilitado para la nube ofrece una solución más eficiente y efectiva para garantizar la seguridad de la información.
***

## Unidad 4
### Revisión de la jerarquía de sistemas de Azure

El resumen detallado sobre la revisión de la jerarquía de sistemas de Azure comienza explicando que Azure Resource Manager es el servicio de implementación y administración de Azure que proporciona una capa de administración coherente para crear, actualizar y eliminar recursos en su suscripción de Azure. Además, describe que existen cuatro niveles de ámbito en Azure: grupos de administración, suscripciones, grupos de recursos y recursos.

El ámbito que se seleccione determina el grado de amplitud con que se aplica la configuración y los niveles inferiores heredan la configuración de los niveles superiores. También se pueden implementar plantillas en grupos de administración, suscripciones o grupos de recursos.

En cuanto a los grupos de recursos, se destacan factores importantes como que todos los recursos del grupo deben compartir el mismo ciclo de vida, que cada recurso solo puede existir en un grupo de recursos y que un grupo de recursos puede contener recursos que estén ubicados en diferentes regiones, entre otros aspectos.

Por su parte, los grupos de administración permiten crear jerarquías flexibles y fáciles de mantener dentro de la estructura del entorno, agrupar las suscripciones y aplicar directivas y permisos de RBAC a esos grupos de administración. También se explica que las jerarquías de los grupos de administración pueden incluir hasta seis niveles de profundidad para proporcionar flexibilidad y satisfacer necesidades organizativas.

Finalmente, se destaca el valor de los grupos de administración para la administración de nivel empresarial a gran escala con independencia del tipo de suscripciones que tenga.
***

## Unidad 5
### Configuración de directivas de Azure

Azure Policy es un servicio que permite crear, asignar y administrar directivas para aplicar reglas y efectos a los recursos y mantener la compatibilidad con los estándares corporativos y los acuerdos de nivel de servicio. Las directivas se aplican en tiempo real y se evalúa el cumplimiento de los recursos nuevos y existentes. Azure Policy tiene tres pilares principales: evaluación del cumplimiento, aplicación de directivas a escala y corrección mediante una directiva de corrección.

Hay roles integrados que conceden permisos a recursos de Azure Policy, y si ninguno de ellos tiene los permisos necesarios, se puede crear un rol personalizado. Para crear una directiva personalizada, se deben seguir los pasos de identificar los requisitos empresariales, asignar propiedades de recurso de Azure, asignar un alias, determinar qué efecto usar y elaborar la definición de la directiva. También se pueden crear y asignar definiciones de iniciativa para realizar un seguimiento sencillo del cumplimiento de varios recursos. Azure Policy es un servicio gratuito.

## Unidad 6
### Habilitación del control de acceso basado en rol (RBAC) de Azure

El control de acceso basado en roles (RBAC) de Azure es un sistema de autorización que proporciona administración de acceso específico a los recursos de Azure y es parte de Azure Resource Manager. La mayoría de las organizaciones que utilizan la nube pública se preocupan por garantizar que los usuarios pierdan el acceso a los recursos en la nube cuando dejan la organización, y al mismo tiempo, equilibrar la autonomía y el gobierno central. Azure AD y RBAC facilitan la consecución de estos objetivos.

Después de extender su instancia local de Active Directory a la nube mediante Azure AD Connect, sus empleados pueden utilizar y administrar las suscripciones a Azure con sus identidades de trabajo existentes. Cuando se deshabilita una cuenta de Active Directory local, se pierde automáticamente el acceso a todas las suscripciones de Azure conectadas con Azure AD. Además, la sincronización de contraseñas en la nube también agrega resistencia durante algunos ataques.

RBAC permite una administración de acceso detallada para Azure. Con RBAC, puede conceder únicamente el grado de acceso que los usuarios necesiten para realizar su trabajo. Cada suscripción de Azure está asociada a un directorio de Azure AD, y los usuarios, grupos y aplicaciones de ese directorio pueden administrar los recursos en la suscripción de Azure. El ámbito de una asignación de roles puede ser una suscripción, un grupo de recursos o un único recurso. Un rol asignado en un ámbito principal también concede acceso a los ámbitos secundarios dentro del mismo.

Es importante tener en cuenta que una suscripción está asociada a un solo inquilino de Azure AD, un grupo de recursos puede tener varios recursos, pero está asociado a una única suscripción, y un recurso solo se puede enlazar a un grupo de recursos.
***

## Unidad 7
### Comparación y contraste de Azure RBAC y directivas de Azure Policy

Azure RBAC y las directivas de Azure Policy son dos controles de acceso fundamentales en una estrategia de gobernanza de Azure, aunque tienen diferencias clave en su enfoque y propósito.

Azure RBAC se centra en la gestión de roles, usuarios y permisos para controlar quién tiene acceso a los recursos de Azure, a qué áreas tienen acceso y qué pueden hacer con esos recursos. Se utiliza para asignar tareas dentro de un equipo y conceder solo la cantidad de acceso necesaria para permitir al usuario asignado la capacidad de realizar su trabajo, sin conceder permisos sin restricciones a todos los usuarios en una suscripción o recurso de Azure. RBAC se utiliza para conceder a los usuarios la menor cantidad de privilegios necesarios para realizar su trabajo sin afectar a otros aspectos de una instancia o suscripción según lo establecido por el plan de gobierno.

Por otro lado, Azure Policy se centra en las propiedades de los recursos durante la implementación y en los recursos ya existentes. Se utiliza para controlar y restringir la creación y configuración de recursos en Azure, garantizando que cumplan con los estándares y políticas establecidos por la organización. Las directivas de Azure se utilizan para agregar o anexar etiquetas a los recursos que actualmente no tienen etiquetas para facilitar la presentación de informes sobre los costos y proporcionar una mejor manera de asignar los recursos a los centros de costos empresariales.

En resumen, Azure RBAC se centra en la gestión de roles y permisos de usuarios, mientras que las directivas de Azure Policy se centran en la configuración y el cumplimiento de políticas en los recursos de Azure. Ambos controles son importantes en una estrategia de gobernanza efectiva de Azure y trabajan juntos para garantizar el cumplimiento de las reglas de negocio de la organización, asegurando el acceso adecuado y las directrices de creación de recursos.
***

## Unidad 8
### Configuración de roles integrados

En resumen, la configuración de roles integrados en Azure permite asignar diferentes niveles de acceso a los recursos de Azure a usuarios, grupos, entidades de servicio e identidades administradas. Hay cuatro roles integrados generales: colaborador, propietario, lector y administrador de acceso de usuario. Además, se pueden crear roles personalizados para satisfacer necesidades específicas de la organización y se pueden asignar a diferentes ámbitos de grupo de administración, suscripción y grupo de recursos. 

Hay límites para los roles personalizados, incluido un límite de 5000 roles personalizados por directorio y la incapacidad de establecer AssignableScopes en el ámbito raíz o asignar roles personalizados con DataActions en el ámbito del grupo de administración.
***

## Unidad 9
### Habilitación de bloqueos de recursos

En resumen, los bloqueos de recursos en Azure permiten a los administradores establecer restricciones en la eliminación o modificación accidental de recursos importantes por parte de otros usuarios de la organización. Los bloqueos pueden establecerse en nivel CanNotDelete o ReadOnly, lo que impide que los usuarios autorizados eliminen o actualicen recursos, o les permite leer recursos pero no actualizarlos ni eliminarlos. 

Para crear o eliminar bloqueos, es necesario tener acceso a las acciones Microsoft.Authorization/ * o Microsoft.Authorization/locks/ *, que solo están disponibles para el propietario y el administrador de acceso de usuarios en los roles integrados.
***

## Unidad 10
### Implementación de planos técnicos de Azure

Azure Blueprint es un servicio que permite a los grupos de arquitectos de la nube y de TI central definir un conjunto repetible de recursos de Azure que implementa y cumple los estándares de la organización, sus requisitos y sus patrones. Los planos técnicos son una manera declarativa de organizar la implementación de varias plantillas de recursos y de otros artefactos como asignaciones de roles, directivas, plantillas del Administrador de recursos de Azure y grupos de recursos. Azure Blueprint permite a los equipos de desarrollo aprovisionar y crear rápidamente nuevos entornos sabiendo que se crean cumpliendo los estándares organizativos y que contienen un conjunto de componentes integrados, como las redes, para acelerar el desarrollo y la entrega.

En comparación con las plantillas de Resource Manager, un plano técnico es un paquete que reúne cada uno de los tipos de artefactos y permite componer y crear la versión de ese paquete, incluso mediante una canalización CI/CD. Además, la relación entre la definición del plano técnico y su asignación permanece, lo que permite un seguimiento mejorado y la auditoría de las implementaciones. Los planos técnicos también pueden actualizar varias suscripciones que se rigen por el mismo plano técnico.

En comparación con Azure Policy, un plano técnico es un paquete para crear conjuntos muy específicos de estándares, patrones y requisitos relacionados con la implementación de los servicios en la nube de Azure, la seguridad y el diseño que se pueden reutilizar para garantizar la coherencia y el cumplimiento normativo. Por otro lado, una directiva es un sistema de denegación explícita y permisos predeterminados que se centra en las propiedades de recursos durante su implementación y para los recursos ya existentes. Admite la gobernanza de la nube al validar que los recursos de una suscripción cumplen los requisitos y estándares.

## Unidad 11
### Diseño de un plan de administración de suscripciones de Azure

El diseño de un plan de administración de suscripciones de Azure se basa en la gestión del acceso a sus suscripciones y recursos en Azure. Cuando se registra en Azure, se crea un inquilino de Azure Active Directory (AD) para usted, que representa su cuenta y se utiliza para administrar el acceso a sus suscripciones y recursos. Si quiere dar acceso a otros usuarios a sus suscripciones o recursos, deberá invitarlos a unirse al inquilino. Además, puede crear suscripciones adicionales para evitar alcanzar los límites de suscripción, crear entornos independientes para facturación y seguridad, o aislar los datos por motivos de cumplimiento.

Para publicar API a través de API Management, es común obtener acceso a esas API mediante claves de suscripción. Los desarrolladores que necesitan consumir las API publicadas pueden obtener suscripciones sin necesidad de la aprobación de los publicadores de API. Además, API Management admite mecanismos adicionales para obtener acceso a las API, como OAuth 2.0, certificados de cliente y listas de direcciones IP permitidas. Las directivas de Azure encapsulan funciones comunes de API Management, como las de control de acceso, protección, transformación y almacenamiento en caché.

Para transferir la propiedad de facturación de una suscripción de Azure, se necesita ser un administrador de facturación o un administrador de cuenta autorizado para administrar la facturación de una cuenta. Los administradores de la empresa pueden transferir la propiedad de facturación de las suscripciones entre cuentas en un contrato Enterprise (EA). Para identificar las cuentas de las que es administrador de facturación, se deben seguir los pasos indicados en la página Administración de costos + facturación en Azure Portal.

***


## Asignaciones de roles de RBAC de Azure

### Ubicación de la hoja Control de acceso

1. Acceda a Azure Portal y seleccione un grupo de recursos. Tome nota del grupo de recursos que usa.
2. Seleccione la hoja Control de acceso (IAM).
3. Esta hoja estará disponible para muchos recursos diferentes para que pueda controlar el acceso.

### Revisión de permisos de rol.

1. Haga clic en la pestaña Roles (parte superior).
2. Seleccione el rol que quiera de la lista haciendo clic en el cuadro asociado situado junto al nombre del rol.
3. Haga clic en el vínculo Ver debajo de la columna Detalles en el extremo derecho de la página.
4. Se muestra la vista Permisos, incluidas tres columnas, que muestran, de izquierda a derecha Tipo (por ejemplo, Otros, Lectura, Escritura y Eliminación), Permisos y Descripción.
5. Cierre la hoja Control de acceso (IAM).

## Administración de bloqueos de recursos

1. En el Portal, vaya al grupo de recursos.
2. En la sección Configuración, haga clic en Bloqueos y, a continuación, haga clic en + Agregar.
3. Analice los distintos tipos de bloqueos y aplique los bloqueos en distintos niveles.
4. Cree un nuevo bloqueo con un Tipo de bloqueo de Eliminar.
5. En la hoja Información general, haga clic en Eliminar grupo de recursos. Escriba el nombre del grupo de recursos y haga clic en Aceptar.
6. Debería recibir un mensaje de error que indica que el grupo de recursos está bloqueado y no se puede eliminar.
7. Agregue una cuenta de almacenamiento al grupo de recursos.
8. Una vez creada la cuenta de almacenamiento, intente eliminarla.
9. Recibirá un mensaje de error que indica que el recurso o su elemento primario tiene un bloqueo de eliminación.
10. Revisa cómo hereda la cuenta de almacenamiento el bloqueo del elemento primario y no se puede eliminar.
11. Vuelva a la hoja del grupo de recursos y, en la Configuración, haga clic en Bloqueos.
12. Desplácese hasta la derecha y haga clic en el vínculo Eliminar situado a la derecha del bloqueo.
13. Vuelva a la cuenta de almacenamiento y confirme que ahora puede eliminar el recurso.
***