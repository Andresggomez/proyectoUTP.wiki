# Creación de usuarios y grupos de Azure en Azure Active Directory


## Introducción

Para facilitar la colaboración de los equipos en el sitio web, crearemos cuentas de invitado en Azure Active Directory para la organización de diseño externa.

### Objetivos de aprendizaje. Al término de este módulo, podrá:

- Agregar usuarios a Azure Active Directory
- Administrar el acceso a recursos y aplicaciones con grupos de Azure Active Directory
- Conceder acceso a usuarios invitados en Azure Active Directory de negocio a negocio (B2B)
***

## Unidad 2
### ¿Qué son las cuentas de usuario en Azure Active Directory?

Las cuentas de usuario en Azure Active Directory son un componente fundamental para la gestión de la identidad y el acceso. En Azure AD, cada usuario tiene concedidos una serie de permisos predeterminados que incluyen su tipo de usuario, asignaciones de roles y propiedad de objetos individuales. Existen diferentes tipos de cuentas de usuario en Azure AD que proporcionan diferentes niveles de acceso. Los administradores tienen el mayor nivel de acceso, seguidos por los usuarios miembros y, finalmente, los usuarios invitados con el nivel de acceso más restringido.

Azure AD utiliza permisos y roles para controlar los derechos de acceso que se conceden a un usuario o a un grupo. Los roles de administrador conceden a los usuarios un acceso con privilegios elevados para controlar quién tiene permiso para hacer cada cosa. Se pueden asignar roles de administrador que permiten a un usuario, entre otras cosas, crear o editar usuarios, asignar roles administrativos a otros, restablecer contraseñas de usuario y administrar licencias de usuario.

Una cuenta de usuario miembro es un miembro nativo de la organización de Azure AD que tiene un conjunto de permisos predeterminados, como poder administrar su información de perfil. Los usuarios invitados tienen permisos de organización de Azure AD restringidos y pueden iniciar sesión con su identidad profesional, educativa o social.

Se pueden agregar cuentas de usuario individuales mediante Azure Portal, Azure PowerShell o la CLI de Azure. También se pueden crear cuentas de usuarios miembros e invitados de forma masiva. La asignación correcta del tipo de rol a los usuarios es fundamental para mantener la privacidad y el cumplimiento de seguridad. Si se asigna un rol incorrecto al usuario equivocado, los permisos que se obtienen con ese rol pueden dar pie a que el usuario cause daños graves a una organización.

Azure CLI
```
# crear nuevo usuario
az ad user create
# borrar usuario
az ad user delete
```


PowerShell
```
# crear nuevo usuario
New-AzureADUser
# borrar usuario
Remove-AzADUser
```

invitados de forma masiva.

```
$invitations = import-csv c:\bulkinvite\invitations.csv

$messageInfo = New-Object Microsoft.Open.MSGraph.Model.InvitedUserMessageInfo

$messageInfo.customizedMessageBody = "Hello. You are invited to the Contoso organization."

foreach ($email in $invitations)
   {New-AzureADMSInvitation `
      -InvitedUserEmailAddress $email.InvitedUserEmailAddress `
      -InvitedUserDisplayName $email.Name `
      -InviteRedirectUrl https://myapps.microsoft.com `
      -InvitedUserMessageInfo $messageInfo `
      -SendInvitationMessage $true
   }
```


***

## Unidad 3

### **Creación de una organización de Azure Active Directory** ###

1. Cree una organización para incluir en ella todos los usuarios que va a crear en este ejercicio.

