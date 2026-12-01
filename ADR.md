# ADR-001: Incorporación de Notifications Aggregates en los seis Bounded Contexts existentes

- **Estado:** Aceptado
- **Fecha:** 2026-12-01
- **Proyecto:** RentBuild
- **Área:** Arquitectura de software
- **Decisión:** Implementar Notifications Aggregates dentro de los seis Bounded Contexts existentes, en lugar de crear un Bounded Context independiente para Notifications.

## 1. Contexto

Durante el desarrollo de RentBuild, el equipo identificó la necesidad de incorporar funcionalidades de notificaciones para informar a los usuarios sobre diferentes acontecimientos relacionados con las operaciones de la plataforma.

La arquitectura del proyecto ya se encontraba organizada en seis Bounded Contexts: IAM, Profiles, Inventory, Rentals, Maintenance y Subscriptions. Sin embargo, durante las primeras etapas del diseño y desarrollo no se consideró oportunamente la posibilidad de establecer un Bounded Context independiente para centralizar la gestión de las notificaciones.

Esta situación se identificó cuando el desarrollo del frontend y del backend ya presentaba un avance considerable. Los diferentes contextos contaban con estructuras, funcionalidades y mecanismos de integración implementados. Por ello, incorporar un nuevo Bounded Context en esa etapa habría requerido realizar modificaciones adicionales tanto en la arquitectura del backend como en la organización e integración de la Web Application.

Ante esta situación, el equipo evaluó cómo incorporar las notificaciones procurando mantener la estabilidad del código existente y cumplir con los objetivos establecidos para la entrega del proyecto.

## 2. Decisión

Se decidió implementar un **Notification Aggregate dentro de cada uno de los seis Bounded Contexts existentes: IAM, Profiles, Inventory, Rentals, Maintenance y Subscriptions**, en lugar de crear un nuevo Bounded Context denominado Notifications.

De esta manera, cada contexto puede gestionar las notificaciones relacionadas con sus propias operaciones y responsabilidades de negocio, manteniendo la organización actual de la arquitectura de RentBuild.

Esta decisión permitió incorporar las funcionalidades de notificación aprovechando las estructuras existentes, sin necesidad de introducir un nuevo contexto que requiriera una reorganización adicional de los componentes ya desarrollados.

## 3. Justificación

La principal razón de esta decisión fue el estado de avance del proyecto al momento de identificar que las notificaciones no habían sido consideradas como un Bounded Context independiente.

Durante las primeras etapas, el equipo se concentró en implementar los seis contextos principales y desarrollar los flujos funcionales de la Web Application. Como consecuencia, no se identificó oportunamente la conveniencia de separar las responsabilidades de notificación en un contexto propio.

Cuando se detectó esta situación, tanto el frontend como el backend ya contaban con una implementación considerable. Crear un nuevo Bounded Context habría implicado revisar y modificar diferentes partes del código, establecer nuevas relaciones entre los contextos, definir contratos de comunicación y adaptar los componentes del frontend para consumir los nuevos servicios.

Considerando el tiempo disponible para el desarrollo del curso de Aplicaciones Web y las funcionalidades que todavía debían completarse, el equipo consideró que realizar estos cambios podía representar un esfuerzo adicional considerable y generar riesgos de integración sobre componentes que ya se encontraban funcionando.

Por esta razón, se optó por incorporar los Notifications Aggregates en los seis Bounded Contexts existentes. Esta alternativa permitió aprovechar el trabajo previamente realizado, reducir la necesidad de refactorizar la arquitectura y avanzar con la implementación de las notificaciones sin alterar significativamente la estructura del proyecto.

La decisión también permitió mantener las responsabilidades de las notificaciones relacionadas con cada operación dentro del contexto correspondiente, facilitando su integración con las funcionalidades ya implementadas.

## 4. Alternativas consideradas

### Alternativa 1: Crear un Bounded Context independiente para Notifications

Consistía en implementar un nuevo contexto encargado de centralizar la gestión de todas las notificaciones de RentBuild.

