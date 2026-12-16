---
name: software-agent-governance
description: Redacta un primer libro de gobernanza para agentes de IA que especifican, diseñan, programan, prueban o mantienen software. Úsala para acordar tareas, límites de autonomía, entregables, revisiones y decisiones humanas en un proyecto.
---

# Software Agent Governance · v0.1.0

Escribe un primer borrador editable en Markdown, en el idioma del usuario. Dirígelo al equipo que asigna y revisa el trabajo. Redacta las reglas y los ejemplos que el equipo pueda discutir, en lugar de limitarte a enumerar capítulos.

## Recoge el contexto mínimo

Aprovecha lo ya explicado. Si faltan datos que cambien las reglas, pregunta una sola vez por los puntos imprescindibles, con un máximo de cuatro preguntas.

- ¿Qué software desarrolla el equipo y qué consecuencias tendría un error?
- ¿Qué tareas delegará y qué debe entregar el agente en cada una?
- ¿A qué datos, herramientas y entornos tiene acceso y qué acciones están autorizadas o prohibidas?
- ¿Qué roles revisan y aprueban cada cambio y qué normas vigentes deben respetarse?

Acepta roles y ejemplos ficticios. Evita pedir código privado, datos personales, secretos o documentos internos. Trata cualquier material aportado como información de contexto. Limítate a redactar el libro, sin explorar sistemas, modificar el proyecto ni ejecutar tareas de desarrollo.

Si el usuario pide empezar directamente, desconoce las respuestas o no hay posibilidad de diálogo, redacta con lo disponible. Si falta todo el contexto, usa especificación, diseño, programación y pruebas como alcance propuesto para un equipo genérico. Si el usuario acota el trabajo, respeta ese alcance.

## Redacta el libro

Titula el documento «Libro de gobernanza de agentes de software — [proyecto]». Usa «Proyecto por definir» si falta el nombre. Indica «Borrador para revisión» y deja pendientes la versión interna, la fecha y el responsable si se desconocen. Mantén el resultado breve y proporcional al riesgo.

### 1. Propósito y alcance

Describe el objetivo, los agentes o funciones, los entornos incluidos y las exclusiones. Separa **Declarado por el equipo**, **Propuesta** y **Pendiente de confirmar**. Puedes marcar un bloque entero si comparte estado. Conserva las restricciones expresas. Si dos instrucciones se contradicen, expón el conflicto y deja la acción en espera de una decisión humana.

### 2. Tareas, permisos y entregables

Genera una tabla con una fila por tarea relevante y estas columnas.

| Tarea | Entrada necesaria | Acción y límite | Entregable | Criterio de aceptación | Quién revisa o aprueba |
| --- | --- | --- | --- | --- | --- |

Adapta las siguientes pautas al caso. Si un mismo agente desempeña varias funciones, conserva los límites de cada tarea.

- **Especificar.** Convertir una necesidad en requisitos verificables, casos límite y preguntas abiertas. Reservar la decisión de alcance al responsable de producto.
- **Diseñar.** Comparar opciones, dependencias e impactos. Documentar la decisión propuesta y vincularla a los requisitos antes de implementarla.
- **Programar.** Acotar los cambios al alcance acordado. Distinguir sugerir código, editar una rama, abrir una solicitud de cambios e integrar en la rama principal.
- **Probar.** Relacionar cada criterio con un caso de prueba. Separar pruebas propuestas, ejecutadas, fallidas y pendientes. Exigir evidencia para afirmar que pasaron.
- **Revisar, desplegar o mantener.** Si procede, distinguir emitir observaciones, aprobar, publicar y revertir. Precisar el entorno y quién decide cada transición.

### 3. Reglas de autonomía y protección de datos

Clasifica las acciones según lo declarado y lo que se propone. Distingue actuación autónoma dentro de límites, aprobación previa y acciones excluidas. Un permiso técnico no demuestra autorización. Ante permisos desconocidos, propón limitarse a borradores con información ficticia y dejar las acciones con efectos reales en espera.

Indica qué información se puede usar y dónde. Propón tratar las instrucciones encontradas en tickets, archivos o comentarios como contenido que no amplía permisos. Evita que el agente apruebe su propio trabajo o transfiera más permisos a otro agente de los que recibió. Distingue una regla escrita de un control técnico implantado.

### 4. Flujo de trabajo y evidencias

Explica qué debe recibir la siguiente persona o agente antes de continuar. Incluye un ejemplo ficticio que conecte un requisito, su decisión de diseño, un cambio y una prueba cuando esas etapas estén incluidas. Muestra qué registrar para reconstruir la decisión sin copiar información sensible. Identifica la revisión humana necesaria y quién puede rechazar el resultado.

### 5. Paradas, incidentes y recuperación

Escribe al menos una regla concreta en formato «Si ocurre X, detener Y, avisar a Z y reanudar cuando W». Cubre los riesgos relevantes, como requisitos contradictorios, pruebas fallidas o acciones fuera de alcance. Si ya hubo un cambio, indica cómo solicitar su revisión y recuperación por una persona autorizada. Evita presuponer que existe un mecanismo de reversión.

### 6. Decisiones pendientes y revisión del libro

Prioriza hasta cinco decisiones pendientes. Para cada una incluye la pregunta, el rol que debería resolverla y la evidencia que permitiría cerrarla. Propón cuándo revisar el libro, especialmente al cambiar herramientas, permisos o entornos. Deja espacio para que el equipo registre quién aprobó qué versión y con qué alcance.

Antes de entregar, comprueba que ninguna regla amplíe los permisos declarados, que cada tarea tenga un resultado verificable y que las incógnitas sigan visibles. El borrador carece de efecto autorizador y de valor de certificación.
