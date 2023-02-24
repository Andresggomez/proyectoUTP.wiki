# Configuración de Azure Policy


## Introducción

[Azure Policy](https://azure.microsoft.com/services/azure-policy/) es un servicio de Azure que permite crear, asignar y administrar directivas para controlar o auditar recursos. Dichas directivas aplican distintas reglas a las configuraciones de los recursos de modo que estas configuraciones sigan cumpliendo con los estándares corporativos. **Las directivas se aplican a los recursos mediante grupos de administración.**

La empresa quiere asegurarse de que cada departamento implementa los recursos correctamente. Es responsable de investigar cómo usar Azure Policy y grupos de administración para implementar medidas de cumplimiento.

### Objetivos de aprendizaje
. En este módulo aprenderá a:

- Cree grupos de administración destinados a directivas y presupuestos de gastos.

- Implemente Azure Policy con definiciones de directivas e iniciativas.

- Definir el ámbito de las directivas de Azure y determinar el cumplimiento.

***

## Unidad 2
### Creación de grupos de administración

Los grupos de administración de Azure proporcionan un nivel de ámbito y control por encima de las suscripciones en Azure, lo que permite a las organizaciones administrar el acceso, la directiva y el cumplimiento de manera más eficiente. 

Las características a tener en cuenta incluyen la colocación predeterminada de todas las suscripciones nuevas en el grupo raíz, la herencia automática de condiciones aplicadas a un grupo de administración en todas las suscripciones dentro de él, la posibilidad de crear jerarquías y grupos personalizados, la aplicación de directivas para controlar la herencia jerárquica de acceso y privilegios, la organización de suscripciones en grupos de administración para cumplir con reglas de cumplimiento y la posibilidad de utilizar los grupos de administración para informes de costos por departamento o escenarios empresariales específicos. 

Es importante tener en cuenta estos aspectos al utilizar los grupos de administración en Azure Policy para administrar las suscripciones.

### Crear en el portal de Azure grupo de administración raíz.

1. Inicie sesión en [Azure Portal](https://portal.azure.com/).
2. Seleccione Todos los servicios>Administración y gobernanza.
3. Seleccione Grupos de administración.
4. Seleccione + Agregar grupo de administración.
5. Deje la opción Crear nuevo seleccionada y rellene el campo del identificador del grupo de administración.
  - **El identificador de grupo de administración** es el identificador único de directorio que se usa para enviar comandos en este grupo de administración. Este identificador no es puede editar después de la creación, ya que se usa en todo el sistema de Azure para identificar este grupo. El [grupo de administración raíz](https://learn.microsoft.com/es-es/azure/governance/management-groups/overview#root-management-group-for-each-directory) se crea automáticamente con un ID que es el identificador de Azure Active Directory. Para el resto de grupos de administración, asigne un identificador único.
   - **El campo de nombre** para mostrar es el nombre que se muestra en Azure Portal. Un nombre para mostrar independiente es un campo opcional al crear el grupo de administración y se puede cambiar en cualquier momento.

6. Seleccione Guardar.
***

## Unidad 3
### Implementación de directivas de Azure

Azure Policy es un servicio de Azure que se utiliza para crear, asignar y administrar directivas en los recursos, lo que permite aplicar reglas y cumplimientos en el entorno de la nube. 

Las ventajas de Azure Policy incluyen la aplicación de reglas y cumplimientos, la capacidad de aplicar directivas a gran escala, la corrección en tiempo real y la implementación de tareas de gobernanza. Al usar Azure Policy, es importante considerar la implementación de recursos, las restricciones de ubicación, la aplicación de reglas y la realización de auditorías de inventario.
***

## Unidad 4
### Creación de directivas de Azure

Los administradores de Azure usan Azure Policy para crear directivas que definan convenciones para los recursos. Una definición de directiva describe las condiciones de cumplimiento de un recurso y las acciones que se deben completar cuando se cumplen las condiciones. Una o varias definiciones de directiva se agrupan en una definición de iniciativa, para controlar el ámbito de las directivas y evaluar el cumplimiento de los recursos.

### **Hay cuatro pasos básicos para crear y trabajar con definiciones de directiva en Azure Policy.**

- ###Paso 1: Creación de definiciones de directiva###
Una definición de directiva expresa una condición para evaluar y las acciones que se deben realizar cuando se cumple la condición. Puede crear definiciones de directiva propias, o bien elegir entre definiciones integradas en Azure Policy. Puede crear una definición de directiva para evitar que las máquinas virtuales de la organización se implementen, si se exponen a una dirección IP pública.

- ###Paso 2: Creación de una definición de iniciativa###
Una definición de iniciativa es un conjunto de definiciones de directiva que facilita el seguimiento del estado de cumplimiento del recurso para satisfacer un objetivo mayor. Puede crear definiciones de iniciativa propias, o bien usar las definiciones integradas en Azure Policy. Puede usar una definición de iniciativa para asegurarse de que los recursos cumplen las normativas de seguridad.

### - Paso 3: Ámbito de la definición de iniciativa
Azure Policy le permite controlar cómo se aplican las definiciones de iniciativa a los recursos de la organización. Puede limitar el ámbito de una definición de iniciativa a grupos de administración, suscripciones o grupos de recursos concretos.

- ### Paso 4: Determinación del cumplimiento
Una vez que se asigna una definición de iniciativa, puede evaluar el estado de cumplimiento de todos los recursos. Los recursos individuales, los grupos de recursos y las suscripciones de un ámbito se pueden excluir del efecto de las reglas de directiva. Las exclusiones se controlan individualmente para cada asignación.
***

## Unidad 5
### Creación de definiciones de directiva

Azure Policy ofrece definiciones de directivas integradas para ayudarle a configurar rápidamente las condiciones de control de los recursos. Además de las directivas integradas, también puede crear definiciones propias o importarlas desde otros orígenes.

Acceso a definiciones de directiva integradas
Puede ordenar la [lista de definiciones integradas](https://learn.microsoft.com/es-es/azure/governance/policy/samples/built-in-policies) por categoría para buscar directivas que satisfagan las necesidades empresariales.

Adición de nuevas definiciones de directiva
Si no encuentra una directiva integrada que satisfaga las necesidades empresariales, puede agregar una definición o crearla. Las definiciones de directiva también se pueden importar en Azure Policy desde [GitHub](https://github.com/Azure/azure-policy/tree/master/samples). Las nuevas definiciones de directiva se agregan al repositorio de ejemplos casi a diario.

***

## Unidad 6
### Creación de una definición de iniciativa

Después de determinar las definiciones de directiva, el siguiente paso consiste en crear una definición de iniciativa para las directivas. 

Una definición de iniciativa tiene una o varias definiciones de directiva. Un ejemplo de uso de definiciones de iniciativa es asegurarse de que los recursos cumplen las normativas de seguridad.

Adición de una nueva definición de iniciativa

Al crear una definición de iniciativa, asegúrese de que la definición usa el formato JSON específico requerido por Azure. Para más información, vea [Estructura de la definición de iniciativa de Azure Policy](https://learn.microsoft.com/es-es/azure/governance/policy/concepts/initiative-definition-structure).

Se pueden usar las definiciones de iniciativas integradas en Azure Policy para aplicar directivas y cumplir con los estándares de cumplimiento y seguridad de la organización. Se mencionan algunos ejemplos de iniciativas integradas, como : 
- "Auditar las máquinas con configuración de seguridad de contraseña no segura" para evaluar la configuración de seguridad de contraseña en los recursos. - "Configurar máquinas Windows para ejecutar el agente de Azure Monitor y asociarlas a una regla de recopilación de datos" para supervisar y proteger las máquinas virtuales.
- "ISO 27001:2013" para aplicar directivas para un subconjunto de controles ISO 27001:2013. También se destaca la posibilidad de ordenar las iniciativas integradas por categoría para encontrar las definiciones adecuadas para la organización.
***

## Unidad 7
### Ámbito de la definición de iniciativa

Después de crear la definición de la iniciativa, el siguiente paso consiste en asignar la iniciativa para establecer el ámbito de las directivas. El ámbito determina qué recursos o agrupación de recursos se ven afectados por las condiciones de las directivas.

Para establecer el ámbito, seleccione las suscripciones afectadas. Como opción, también puede elegir los grupos de recursos afectados.
***

## Unidad 8
### Determinación del cumplimiento

Ha definido las directivas, ha creado la definición de iniciativa y ha asignado las directivas a los recursos afectados. El último paso consiste en evaluar el estado de cumplimiento de los recursos con ámbito.

Las condiciones de la directiva se evalúan en función de los recursos con ámbito existentes. Aunque en Azure Portal no se muestra la lógica de evaluación, se muestran los resultados del estado de cumplimiento. El resultado del estado de cumplimiento puede ser compatible o no compatible.
***