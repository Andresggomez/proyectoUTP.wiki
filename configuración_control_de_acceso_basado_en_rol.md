# Configuración del control de acceso basado en rol

## Introducción

### Escenario
Proteger los recursos de Azure, como máquinas virtuales, sitios web, redes y almacenamiento, es una función crítica para cualquier organización que use la nube. Su compañía quiere asegurarse de que los datos y recursos estén protegidos, pero también conceder a sus empleados y asociados el acceso que necesitan para realizar sus tareas.

Decide usar el control de acceso basado en roles. Debe asegurarse de que los recursos estén protegidos sin que eso impida que los usuarios puedan acceder a aquellos que necesiten.

### Objetivos de aprendizaje. En este módulo, aprenderá a lo siguiente:

- Identificar las características y los casos de uso para el control de acceso basado en roles.
- Enumerar y crear definiciones de roles.
- Cree asignaciones de roles.
- Identificar las diferencias entre el control de acceso basado en roles de Azure y los roles de Azure Active Directory.
- Administrar el acceso a las suscripciones mediante el control de acceso basado en roles.
- Revisar los roles integrados del control de acceso basado en roles de Azure.
***

## Unidad 2 
### Implementación del control de acceso basado en roles

La administración de acceso de los recursos en la nube es crucial para cualquier organización que utilice la nube. 

Azure RBAC es un sistema de autorización basado en Azure Resource Manager que proporciona administración detallada del acceso a los recursos de Azure. Con los roles de Azure, se pueden asignar permisos específicos a entidades de seguridad, como usuarios, grupos o identidades administradas, en un ámbito determinado, como un grupo de recursos o una suscripción. 

Es importante planear cuidadosamente la estrategia de control de acceso para asegurarse de que los usuarios solo tengan acceso a los recursos y las acciones que necesitan para realizar su trabajo. Se recomienda asignar el mínimo nivel de privilegios necesario para cada usuario.

### Conceptos
- **Entidad de seguridad.** Objeto que representa un elemento que solicita acceso a los recursos. Ejemplos: usuario, grupo, entidad de servicio o identidad administrada

- **Definición de roles.** Colección de permisos en la que se enumeran las operaciones que se pueden realizar. Ejemplos: Lector, Colaborador, Propietario o Administrador de acceso de usuario

- **Ámbito.** Límite para el nivel de acceso solicitado. Ejemplos: grupo de administración, suscripción, grupo de recursos o recurso

- **Asignación.** Asociación de una definición de roles a una entidad de seguridad en un ámbito determinado. Los usuarios pueden conceder el acceso descrito en una definición de roles mediante la creación de una asignación. Actualmente, las asignaciones de denegación son de solo lectura y únicamente Azure puede establecerlas.
***

## Unidad 3
### Creación de una definición de roles

Cada rol es un conjunto de propiedades definido en un archivo JSON. Por ejemplo, Actions, NotActions. y DataActions.

En el siguiente ejemplo, el rol Propietario corresponde a todas las acciones (asterisco), ninguna acción denegada y todos (/) los ámbitos.

**_PowerShell_**

```
Name: Owner
ID: 8e3af657-a8ff-443c-a75c-2fe8c4bcb65
IsCustom: False
Description: Manage everything, including access to resources
Actions: {*}
NotActions: {}
AssignableScopes: {/}
```

### Actions y NotActions

Las propiedades Actions y NotActions se pueden adaptar para conceder y denegar los permisos exactos que necesita. En esta tabla se definen los roles Propietario, Colaborador y Lector.




| Rol integrado |  Acción | NotActions |
| --------- | --------- | --------- |
| Propietario (se permiten todas las acciones) |  * | |
| Colaborador (se permiten todas las acciones, excepto escribir o eliminar asignaciones de roles) |  * | Microsoft.Authorization/*/Delete, <br>‎Microsoft.Authorization/*/Write, <br>Microsoft.Authorization/elevateAccess/Action‎|
| Lector (se permiten todas las acciones de lectura) |  */read | |


Definición del ámbito del rol
Después de definir las propiedades Actions y NotActions, debe definir el ámbito del rol.

