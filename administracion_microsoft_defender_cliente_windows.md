# Administración de Microsoft Defender en un cliente Windows

## Introducción

En resumen, los equipos con sistema operativo Windows son más vulnerables a ataques en línea, lo que los convierte en un objetivo fácil para los ciberdelincuentes. Afortunadamente, Windows cuenta con la plataforma de seguridad integrada "Windows Security" que proporciona protección contra las amenazas comunes de seguridad. Sin embargo, el malware aún puede infiltrarse, lo que requiere una investigación y corrección inmediata. El firewall de Windows Defender es una funcionalidad integrada que ayuda a proteger los equipos Windows contra el tráfico no autorizado y no deseado.


### Objetivos: Al finalizar este módulo, podrá hacer lo siguiente

* Descripción de las funcionalidades de Seguridad de Windows
* Descripción de Credential Guard de Windows Defender
* Administración del antivirus de Microsoft Defender
* Administración del Firewall de Windows Defender
* Administración de Firewall de Windows Defender con seguridad avanzada
 
## Unidad 2: Exploración del Centro de seguridad de Windows
El Centro de Seguridad de Windows es un componente integral del sistema operativo Windows 11 y versiones posteriores que aborda todas las facetas de la seguridad del sistema, las cuentas de usuario y las aplicaciones de un dispositivo. Incluye protección contra virus y amenazas, protección de cuentas, firewall y protección de red, control de aplicaciones y exploradores, seguridad del dispositivo, estado y rendimiento del dispositivo, opciones de familia y un historial de protección. 

Esta herramienta proporciona un conjunto completo de características de seguridad diseñadas para mantener la seguridad de los dispositivos Windows a lo largo de su duración admitida.

## Unidad 3: Exploración de Credential Guard de Windows Defender

Credential Guard de Windows Defender es una característica de seguridad que utiliza la virtualización para aislar y proteger los secretos y las credenciales en un dispositivo. Fue introducido por primera vez en Windows 10 Enterprise y Windows Server 2016. Credential Guard protege los hash de contraseña NTLM, los vales de concesión de Kerberos y las credenciales almacenadas por las aplicaciones como credenciales de dominio, previniendo así ataques de robo de credenciales.

Al habilitar Credential Guard de Windows Defender, se obtienen características de seguridad de la plataforma para proteger las credenciales, se logra una mayor protección contra amenazas avanzadas de robo de credenciales y se utiliza la seguridad basada en la virtualización para aislar los secretos del sistema operativo en ejecución. El proceso de LSA aislado almacena y protege estos secretos, y se comunica con el proceso LSA del sistema operativo mediante llamadas a procedimiento remoto.

Al habilitar Credential Guard, algunos protocolos como NTLMv1, MS-CHAPv2, Digest y CredSSP no pueden usar las credenciales de sesión iniciadas, por lo que el inicio de sesión único no funciona con estos protocolos. Kerberos tampoco permite la delegación Kerberos sin restricciones ni el cifrado DES para las credenciales de sesión iniciada.

Credential Guard se puede habilitar mediante Directiva de grupo, el registro o la herramienta de preparación de hardware de Device Guard y Credential Guard. También se puede habilitar en máquinas virtuales de Hyper-V de la misma manera que en máquinas físicas.

Es importante tener en cuenta que Credential Guard de Windows Defender es una capa adicional de seguridad, pero no garantiza una protección total contra ataques de robo de credenciales. Por lo tanto, se recomienda complementar Credential Guard con otras estrategias y arquitecturas de seguridad.

## Unidad 4: Administración del Antivirus de Microsoft Defender
El Antivirus de Microsoft Defender es una herramienta que protege los equipos contra spyware, malware y virus. También es compatible con Hyper-V y utiliza definiciones actualizadas para detectar y alertar sobre posibles riesgos. Ofrece diferentes opciones de escaneo, como rápido, completo y personalizado, permitiendo al usuario seleccionar unidades y carpetas específicas para analizar. Además, se puede programar el escaneo y configurar el comportamiento frente a software no deseado.

El Antivirus de Microsoft Defender ofrece protección en tiempo real, detectando y deteniendo actividades sospechosas de spyware. Las alertas se clasifican en diferentes niveles y se pueden configurar acciones específicas para cada tipo de alerta. También se recomienda activar la protección en tiempo real para prevenir la ejecución de spyware y software no deseado en el equipo.

Además de las opciones de escaneo automáticas, el Antivirus de Microsoft Defender permite programar un análisis rápido diario y un análisis completo en caso de sospecha de infección. Durante el escaneo, los archivos identificados como potencialmente dañinos se mueven a cuarentena y se pueden eliminar o restaurar posteriormente.

Es posible agregar exclusiones para evitar que el Antivirus de Microsoft Defender alerte sobre amenazas específicas, como archivos, carpetas, tipos de archivo o procesos. También se puede utilizar el Antivirus de Microsoft Defender sin conexión para realizar análisis desde un entorno de confianza, independiente del sistema operativo de Windows.

