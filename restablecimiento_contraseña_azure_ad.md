# Uso del autoservicio de restablecimiento de contraseña de Azure Active Directory para permitir a los usuarios restablecer sus contraseñas

## Introducción

Para que estos empleados vuelvan a ser productivos rápidamente y la carga de trabajo se reduzca, decidimos evaluar y configurar el autoservicio de restablecimiento de contraseña en Azure AD.

En este módulo, veremos cómo Azure admite esta característica y cómo podemos configurarla.

Al término de este módulo, sabremos configurar el autoservicio de restablecimiento de contraseña en Azure AD.

### Objetivos de aprendizaje. En este módulo, aprenderá a:

- Decidir si implementar el restablecimiento de contraseña de autoservicio
- Implementar el autoservicio de restablecimiento de contraseña para satisfacer sus necesidades
- Configurar el autoservicio de restablecimiento de contraseña para personalizar la experiencia

***

## Unidad 2
### ¿Qué es el autoservicio de restablecimiento de contraseña de Azure Active Directory?

El autoservicio de restablecimiento de contraseña (SSPR) de Azure Active Directory permite a los usuarios de una organización comercial restablecer sus propias contraseñas en caso de que las hayan olvidado o caducado, sin tener que contactar al departamento de soporte técnico. 

El portal de restablecimiento de contraseña lleva al usuario por una serie de pasos para confirmar su identidad y restablecer su contraseña. Existen seis métodos diferentes de autenticación de SSPR que el administrador puede elegir y habilitar para los usuarios:
- notificación en la aplicación móvil 
- código de la aplicación móvil
- correo electrónico
- teléfono móvil
- teléfono del trabajo
- preguntas de seguridad

Es posible especificar un número mínimo de métodos de autenticación que los usuarios deben configurar. SSPR reduce la carga de los administradores y mejora la productividad de los usuarios.
***


## Unidad 3
### Implementación del autoservicio de restablecimiento de contraseña de Azure AD

Para implementar el autoservicio de restablecimiento de contraseña (SSPR) en Azure Active Directory (Azure AD) de su organización hay que tener unos requisitos previos. Antes de empezar a configurar SSPR, necesitamos estos elementos:

- Una organización de Azure AD. Esta organización debe tener al menos una licencia de prueba habilitada.
- Una cuenta de Azure AD con privilegios de administrador global. La usaremos para configurar SSPR.
- Una cuenta de usuario no administrativo. La usaremos para comprobar SSPR. Es importante que esta cuenta no sea un administrador, ya que Azure AD impone más requisitos en las cuentas administrativas de SSPR. Este usuario, y todas las cuentas de usuario, deben tener una licencia válida para usar SSPR.
- Un grupo de seguridad con el que probar la configuración. La cuenta de usuario no administrativo debe ser miembro de este grupo. Usaremos este grupo de seguridad para limitar en qué usuarios implementaremos SSPR.


### Ámbito de la implementación de SSPR
Hay tres opciones de configuración en la propiedad Se habilitó el restablecimiento de contraseña del autoservicio:

- Deshabilitado: ningún usuario de la organización de Azure AD puede usar SSPR. Este es el valor predeterminado.
- Habilitado: todos los usuarios de la organización de Azure AD pueden usar SSPR.
- Seleccionado: solo los miembros del grupo de seguridad especificado pueden usar SSPR. 

Esto permite habilitar SSPR en un grupo de usuarios concreto, que puede probarlo y comprobar que funciona según lo previsto.

### Configuración de SSPR

Estos son los pasos de alto nivel para configurar SSPR.

1. En [Azure Portal](https://portal.azure.com/), vaya a Active Directory>Restablecimiento de contraseña.

2. Propiedades:
  - Habilite SSPR.
  - Puede habilitarlo para todos los usuarios de la organización de Azure AD o solo para determinados usuarios.
  - Para habilitarlo para determinados usuarios, debe especificar el grupo de seguridad. Los miembros de este grupo pueden usar SSPR.

3. Métodos de autenticación:
   - Elija si desea requerir uno o dos métodos de autenticación.
   - Elija los métodos de autenticación que los usuarios pueden usar.

4. Registro:
   - Especifique si los usuarios deben registrarse en SSPR la próxima vez que inicien sesión.
   - Especifique con qué frecuencia se va a pedir a los usuarios que vuelvan a confirmar su información de autenticación.

5. Notificaciones: Elija si se va a notificar a los usuarios y a los administradores los restablecimientos de contraseñas.

6. Personalización: Indique una dirección de correo electrónico o una dirección URL de página web donde los usuarios puedan obtener ayuda.

***

## Unidad 4
### Ejercicio: configurar el autoservicio de restablecimiento de contraseña, crea una organización AD, suscripción AZ, grupo, usuario, habilita SSPr

[Ver guía completa](https://learn.microsoft.com/es-es/training/modules/allow-users-reset-their-password/4-exercise-set-up-self-service-password-reset)
***

## Unidad 5
### Ejercicio: personalizar la información de marca de directorio

Aquí aprenderemos a configurar esta información de marca personalizada.

Para completar este ejercicio, debemos tener dos archivos de imagen:

- Una imagen de fondo de la página. Debe ser un archivo PNG o JPG de 1920 × 1080 píxeles y menos de 300 KB.
- Una imagen de logotipo de la compañía. Debe ser un archivo PNG o JPG de 280 × 60 píxeles y menos de 10 KB.

### Personalización de la información de marca de una organización de Azure AD

Vamos a usar Azure Active Directory (Azure AD) para configurar la información de marca personalizada.

1. Inicie sesión en [Azure Portal](https://portal.azure.com/learn.docs.microsoft.com) con la misma cuenta que ha usado para activar el espacio aislado.
2. Seleccione Azure Active Directory para ir a la organización de Azure AD. Si no está en la organización de Azure AD correcta, acceda al perfil de Azure en la esquina superior derecha y seleccione Cambiar el directorio para encontrar la organización.
3. En Administrar, seleccione Personalización de marca de empresa>Configurar.
4. Junto a Imagen de fondo de la página de inicio de sesión, seleccione Examinar. Seleccione la imagen de fondo de la página.
5. Junto a Logotipo del banner, seleccione Examinar. Seleccione la imagen del logotipo.
6. Seleccione Guardar.
***

## Limpieza

1. Elimine el usuario que creó en Azure AD. Vaya a Azure Active Directory>Administrar>Usuarios. Seleccione el usuario y haga clic en Eliminar. Seleccione Aceptar.
2. Elimine el usuario creado en Azure AD. Vaya a Azure Active Directory>Administrar>Grupos. Seleccione el grupo y haga clic en Eliminar. Seleccione Aceptar.
3. Desactive el autoservicio de restablecimiento de contraseña. Vaya a Azure Active Directory>Administrar>Restablecimiento de contraseña. En Se habilitó el restablecimiento de contraseña del autoservicio, haga clic en Ninguno. Seleccione Guardar.