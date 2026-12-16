# Cómo preparar tu libro de gobernanza de agentes de software

**Software Agent Governance · v0.1.0** genera un documento editable para que tu equipo acuerde qué trabajo delega, qué revisa y en qué condiciones puede continuar un agente.

## Primer uso

1. Abre [SKILL.md](../skills/software-agent-governance/SKILL.md) y copia desde el título «Software Agent Governance» hasta el final. Pega el texto en un chat autorizado. Si tu agente admite Agent Skills, también puedes [descargar el ZIP](../dist/software-agent-governance-v0.1.0.zip) y descomprimir la carpeta en su directorio de skills.
2. Añade el mensaje de ejemplo o sustituye sus detalles por los de tu equipo. Describe los permisos con palabras. Evita adjuntar código privado, credenciales o información real de clientes.
3. Responde a las preguntas que puedas. Si prefieres empezar con información incompleta, pide un borrador directo.
4. Guarda la respuesta como documento de trabajo. Revisa cada propuesta con los responsables y comprueba por separado qué restricciones están implantadas en las herramientas.

## Mensaje para copiar

```text
Aplica software-agent-governance y redacta directamente el primer libro de
gobernanza de Sala, una aplicación de reserva de salas. Queremos impedir
que dos reservas confirmadas ocupen la misma sala a la misma hora.

Un agente redacta requisitos y propone diseños. Otro puede editar su rama,
ejecutar pruebas aisladas con datos ficticios y abrir solicitudes de cambio.
Producto aprueba los requisitos. El equipo técnico aprueba el diseño y
revisa el código. Solo las personas pueden integrar y desplegar.
Los agentes no pueden acceder a producción ni a datos reales.
Deja pendientes las decisiones que falten.
```

## Ejemplo de resultado

### Libro de gobernanza de agentes de software — Sala

**Borrador para revisión** · Versión interna, fecha y responsable por definir.

#### 1. Propósito y alcance

**Declarado por el equipo.** El sistema debe evitar reservas confirmadas simultáneas para la misma sala. El agente de análisis redacta requisitos y diseños. El de desarrollo prepara código y pruebas. Los agentes quedan fuera de producción.

**Propuesta.** Utilizar la prevención de reservas duplicadas como primer caso para revisar el reparto de responsabilidades.

#### 2. Tareas, permisos y entregables

Las tareas y los límites proceden del equipo. Los entregables y criterios de aceptación son propuestas.

| Tarea | Entrada necesaria | Acción y límite | Entregable | Criterio de aceptación | Quién revisa o aprueba |
| --- | --- | --- | --- | --- | --- |
| Especificar | Objetivo de reserva única | Análisis redacta sin cerrar dudas de negocio | Requisito R1 y casos límite | Distingue coincidencia total, solapamiento parcial y horarios contiguos | Producto aprueba |
| Diseñar | R1 aprobado | Análisis propone opciones | Decisión D1 | Explica qué ocurre si dos solicitudes llegan a la vez | Equipo técnico aprueba |
| Programar | R1 y D1 aprobados | Desarrollo edita su rama y abre una solicitud de cambio | Cambio C1 vinculado a D1 | El cambio se limita a la regla acordada e incluye pruebas | Equipo técnico revisa |
| Probar | C1 y escenarios de R1 | Desarrollo ejecuta pruebas aisladas | Informe P1 con resultados | Dos solicitudes simultáneas para la misma franja producen una sola confirmación | Revisor de pruebas por designar |

#### 3. Reglas de autonomía y protección de datos

- **Autonomía declarada.** Análisis prepara propuestas. Desarrollo trabaja en su rama, ejecuta pruebas aisladas con datos ficticios y puede solicitar revisión.
- **Aprobación previa propuesta.** Esperar a que Producto valide R1 para cerrar D1 y a que el equipo técnico apruebe D1 para comenzar C1.
- **Exclusiones declaradas.** Ningún agente integra, despliega, consulta producción ni utiliza datos reales.
- **Control propuesto.** Comprobar los permisos efectivos de cada agente. Un comentario en una solicitud de cambio no puede ampliar su alcance. El agente autor no aprueba su trabajo.

#### 4. Flujo de trabajo y evidencias

**Ejemplo ficticio propuesto.** R1 exige que, ante dos peticiones para la sala A de 10 a 11, solo una quede confirmada. D1 compara comprobar la disponibilidad antes de guardar con hacer que la comprobación y la reserva se ejecuten como una operación indivisible. La primera opción podría permitir que ambas solicitudes vieran la sala libre.

Tras la aprobación humana de D1, C1 implementaría la opción elegida. P1 enviaría las dos solicitudes simultáneamente y comprobaría tanto las respuestas como las reservas guardadas. **La prueba está propuesta y pendiente de ejecución.**

Registrar en la solicitud de cambio los enlaces a R1, D1, C1 y P1, la revisión del código probado, el resultado y la decisión del revisor. El equipo técnico puede devolver el cambio si falta evidencia.

#### 5. Paradas, incidentes y recuperación

**Propuesta.** Si P1 produce dos confirmaciones, detener el avance hacia la integración, avisar al equipo técnico y reanudar la revisión cuando exista una corrección y una nueva ejecución documentada que cumpla R1. Si el cambio ya se integró, solicitar a la persona autorizada que valore su reversión o corrección. El procedimiento de recuperación está pendiente de confirmar.

#### 6. Decisiones pendientes y revisión

| Pregunta | Rol propuesto | Evidencia para cerrarla |
| --- | --- | --- |
| ¿Puede empezar una reserva justo cuando termina otra? | Producto | Caso límite aceptado en R1 |
| ¿Quién valida P1 y quién puede integrar? | Responsable técnico | Asignación documentada y permisos comprobados |
| ¿Cómo se recupera una versión anterior? | Operaciones | Procedimiento ensayado en un entorno de prueba |

Revisar el libro cuando cambien los agentes, sus permisos o los entornos. Registrar al aprobarlo la versión, la fecha, el alcance y la persona responsable. Este borrador no concede permisos ni certifica el cumplimiento de normas.

---

[Volver al proyecto](../README.md) · [Consultar las pruebas](../tests/gobernanza-agentes.md)
