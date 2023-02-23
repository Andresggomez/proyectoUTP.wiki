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




| Rol integrado |  Acción  * | NotActions *|
| --------- | --------- | --------- |
| Propietario (se permiten todas las acciones) |  "*" | |
| Colaborador (se permiten todas las acciones, excepto escribir o eliminar asignaciones de roles) |  "*" | Microsoft.Authorization/*/Delete, ‎Microsoft.Authorization/*/Write, Microsoft.Authorization/elevateAccess/Action‎|
| Lector (se permiten todas las acciones de lectura) |  */read | |
