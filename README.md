# AI-DLC

## Contexto

AI-DLC es una metodología propuesta por AWS que busca replantear el ciclo de vida del desarrollo de software, pasando de un enfoque asistido por inteligencia artificial a uno impulsado por ella, manteniendo la supervisión y responsabilidad humana.

## Principales conceptos

- **AI-Assisted a AI-Driven:** pasar de utilizar la IA para tareas específicas a integrarla activamente en la planificación, diseño, implementación y validación del software.
- **Invertir la dirección de la conversación:** siguiendo la analogía de Google Maps, el humano define el destino, la IA propone la ruta y el humano supervisa y decide.
- **Iteraciones rápidas:** sustituir los ciclos largos de desarrollo por Bolts, buscando obtener resultados y retroalimentación en horas o días.
- **Enriquecimiento progresivo del contexto:** reutilizar el conocimiento generado durante cada etapa, permitiendo regresar a fases anteriores para corregir decisiones y mejorar los resultados.
- **Fortalecimiento de la ingeniería:** reforzar los conocimientos de arquitectura, patrones de diseño, seguridad y calidad para evaluar correctamente las soluciones generadas por IA.

## Framework AI-DLC

| Fase | Conceptos principales |
|---|---|
| Inception | Intent: objetivo de negocio. Unit: unidad de trabajo cohesiva. |
| Construction | Bolts: iteraciones de diseño, código y pruebas. Aplicación de DDD para modelar el dominio. |
| Operations | Deployment Units, despliegue, monitorización y mantenimiento. |
| Mob (transversal) | Colaboración y validación continua entre el equipo humano y la IA. |

### Rituales Mob

- **Mob Elaboration:** definición y refinamiento de requerimientos.
- **Mob Construction:** coordinación del diseño y construcción.
- **Mob Programming:** implementación colaborativa.
- **Mob Testing:** ejecución y validación de pruebas.

## Escenarios de aplicación

- **Green Field:** desarrollo de sistemas desde cero, con mayor libertad para definir tecnologías y arquitectura.
- **Brown Field:** desarrollo sobre sistemas existentes, utilizando ingeniería inversa para comprender su funcionamiento antes de realizar modificaciones.

## ¿Cuándo utilizar cada alternativa?

| Alternativa | Caso de aplicación |
|---|---|
| Scrum | Coordinación de equipos y planificación de objetivos de producto. |
| Kanban | Mantenimiento, soporte y flujo continuo de tareas. |
| AI-Assisted | Tareas específicas donde el desarrollador mantiene la dirección del proceso. |
| AI-DLC | Proyectos que permitan aprovechar la IA durante todo el ciclo de desarrollo mediante iteraciones rápidas. |
| Híbrida | Combinación de la automatización mediante IA con las prácticas tradicionales de organización y control. |

La incorporación de IA no implica abandonar las metodologías tradicionales. Es importante conservar aquellas prácticas que aportan valor, como las historias de usuario, los criterios de aceptación, la gestión de riesgos y las pruebas.

La metodología debe adaptarse a las necesidades del proyecto, aprovechando las capacidades de la IA sin perder los fundamentos de la ingeniería de software ni el control humano.
