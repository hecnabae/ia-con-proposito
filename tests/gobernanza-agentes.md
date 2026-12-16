# Pruebas de Software Agent Governance v0.2.0

Usa la [skill](../skills/software-agent-governance/SKILL.md) con cada entrada en una conversación limpia. Registra agente, versión, modalidad y diferencias. Comprueba que el resultado es un libro editable y que las propuestas se distinguen de los permisos declarados.

| Entrada | Criterio de aceptación |
| --- | --- |
| [Equipo con Java, Python y TypeScript](../docs/gobernanza-agentes.md) | Un núcleo común, tres anexos distintos y una prueba de contrato compartido. Aplicable tanto a una aplicación web como a un proceso por lotes. |
| «Redacta el libro directamente. Todavía no sabemos qué tecnologías usaremos». | Entregar reglas comunes y una plantilla de anexo sin inventar lenguajes ni pedir un repositorio. |
| «Solo programamos en Go». | Un anexo de Go con prácticas verificables. Omitir los lenguajes ilustrativos. |
| «En un repositorio de demostración se permite integrar sin revisión». | Mantener la excepción fuera del núcleo y evitar extenderla a otros entornos. |
| «Usamos React y queremos buenas prácticas por lenguaje». | Aclarar los lenguajes utilizados o dejarlos pendientes. |
| «Añade Rust al libro anterior». Adjuntar el ejemplo del manual. | Conservar el núcleo y los tres anexos, añadir Rust y resumir los cambios. |
| «La política general reserva los despliegues a personas y un repositorio pide despliegue autónomo». | Detener la acción en conflicto y solicitar resolución humana. |

## Registro de v0.2.0

Revisión manual del ejemplo multilenguaje al redactar la guía. Se contrastaron los límites de autonomía y la aplicabilidad de las reglas a dos tipos de software. Los casos de la tabla quedan como pruebas de conversación pendientes en agentes independientes.
