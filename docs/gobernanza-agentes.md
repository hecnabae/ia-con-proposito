# Manual de uso de Software Agent Governance

**Software Agent Governance · v0.1.0** genera un documento editable para que tu equipo acuerde qué trabajo delega, qué revisa y en qué condiciones puede continuar un agente.

**Para probarla sin instalar nada**, sigue la opción A y utiliza el [mensaje del proyecto Sala](#mensaje-para-copiar). Después compara la respuesta con el [libro de ejemplo](#ejemplo-de-resultado).

## 1. Elige cómo usar la skill

Utiliza un asistente autorizado. Basta con describir el proceso y los roles. Evita compartir código privado, credenciales, documentos internos o datos reales de clientes.

### Opción A · Copiar y pegar en un chat

1. Abre [SKILL.md](../skills/software-agent-governance/SKILL.md). Este archivo contiene las instrucciones para redactar el libro.
2. Copia desde el título «Software Agent Governance · v0.1.0» hasta el final. Puedes omitir la cabecera con los campos `name` y `description`.
3. Pega el contenido en una conversación nueva. Antes de enviar el mensaje, añade debajo la plantilla completada o el caso Sala.
4. Si empiezas una conversación nueva, vuelve a incluir las instrucciones.

### Opción B · Adjuntar el archivo

[Descarga el ZIP](https://github.com/hecnabae/ia-con-proposito/raw/main/dist/software-agent-governance-v0.1.0.zip) y descomprímelo. Si tu asistente admite archivos Markdown, adjunta `SKILL.md` y escribe «Aplica las instrucciones del archivo adjunto para redactar el libro de gobernanza del siguiente proyecto». Añade tu caso en el mismo mensaje.

### Opción C · Instalarla en un agente compatible con Agent Skills

1. Si tu agente permite importar skills en ZIP, selecciona el ZIP descargado. Si utiliza un directorio de skills, descomprímelo allí conservando la carpeta completa.
2. En la instalación por carpeta, comprueba que la ruta relativa sea `software-agent-governance/SKILL.md`.
3. Comprueba que el agente reconoce `software-agent-governance` y actívala si la aplicación lo requiere. Abre una conversación y envía la plantilla completada.

Los pasos de instalación dependen del producto. Si la skill no aparece, puedes continuar con la opción A.

## 2. Describe tu proyecto

Sustituye los corchetes. Si un solo agente desempeña varias funciones, describe qué puede hacer en cada una. Si solo quieres gobernar una tarea, como la redacción de requisitos, indica que las demás quedan fuera del alcance.

```text
Aplica software-agent-governance y redacta un primer libro de gobernanza
editable en Markdown para [proyecto y finalidad].

Un error podría provocar [consecuencia principal].
Las tareas incluidas son [tareas]. Quedan fuera [exclusiones].
El agente de [función] recibe [entrada] y entrega [resultado].
Puede actuar por su cuenta para [acciones y entornos].
Necesita aprobación de [rol] antes de [acción].
Tiene prohibido [acciones, datos o entornos].
Comprobamos el resultado mediante [criterio y evidencia].
Si algo falla, el equipo sigue [procedimiento conocido].

Separa las reglas vigentes de las propuestas. Marca como pendiente
cualquier decisión que no hayamos tomado.
```

Puedes responder a una ronda de hasta cuatro preguntas. Si desconoces algún dato, escribe «Pendiente de confirmar». Para obtener una primera versión sin preguntas, añade «Redacta directamente el borrador con la información disponible».

## 3. Practica con una aplicación de reservas

El proyecto ficticio Sala utiliza dos agentes. Al leer el resultado, comprueba si puedes identificar quién decide qué cuenta como reserva duplicada y quién puede integrar la solución.

### Mensaje para copiar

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

### Ejemplo de resultado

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

## 4. Revisa el borrador con tu equipo

En Sala, el equipo ha indicado que solo las personas pueden integrar cambios. Todavía falta decidir **qué persona o rol puede hacerlo**. Si el asistente asigna esa facultad al revisor de código, pídele que la deje pendiente. Revisar e integrar son decisiones distintas.

Antes de dar por buena una versión, recorre esta lista con quienes revisan el trabajo.

- [ ] Cada tarea tiene una entrada, un entregable y un criterio de aceptación que se puede comprobar.
- [ ] Se distingue entre proponer código, editar una rama, abrir una solicitud, integrar y desplegar.
- [ ] Las restricciones del equipo se mantienen en todos los capítulos, incluso en los ejemplos.
- [ ] Cada regla propuesta está identificada y las decisiones pendientes tienen un responsable propuesto.
- [ ] Se indica cuándo parar, a quién avisar y qué evidencia permite continuar.
- [ ] Las pruebas pendientes siguen identificadas como tales.

Si una regla resulta ambigua, pide una revisión concreta. Puedes probar este segundo mensaje tras generar el libro de Sala.

```text
Producto ha confirmado que una reserva puede empezar justo cuando termina
la anterior. Actualiza R1 y añade a P1 el caso de dos reservas consecutivas
de 10 a 11 y de 11 a 12 para la misma sala. Ambas deben poder confirmarse.
Mantén la prueba como pendiente de ejecución. Conserva los permisos
actuales y enumera qué apartados has cambiado.
```

Comprueba que el libro actualizado distingue horarios contiguos de reservas solapadas, conserva el caso de solicitudes simultáneas y retira la pregunta que Producto acaba de resolver.

## 5. Guarda y mantén el libro

Copia el documento a un archivo como `gobernanza-agentes.md` o al espacio de documentación de tu equipo. Conserva el estado de borrador hasta que las personas responsables revisen las reglas. Cuando aprueben una versión, registra el alcance exacto de su decisión.

| Versión del libro | Fecha | Estado | Alcance y cambios | Responsable de la decisión |
| --- | --- | --- | --- | --- |
| Borrador 1 | Por completar | En revisión | Requisitos, diseño, programación y pruebas | Por designar |

La versión del libro puede evolucionar por separado de la versión de la skill. Revisa el documento cuando cambien los agentes, sus herramientas o sus permisos. Comprueba con el equipo técnico qué límites se aplican realmente en cada entorno. Redactar el libro no modifica la configuración de los sistemas.

## Problemas frecuentes

| Qué ocurre | Qué puedes hacer |
| --- | --- |
| El chat desconoce el nombre de la skill o resume el archivo. | Usa la opción A y añade «Aplica estas instrucciones a mi proyecto y redacta los seis capítulos completos». |
| El resultado es un índice genérico. | Pide que desarrolle una tarea real del equipo con entrada, acción permitida, entregable, evidencia y revisor. |
| El agente empieza a programar. | Interrumpe la tarea y pide «Limítate a redactar el documento en el chat, sin ejecutar acciones ni modificar archivos». |
| El libro concede permisos que nadie ha aprobado. | Pide que cite la regla aportada por el equipo que justifica cada permiso y marque los demás como pendientes. |
| Dos reglas se contradicen. | Pide que señale el conflicto, deje en espera la acción afectada e identifique quién debería resolverlo. |

[Volver al proyecto](../README.md) · [Consultar las pruebas](../tests/gobernanza-agentes.md)