Esta alternativa permitiría concentrar las responsabilidades relacionadas con las notificaciones en un único lugar y establecer una separación más clara respecto a los demás contextos. Sin embargo, su incorporación en una etapa avanzada habría requerido definir nuevas interfaces, contratos de comunicación, mecanismos de integración y modificaciones en el frontend y backend.

El equipo decidió no adoptar esta alternativa debido al esfuerzo adicional que habría representado y al riesgo de afectar funcionalidades que ya estaban implementadas.

### Alternativa 2: Incorporar Notifications Aggregates en los seis Bounded Contexts existentes

Consistía en implementar un Notification Aggregate dentro de IAM, Profiles, Inventory, Rentals, Maintenance y Subscriptions, permitiendo que cada contexto gestione las notificaciones relacionadas con sus propias operaciones.

Esta alternativa aprovechaba la arquitectura y el código existentes, evitando la creación de un nuevo contexto y reduciendo los cambios necesarios para integrar la funcionalidad.

El equipo seleccionó esta alternativa porque se ajustaba mejor al estado de avance del proyecto, al tiempo disponible y a los objetivos de la entrega.

## 5. Consecuencias

### Consecuencias positivas

- Se incorporaron funcionalidades de notificación en los seis Bounded Contexts existentes.
- Se aprovechó la estructura y el código que ya estaban desarrollados en el frontend y el backend.
- Se redujo la necesidad de realizar cambios importantes en la arquitectura existente.
- Se evitó agregar un nuevo contexto que requiriera mecanismos adicionales de integración.
- Se facilitó la incorporación de notificaciones relacionadas directamente con las operaciones de cada contexto.
- Se pudo continuar con el desarrollo de las funcionalidades previstas para RentBuild dentro del tiempo disponible.

### Consecuencias negativas

- La responsabilidad de gestionar las notificaciones queda distribuida entre los seis Bounded Contexts.
- Puede existir duplicación de estructuras y lógica relacionada con las notificaciones.
- La administración centralizada de preferencias, historiales y configuraciones de notificación puede resultar más compleja.
- Los cambios futuros en el comportamiento general de las notificaciones podrían requerir modificaciones en varios contextos.
- Mantener una experiencia uniforme de notificaciones puede requerir mayor coordinación entre los módulos.

## 6. Consideraciones futuras

Si RentBuild amplía sus funcionalidades de notificación o requiere una administración más centralizada, el equipo podrá evaluar la creación de un Bounded Context independiente para Notifications.

Esta evolución permitiría concentrar las responsabilidades comunes de notificación y establecer mecanismos de comunicación definidos con los demás contextos, evitando mantener lógica duplicada en diferentes módulos.

En ese escenario, sería necesario revisar los agregados existentes, definir las responsabilidades que pasarían al nuevo contexto y planificar una migración progresiva para no afectar las funcionalidades actuales.

Por el momento, se mantiene la decisión adoptada debido al estado actual de la implementación y a las restricciones de tiempo del proyecto académico.

## 7. Conclusión

El equipo decidió implementar Notifications Aggregates dentro de los seis Bounded Contexts existentes debido a que la necesidad de separar las notificaciones en un contexto independiente no fue identificada durante las primeras etapas del diseño.

Cuando se reconoció esta situación, el frontend y el backend ya presentaban un avance considerable, por lo que realizar una reorganización arquitectónica habría requerido tiempo adicional y podía generar inconvenientes en la integración de funcionalidades existentes.

Por ello, se optó por una solución que permitiera aprovechar el trabajo realizado y completar la implementación de las notificaciones dentro de los plazos establecidos para el curso de Aplicaciones Web.

Aunque esta decisión implica que la lógica de notificaciones se encuentre distribuida entre los diferentes contextos, permitió mantener la continuidad del desarrollo y cumplir con los objetivos de la entrega. Asimismo, se reconoce que una separación mediante un Bounded Context independiente podría evaluarse en futuras versiones de RentBuild, si el crecimiento de estas funcionalidades lo justifica.