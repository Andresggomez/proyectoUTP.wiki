# Habilitación de la seguridad de contenedores

## Introducción

Los contenedores son una excelente opción para ejecutar aplicaciones en Azure. Esos contenedores, al igual que las máquinas virtuales, necesitan bloquearse para proteger sus datos y su empresa. Use las herramientas de contenedor de Azure integradas para proteger las soluciones basadas en contenedores.

### Escenario
Un ingeniero de seguridad usa Azure Container Instances, Container Registry y los controles de acceso para proteger los contenedores; trabajará en tareas como:

1. Implementar contenedores desde Container Registry en Azure Container Instances.
2. Usar RBAC y acceso condicional para controlar el acceso.
3. Usar la arquitectura, el almacenamiento y el diseño de red adecuados para optimizar la seguridad de los contenedores.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

* Definir las herramientas de seguridad disponibles para contenedores en Azure
* Configurar la seguridad de contenedores y servicios de Kubernetes
* Bloquear los recursos de red, almacenamiento e identidad conectados a sus contenedores
* Implementar RBAC para controlar el acceso a los contenedores
***

## Unidad 2
### Exploración de contenedores
Un contenedor es una forma aislada y ligera de ejecutar una aplicación en el sistema operativo host. Los contenedores comparten el kernel del sistema operativo, pero obtienen una vista aislada y virtualizada del sistema. Los contenedores se basan en imágenes base que contienen los archivos del sistema necesarios para la ejecución de la aplicación en modo de usuario. Docker es una herramienta esencial para trabajar con contenedores en Windows y se compone del motor de Docker y el cliente de Docker.

Los contenedores requieren menos recursos que las máquinas virtuales y son fáciles de implementar, lo que permite una mayor densidad de servicios en la misma unidad de hardware y, por tanto, una reducción de costos. Sin embargo, tienen menos aislamiento que las máquinas virtuales y no proporcionan un límite de seguridad fuerte.

Las características de los contenedores incluyen el aislamiento ligero del host y otros contenedores, la ejecución de la parte del modo de usuario de un sistema operativo y la capacidad de personalizar el sistema operativo para contener solo los servicios necesarios. Los contenedores se implementan mediante Docker y se pueden personalizar con diferentes opciones de almacenamiento persistente y redes. Además, los orquestadores, como Azure Kubernetes Service, pueden proporcionar tolerancia a errores al volver a crear rápidamente los contenedores que se ejecutan en un nodo del clúster en caso de un fallo en el mismo.
***

## Unidad 3
### Configuración de la seguridad de Azure Container Instances
El módulo "Configuración de la seguridad de Azure Container Instances" se enfoca en las recomendaciones de seguridad que deben ser implementadas en Azure Container Instances (ACI) para optimizar la seguridad de los contenedores. Se recomienda usar un registro privado para almacenar y recuperar las imágenes de los contenedores. Azure Container Registry es un servicio que admite autenticación basada en la entidad de servicio a través de Azure Active Directory y permite la integración con Microsoft Defender for Cloud para analizar automáticamente las imágenes de Linux en un registro.

También es importante proteger las credenciales necesarias para los inicios de sesión o el acceso a las API, como contraseñas o tokens, y usar la administración de vulnerabilidades para detectar y resolver problemas de seguridad antes de que se conviertan en problemas graves. Además, es esencial supervisar y evitar el uso de imágenes de contenedor no aprobadas para reducir la superficie de ataque y controlar el flujo de imágenes de contenedor en el entorno de desarrollo. La firma o creación de huellas digitales para imágenes puede generar una cadena de custodia que permita rastrear el uso de una imagen específica en su entorno.
***

## Unidad 4
### Administración de la seguridad para Azure Container Instances (ACI)
Incluye características que ofrecen tiempos de inicio rápidos, acceso a contenedores a través de una dirección IP y un nombre de dominio completo, implementación de contenedores desde DockerHub o Azure Container Registry, seguridad a nivel de hipervisor, tamaños personalizados, almacenamiento persistente y facturación flexible. 

También es compatible con contenedores de Windows y Linux, y la programación de grupos con varios contenedores que comparten una máquina host, la red local, el almacenamiento y el ciclo de vida. La característica de implementación de red virtual de Azure Container Instances permite la implementación de instancias de contenedor en una red virtual de Azure.
***

## Unidad 5
### Exploración de Azure Container Registry (ACR)
Azure Container Registry es un servicio que permite a los usuarios almacenar y distribuir imágenes de contenedores, incluyendo formatos de imagen de la Open Container Initiative. Proporciona características avanzadas de seguridad, como la autenticación y control de acceso basado en roles, y también la posibilidad de integrar Microsoft Defender para la nube para examinar imágenes. 

Los usuarios pueden supervisar la actividad y el acceso de los usuarios mediante la solución de supervisión de contenedores de Log Analytics, que permite ver y administrar los hosts de contenedor de Docker y Windows en una sola ubicación. En general, los contenedores permiten una mayor eficiencia en el uso de recursos, flexibilidad, coherencia, implementación continua y menores costos, lo que los convierte en una herramienta valiosa para las organizaciones.
***