2. Inicie sesión en [Azure Portal](https://portal.azure.com/learn.docs.microsoft.com) con la misma cuenta que usamos para activar el espacio aislado.

3. En la página principal de Azure Portal, en Servicios de Azure, seleccione Crear un recurso.

En Crear un recurso, en el menú de la izquierda, en Categorías, seleccione Identidad. En Popular Azure services (Servicios populares de Azure), seleccione Crear bajo Azure Active Directory.

4. En la pestaña Aspectos básicos de Crear un inquilino, escriba el siguiente valor para la opción.

5. Seleccione Siguiente: Configuración y escriba los valores siguientes para cada opción.

6. Seleccione Siguiente: Review + create (Revisar y crear).

7. Una vez pasada la validación, seleccione Crear. Aparecerá el panel Ayúdenos a demostrar que no es un robot.

8. Escriba la coincidencia adecuada con la solicitud y seleccione Enviar. Espere a que la creación del inquilino se complete.

9. En el panel Help us prove you're not a robot (Ayúdenos a demostrar que no es un robot), seleccione el vínculo Click here to navigate to your new tenant: Contoso Marketing Company (Haga clic aquí para ir al nuevo inquilino: Contoso Marketing Company).


### Agregar un nuevo usuario
Ahora, vamos a crear una cuenta de usuario.

1. En la organización de Azure AD que ha creado, en el panel de menú izquierdo, bajo Administrar, seleccione Usuarios. Aparece el panel Todos los usuarios.

2. En la barra de menú superior, seleccione Nuevo usuario y, después, seleccione Crear nuevo usuario en la lista desplegable. Aparece el panel Nuevo usuario para Empresa.

3. Escriba los valores de identidad y contraseña

4. Seleccione Crear. El panel Todos los usuarios vuelve a aparecer para Empresa de marketing de Contoso: Azure Active Directory. Al hacerlo, el usuario se crea y se registra en la organización.

Active la casilla Mostrar contraseña y copie la contraseña en algún lugar donde pueda consultarla más adelante.
Seleccione Crear. El panel Todos los usuarios vuelve a aparecer para Empresa de marketing de Contoso: Azure Active Directory. Al hacerlo, el usuario se crea y se registra en la organización.

### Eliminación de un usuario ###
Podemos eliminar usuarios después de haberlos creado.

1. En la lista del panel Todos los usuarios para la organización de Azure AD, seleccione Chris Green.

2. En la barra de menús superior, seleccione Eliminar. Si no ve esta opción, seleccione Más.

3. Cuando se le pida que confirme la eliminación, seleccione Aceptar.

### Recuperación de un usuario eliminado
Los usuarios eliminados se pueden restaurar. Abra la lista de usuarios eliminados y restaure uno.

1. En el panel de menú izquierdo del panel Todos los usuarios para la organización de Azure AD, seleccione Usuarios eliminados. Se muestran todos los usuarios que se eliminaron en los últimos 30 días.

1. Seleccione Chris Green y, en la barra de menús superior, seleccione Restaurar usuarios.

3. Para confirmar, seleccione Aceptar. Vuelve a aparecer el panel Todos los usuarios.

4. Para constatar que la cuenta de Chris Green se ha recuperado, seleccione Todos los usuarios en el panel de menú izquierdo. Chris Green debería aparecer restaurado como usuario.
***

## Unidad 4
### Administración del acceso a recursos y aplicaciones con grupos de Azure Active Directory

En resumen, Azure Active Directory (Azure AD) permite administrar el acceso a recursos y aplicaciones mediante grupos de la organización. 
Se pueden utilizar roles de Azure AD y control de acceso basado en roles (RBAC) para administrar el acceso a recursos de Azure. Además, Azure AD permite asignar derechos de acceso a través de una asignación directa, asignación de grupos o asignación basada en reglas. La asignación basada en reglas permite determinar la pertenencia a un grupo en función de las propiedades de usuario o de dispositivo y puede automatizar la administración de la pertenencia a grupos.
***

## Unidad 5
### Adición de un nuevo grupo

1. Inicie sesión en [Azure Portal](https://portal.azure.com/learn.docs.microsoft.com).

2. Vaya a la instancia de Azure Active Directory que creó anteriormente en este módulo.

3. En el panel de menú izquierdo, en Administrar, seleccione Grupos. Aparece el panel Todos los grupos para su instancia de Azure AD.

4. En la barra de menús superior, seleccione Nuevo grupo. Aparece el panel Nuevo grupo.

5. Escriba los valores siguientes para cada opción.

6. Seleccione Crear. Aparecerá el panel Grupo | Todos los grupos, donde se incluye el nuevo grupo en la lista de grupos. Puede que tenga que actualizar para ver el nuevo grupo.

### Uso de la asignación directa para agregar un usuario a este grupo
Ahora, asignaremos miembros al grupo de desarrolladores.

1. Seleccione Developer group (Grupo de desarrolladores). Aparecerá el panel Developer group (Grupo de desarrolladores) de su grupo.

2. En el panel de menú izquierdo, en Administrar, seleccione Miembros. Aparecerá el panel Developer group (Grupo de desarrolladores) para su grupo de desarrolladores.

3. En la barra de menús superior, seleccione Agregar miembros.

Aparecerá el panel Agregar miembros.

4. Busque y seleccione Chris Green.

5. Elija Seleccionar. Veremos a este usuario en la lista de miembros directos del grupo de desarrolladores en el panel Miembros.

### Nuevo cambio del grupo a asignado
En el ejercicio siguiente, deberá asignar un usuario invitado al grupo de desarrolladores, por lo que cambiaremos el tipo de pertenencia nuevamente a Asignado.

1. Cambie el valor de Tipo de pertenencia a Asignado.

2. En la barra de menús superior, seleccione Guardar.
***

## Unidad 6
### Colaboración mediante cuentas de invitado y Azure Active Directory B2B

En resumen, Azure Active Directory (Azure AD) de negocio a negocio (B2B) permite que el equipo externo colabore con el equipo interno de manera fácil y segura, agregando personas de otras empresas al inquilino de Azure AD como usuarios invitados. Los usuarios externos pueden tener acceso temporal o restringido a los recursos de la organización y se puede invitar a usuarios de colaboración B2B a la organización, a un grupo o a una aplicación de Azure AD.

Con Azure AD B2B, no es necesario que la organización asuma la responsabilidad de administrar y autenticar las credenciales y las identidades de los asociados. Los asociados pueden colaborar con la organización aunque no tengan un departamento de TI y dar acceso a usuarios externos es mucho más fácil que en una federación. Además, con una colaboración B2B, los equipos externos obtienen acceso a los recursos con sus propias identidades en lugar de crear nuevas cuentas, como sucede en una federación.