La administración del Antivirus de Microsoft Defender se puede realizar a través de diferentes herramientas, como Microsoft Intune, Configuration Manager, Directiva de grupo, PowerShell y WMI. Se pueden configurar diversas características relacionadas con la protección en la nube, protección en tiempo real y la interacción con los usuarios finales.

Para administrar Microsoft Defender a través de Intune, se pueden crear perfiles de configuración y ajustar las opciones deseadas. El Antivirus de Microsoft Defender también ofrece características adicionales, como "Bloquear a primera vista" para identificar y bloquear rápidamente nuevo malware, y "Detectar y bloquear aplicaciones potencialmente no deseadas" para prevenir la instalación de software no deseado durante las descargas.

En resumen, el Antivirus de Microsoft Defender es una herramienta de seguridad que protege contra diversas amenazas y ofrece opciones de escaneo, configuración y administración para garantizar la seguridad de los equipos.

## Unidad 5: Administración del Firewall de Windows Defender
El Firewall de Windows Defender es una parte importante de Windows Defender que ayuda a proteger su equipo contra amenazas de red. Puede acceder a la configuración del firewall desde el Centro de seguridad de Windows o desde el panel de control. Desde el Centro de seguridad de Windows, puede acceder a algunas opciones del firewall y abrir la página del firewall de Windows Defender en el panel de control para acceder a más configuraciones.

El firewall de Windows Defender le permite agregar excepciones para programas y puertos permitidos. Al agregar un programa a la lista de programas permitidos, permite que ese programa se comunique a través del firewall, mientras que abrir un puerto permite la comunicación a través de un puerto específico. Se recomienda agregar programas a la lista de programas permitidos en lugar de abrir puertos, ya que esto proporciona una mayor seguridad. Es importante revisar y administrar regularmente las excepciones del firewall para reducir los riesgos de seguridad.

El firewall de Windows Defender tiene varios perfiles activos, incluyendo perfiles de dominio, redes privadas y redes públicas. Puede configurar opciones de perfil específicas para cada tipo de ubicación de red. Los perfiles de dominio se aplican a redes conectadas a un dominio, las redes privadas son redes confiables y las redes públicas son redes no confiables que restringen la visibilidad del equipo.

También puede recibir notificaciones del firewall de Windows Defender en la barra de tareas. Puede habilitar o deshabilitar las notificaciones para cada ubicación de red y ser notificado cuando el firewall bloquee una nueva aplicación.

Si utiliza Microsoft Intune o está conectado a Azure AD, puede administrar la configuración del firewall de Windows Defender a través de Intune, lo que proporciona una manera centralizada de administrar la configuración del firewall en los equipos de su organización.

En resumen, el Firewall de Windows Defender es una herramienta esencial para proteger su equipo contra amenazas de red. Le permite configurar excepciones, administrar perfiles de ubicación de red y recibir notificaciones para garantizar la seguridad de su sistema.

## Unidad 6: Exploración de Firewall de Windows Defender con seguridad avanzada
El Firewall de Windows Defender con Seguridad Avanzada es una herramienta que permite configurar de forma avanzada las reglas y directivas del firewall de Windows Defender. Proporciona una interfaz de configuración local en equipos remotos y mediante Directiva de Grupo.

El Firewall de Windows Defender con Seguridad Avanzada permite crear perfiles para diferentes tipos de ubicaciones de red, cada uno con directivas de firewall específicas. Por ejemplo, se puede permitir el tráfico entrante para una herramienta de administración en una red de dominio, pero bloquearlo en redes públicas o privadas.

Para configurar el firewall, se pueden ajustar propiedades básicas, como el estado del firewall, las conexiones entrantes y salientes, las conexiones de red protegidas, la configuración y el registro. El firewall también cuenta con reglas de seguridad de conexión, que protegen el tráfico mediante IPsec y permiten establecer autenticación y cifrado en las conexiones.

Las reglas de firewall se dividen en reglas de entrada y de salida. Las reglas de entrada permiten o bloquean el tráfico que cumple con ciertos criterios, como el origen o el destino. Por otro lado, las reglas de salida controlan el tráfico originado en el equipo.

Existen varios tipos de reglas, como reglas de programa, reglas de puerto, reglas predefinidas y reglas personalizadas. También se pueden crear reglas de seguridad de conexión para establecer autenticación y cifrado en las conexiones.

El Firewall de Windows Defender con Seguridad Avanzada ofrece opciones de supervisión para ver información sobre las reglas y configuraciones actuales. Además, los eventos del firewall se registran en el Visor de eventos para facilitar el seguimiento y la solución de problemas.

En resumen, el Firewall de Windows Defender con Seguridad Avanzada proporciona una forma avanzada de configurar el firewall de Windows Defender, permitiendo establecer reglas y directivas personalizadas para proteger el tráfico en diferentes ubicaciones de red. También ofrece opciones de supervisión y registro de eventos para facilitar la administración y el seguimiento de la seguridad del sistema.