## Unidad 6
### Habilitación de la autenticación de Azure Container Registry
En este artículo se habla sobre las diferentes opciones de autenticación disponibles en Azure Container Registry. Las opciones recomendadas son la autenticación mediante una entidad de servicio de Azure Active Directory (Azure AD) para una autenticación desatendida, o la autenticación individual mediante una identidad de AD para inserción y extracción interactivas por parte de desarrolladores y evaluadores. 

También se explica cómo iniciar sesión con Azure AD mediante el comando az acr login de la CLI de Azure y cómo las credenciales se almacenan en caché para los siguientes comandos de Docker. Además, se describen los diferentes roles disponibles para un Registro de contenedor, incluyendo AcrPull, AcrPush y Propietario, así como la cuenta de administrador que puede ser habilitada y administrada en Azure Portal o mediante la CLI de Azure.
***

## Unidad 6
### Revisión de Azure Kubernetes Service (AKS)
El Azure Kubernetes Service (AKS) es un servicio de Kubernetes administrado que simplifica la administración e implementación de aplicaciones basadas en contenedores. Kubernetes es una plataforma de rápida evolución que administra aplicaciones basadas en contenedores y sus componentes de red y almacenamiento asociados. AKS reduce la complejidad de las principales tareas de administración e implementación, incluida la coordinación de actualizaciones. 

Un clúster de Kubernetes se divide en dos componentes: los nodos del plano de control y los nodos que ejecutan las cargas de trabajo de la aplicación. AKS es completamente administrado, ofrece IP pública y FQDN (opción de IP privada), acceso con RBAC o Azure AD, implementación de contenedores, contenedores de escalado dinámico, automatización de las actualizaciones graduales y de las reversiones de contenedores, y administración del almacenamiento, el tráfico de red y la información confidencial.
***

## Unidad 8
### Implementación de una arquitectura de Azure Kubernetes Service
Este módulo de estudio trata sobre la implementación de una arquitectura de Azure Kubernetes Service (AKS). La arquitectura de clústeres de Kubernetes es un conjunto de recomendaciones de diseño para implementar contenedores en una configuración segura y administrada. Al crear un clúster de AKS, se configura automáticamente un patrón de clúster, que incluye los componentes principales de Kubernetes, como kube-apiserver, etcd, kube-scheduler y kube-controller-manager. 

AKS proporciona un patrón de clúster de un solo inquilino, lo que implica que no es necesario configurar componentes como un almacén de alta disponibilidad, pero también implica que no se puede acceder directamente al patrón del clúster. Los nodos consisten en una máquina virtual (VM) de Azure que ejecuta los componentes del nodo de Kubernetes y el entorno de ejecución del contenedor. 

El tamaño de la máquina virtual de Azure para los nodos define el número de CPU, la cantidad de memoria y el tamaño y tipo de almacenamiento disponible. También puede escalar horizontalmente el número de nodos del clúster de AKS para satisfacer la demanda. Si tiene que utilizar un sistema operativo de host diferente, otro entorno de ejecución del contenedor o incluir paquetes personalizados, puede implementar su propio clúster de Kubernetes mediante aks-engine.
***

## Unidad 9
### Configuración de redes de Azure Kubernetes Service
En resumen, Azure Kubernetes Service (AKS) proporciona una capa de abstracción para la red virtual de Kubernetes, permitiendo que los nodos de Kubernetes estén conectados a una red virtual y proporcionen conectividad de entrada y salida para los pods. Los servicios de Kubernetes agrupan lógicamente los pods para permitir el acceso directo mediante una dirección IP o nombre DNS y en un puerto específico. Los tipos de servicio disponibles incluyen la dirección IP de clúster, NodePort, LoadBalancer y ExternalName.

Para controlar qué componentes pueden comunicarse entre sí en un clúster de AKS, se puede utilizar la característica Directiva de red de Kubernetes para definir las reglas de tráfico de entrada y salida entre pods. Además, al crear un equilibrador de carga de Kubernetes, se crea y configura automáticamente el recurso de equilibrador de carga de Azure subyacente y se configuran las reglas de los grupos de seguridad de red de Azure correspondientes para permitir el enrutamiento de aplicaciones HTTP.
***

## Unidad 10
### Implementación del almacenamiento de Azure Container Service
El módulo de estudio "Implementación del almacenamiento de Azure Container Service" aborda la necesidad de almacenamiento y recuperación de datos en las aplicaciones que se ejecutan en Azure Kubernetes Service (AKS). Para abordar este problema, se pueden utilizar diferentes enfoques, entre los cuales se encuentra el uso de volúmenes que permiten almacenar, recuperar y conservar datos entre pods y a lo largo del ciclo de vida de la aplicación.