La propiedad AssignableScopes del rol especifica el ámbito del rol. El ámbito puede ser suscripciones, grupos de recursos o recursos.
```
* /subscriptions/[subscription id]
* /subscriptions/[subscription id]/resourceGroups/[resource group name]
* /subscriptions/[subscription id]/resourceGroups/[resource group name]/[resource]
```

### Ejemplo 1 Poner un rol disponible para su asignación en dos suscripciones

```
“/subscriptions/c276fc76-9cd4-44c9-99a7-4fd71546436e”, “/subscriptions/e91d47c4-76f3-4271-a796-21b4ecfe3624”
```

### Ejemplo 2 Hace que un rol esté disponible para la asignación solo en el grupo de recursos de red.
```
“/subscriptions/c276fc76-9cd4-44c9-99a7-4fd71546436e/resourceGroups/Network”
```

## Unidad 4
### Crear una asignación de rol

Una asignación de roles es el proceso de establecer el ámbito de una definición de roles para un usuario, un grupo, una entidad de servicio o identidad administrada. El propósito de la asignación de roles es conceder acceso. El acceso se revoca quitando una asignación de roles.
***

## Unidad 5
### Comparación de los roles de Azure con los roles de Azure Active Directory

El artículo describe los roles de administrador en Azure y Azure Active Directory (Azure AD). Inicialmente, solo había tres roles de administrador en Azure, pero luego se agregó el control de acceso basado en roles (RBAC) de Azure para una administración más detallada. 

RBAC incluye muchos roles integrados y le permite crear sus propios roles personalizados. Además, hay varios roles de administrador de Azure AD para administrar recursos de Azure AD, como usuarios, grupos y dominios. En términos generales, los roles de RBAC de Azure controlan los permisos para administrar recursos de Azure, mientras que los roles de administrador de Azure AD controlan los permisos para administrar recursos de Azure AD. 

Los roles de RBAC de Azure se pueden asignar en diferentes ámbitos, mientras que el ámbito de los roles de Azure AD está en el nivel de inquilino. La información de roles se puede acceder a través de varios medios, como Azure Portal, Azure PowerShell, Azure Resource Manager y API REST para los roles de RBAC de Azure, y el portal de administración de Azure, Microsoft Graph y PowerShell para los roles de Azure AD.

***

## Unidad 6
### Aplicación del control de acceso basado en roles

RBAC incluye muchos roles integrados, puede asignarse en distintos ámbitos y le permite crear sus propios roles personalizados. Para administrar recursos de Azure AD, como usuarios, grupos y dominios, hay varios roles de administrador de Azure AD.

En el diagrama siguiente se muestra en qué se diferencian los roles de administrador de Azure AD de los de Azure RBAC. Los roles de administrador de Azure AD se utilizan para administrar recursos en Azure AD como usuarios, grupos y dominios. Los roles de Azure RBAC proporcionan una administración de acceso más detallada a los recursos de Azure.

***

## Unidad 7 
### Determinación de los roles de control de acceso basado en roles

Azure incluye varios roles integrados que puede usar. Existen cuatro roles integrados fundamentales. Los tres primeros se aplican a todos los tipos de recursos.

- **Propietario.** Tiene acceso total a todos los recursos, incluido el derecho a delegar este acceso a otros. Al administrador de servicios y a los coadministradores se les asigna el rol Propietario en el ámbito de la suscripción.
- **Colaborador.** Puede crear y administrar todos los tipos de recursos de Azure, pero no puede conceder acceso a otros. 
- **Lector.** Puede ver los recursos existentes de Azure.
- **Administrador de acceso de usuario.** Permite administrar el acceso de usuario a los recursos de Azure.

### Otros aspectos que debe conocer

- Hay otros roles integrados. Por ejemplo, el rol Colaborador de máquina virtual permite al usuario crear y administrar máquinas virtuales.
- Si los roles integrados no satisfacen las necesidades específicas de su organización, puede crear sus propios roles personalizados.
- Los roles pueden conceder acceso a los datos de un objeto. Por ejemplo, si un usuario tiene acceso para leer datos de una cuenta de almacenamiento, podrá leer los blobs o mensajes de esa cuenta de almacenamiento.
***