Existen dos tipos de volúmenes de datos que se pueden usar: Azure Disks y Azure Files. El primero se utiliza para crear un recurso DataDisk de Kubernetes que se monta como ReadWriteOnce y solo está disponible para un único pod, mientras que el segundo se utiliza para montar un recurso compartido de SMB 3.0 respaldado por una cuenta de Azure Storage en los pods y permite compartir datos entre varios nodos y pods.

Los volúmenes que se definen y se crean como parte del ciclo de vida del pod solo existen hasta que se elimina este, por lo que si se requiere que el almacenamiento se conserve, se puede utilizar un volumen persistente. Este tipo de volumen es un recurso de almacenamiento creado y administrado por la API de Kubernetes, que puede existir más allá de la duración de un pod individual.

Para proporcionar el volumen PersistentVolume, se pueden usar Azure Disks o Azure Files, y la elección dependerá de la necesidad de acceso simultáneo a los datos o al nivel de rendimiento. Además, es posible crear una clase StorageClass para definir niveles de almacenamiento diferentes, como Premium y Estándar, y controlar el comportamiento del recurso de almacenamiento subyacente de Azure cuando se elimina el pod y el volumen persistente puede dejar de ser necesario.

En AKS, se crean dos clases StorageClass iniciales: default, que usa el almacenamiento estándar de Azure para crear un disco administrado y managed-premium, que utiliza el almacenamiento Premium de Azure para crear un disco administrado. Si no se especifica ninguna clase StorageClass para un volumen persistente, se usa el valor de StorageClass predeterminado.

Por último, una notificación PersistentVolumeClaim solicita almacenamiento en disco o archivo de una clase StorageClass, un modo de acceso y un tamaño determinados. El servidor de API de Kubernetes puede aprovisionar dinámicamente el recurso de almacenamiento subyacente de Azure si no hay ningún recurso disponible.
***

## Unidad 11
### Protección de la autenticación en Azure Kubernetes Service con Active Directory
En este artículo se discute la protección de la autenticación en Azure Kubernetes Service (AKS) mediante el uso de Azure Active Directory (AD). Se menciona que, mediante el control de acceso basado en rol (RBAC), se pueden conceder a los usuarios o grupos acceso solo a los recursos que necesitan. Además, se explica que una de las principales formas de autenticarse en Kubernetes es mediante una cuenta de servicio, que existe en la API de Kubernetes y está administrada por esta. Las credenciales de las cuentas de servicio se almacenan como secretos de Kubernetes que usan los pods autorizados para comunicarse con el servidor de API.

Se explica que Kubernetes no proporciona una solución de administración de identidades donde se almacenan contraseñas y cuentas de usuario normales, y que se pueden integrar soluciones de identidad externas en Kubernetes. En el caso de los clústeres de AKS, se menciona que se puede integrar Azure AD para mejorar la seguridad de los clústeres.

Se explica que con los clústeres de AKS integrados en Azure AD, se puede conceder a los usuarios o grupos acceso a los recursos de Kubernetes de un espacio de nombres o del clúster. Para obtener un contexto de configuración de kubectl, un usuario puede ejecutar el comando az aks get-credentials. Cuando un usuario interactúa con el clúster de AKS con kubectl, se le pide que inicie sesión con sus credenciales de Azure AD.

Por último, se menciona que la autenticación de Azure AD en los clústeres de AKS utiliza OpenID Connect, una capa de identidad que se basa en el protocolo OAuth 2.0, y que OAuth 2.0 define los mecanismos para obtener y utilizar tokens de acceso para acceder a recursos protegidos, mientras que OpenID Connect implementa la autenticación como una extensión del proceso de autorización de OAuth 2.0.

***
## Unidad 12
### Administración del acceso a Azure Kubernetes Service mediante controles de acceso basado en rol de Azure
Este artículo describe cómo administrar el acceso a los recursos de Azure Kubernetes Service (AKS) mediante controles de acceso basado en rol (RBAC) de Azure. Con RBAC, los permisos se definen como roles y se asignan a un usuario o grupo para un ámbito determinado, que puede ser un recurso individual, un grupo de recursos o en toda la suscripción. Los roles de Kubernetes se utilizan para conceder permisos en un espacio de nombres, mientras que los ClusterRoles se aplican a los recursos de todo el clúster. Los enlaces de roles se utilizan para asignar roles a un espacio de nombres determinado, y los ClusterRoleBindings para aplicar roles en todo el clúster.

Los secretos de Kubernetes se utilizan para insertar datos confidenciales en pods, como credenciales de acceso o claves. Los secretos se almacenan en un espacio de nombres determinado y solo son accesibles para los pods del mismo espacio de nombres. Se recomienda no incluir información confidencial en el manifiesto YAML del servicio y, en su lugar, solicitar el secreto almacenado en el servidor de API de Kubernetes como parte del manifiesto YAML.

Para contenedores de Windows, los secretos se escriben en texto no cifrado en el volumen del nodo, lo que requiere el uso de ACL de archivo para proteger la ubicación del archivo de secretos y el cifrado de nivel de volumen mediante BitLocker.
***