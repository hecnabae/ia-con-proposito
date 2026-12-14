# Manual de uso de AI Governance Check

IA con Propósito · Edición gratuita · v0.1.0

Con esta guía podrás evaluar un uso concreto de IA antes de probarlo en tu organización. Al terminar tendrás un informe breve y una lista de comprobaciones para comentar con tu equipo.

**Para empezar en un chat, basta con copiar las instrucciones y añadir tu caso.** Si prefieres probar primero con un caso ficticio, usa el mensaje del [ejemplo guiado](#3-practica-con-un-ejemplo).

## 1. Elige cómo usar la skill

Usa un asistente autorizado por tu organización. Describe categorías de información, como «pedidos» o «direcciones de entrega». Evita compartir nombres, credenciales, correos reales o documentos internos.

### Opción A · Copiar y pegar

1. Abre [SKILL.md](../skills/ai-governance-check/SKILL.md). Es el archivo que contiene las instrucciones para el asistente.
2. Selecciona desde el título «AI Governance Check · v0.1.0» hasta el final y copia el texto. Puedes omitir la cabecera con los campos `name` y `description`.
3. Abre una conversación nueva y pega las instrucciones. Antes de enviar el mensaje, añade debajo la descripción de tu caso.
4. Envía el mensaje. Si empiezas otra conversación, vuelve a incluir las instrucciones.

### Opción B · Adjuntar el archivo

Si tu asistente puede leer archivos Markdown, [descarga el ZIP de la skill](https://github.com/hecnabae/ia-con-proposito/raw/v0.1.0/dist/ai-governance-check-v0.1.0.zip) y descomprímelo. Adjunta el archivo `SKILL.md` del interior de la carpeta. Escribe «Aplica las instrucciones del archivo adjunto al siguiente caso» y añade tu descripción. Si el asistente no puede leerlo, usa la opción A.

### Opción C · Instalarla en un agente compatible con Agent Skills

1. Descarga el mismo ZIP. Si el agente admite importar skills en ZIP, utiliza su opción de importación.
2. Si el agente usa un directorio de skills, descomprime el ZIP y copia allí la carpeta completa. La ruta relativa debe quedar como `ai-governance-check/SKILL.md`.
3. Comprueba que `ai-governance-check` aparece entre las skills disponibles y actívala si tu aplicación lo requiere.
4. En una conversación nueva, escribe «Aplica ai-governance-check» seguido de tu caso.

La instalación depende del agente. Si desconoces qué formatos admite, empieza con la opción A. Puedes consultar el [alcance de las pruebas](../tests/casos.md).

## 2. Describe una decisión concreta

Copia esta plantilla y sustituye los corchetes. Si desconoces algo, escribe «pendiente de confirmar». Con una o dos frases por punto suele bastar.

```text
Aplica AI Governance Check a este caso.

Objetivo: queremos mejorar [tarea] y mediremos [resultado].
Datos: la IA recibirá [categorías y procedencia].
Herramienta y permisos: podrá [leer, redactar, modificar o ejecutar].
Verificación: contrastaremos el resultado con [fuente o prueba].
Responsabilidad: [rol] revisará el resultado y [rol] decidirá.
Contingencia: si falla, [alternativa disponible].

Pregunta solo por lo que pueda cambiar tu recomendación.
Si faltan datos, entrega un informe provisional con las dudas pendientes.
```

## 3. Practica con un ejemplo

Imagina que tu equipo quiere reducir el tiempo que dedica a responder consultas sobre devoluciones. Una vez cargadas las instrucciones, envía este mensaje.

> Aplica AI Governance Check. Queremos que la IA redacte respuestas sobre devoluciones a partir de nuestra política pública. El equipo de atención revisará cada borrador y enviará el correo manualmente. Queremos ahorrar tiempo sin aumentar los errores.

El asistente podría preguntar si recibirá correos reales, si la herramienta está autorizada y qué haréis si deja de funcionar. Para este ejercicio, responde lo siguiente.

> Durante la prueba usaremos preguntas ficticias y una copia de la política vigente. La IA no tendrá acceso al correo. Si falla, seguiremos con las plantillas actuales. Desconozco si la herramienta está autorizada. Prepara un informe provisional.

### Cómo interpretar el informe

Este es un ejemplo de respuesta. El texto exacto variará según el asistente.

| Apartado | Qué podrías recibir |
| --- | --- |
| Resumen del caso | El equipo quiere comparar borradores de IA con sus plantillas. La prueba propuesta usa preguntas ficticias y excluye el envío automático. |
| Riesgos identificados | El borrador podría indicar un plazo incorrecto u omitir una excepción. La revisión podría consumir más tiempo que la plantilla actual. |
| Información pendiente de verificar | Confirmar que la organización permite usar la herramienta para esta prueba y quién mantendrá actualizada la copia de la política. |
| Medidas de control recomendadas | Preparar consultas con excepciones y casos en el límite del plazo. Comparar cada respuesta con la política vigente y registrar errores y tiempo de revisión con ambos métodos. |
| Conclusión razonada | Confirmar la autorización antes de iniciar la prueba. Valorar si los borradores ahorran tiempo sin introducir errores antes de ampliar el uso. |

Fíjate en la diferencia entre «desconozco si está autorizada» y «está prohibida». La primera afirmación deja una comprobación pendiente. Si el asistente da por hecho cualquiera de las dos situaciones sin evidencia, pídele que corrija el informe.

## 4. Convierte el informe en tareas

1. **Revisa los hechos.** Corrige cualquier supuesto sobre los datos, los permisos o quién toma la decisión.
2. **Asigna cada comprobación.** Acuerda con el equipo quién la hará y qué evidencia permitirá darla por terminada.
3. **Registra la decisión.** Guarda la fecha, la versión de la skill, el alcance evaluado y la decisión de la persona responsable. El informe es orientativo y carece de valor de aprobación o certificación.
4. **Repite la evaluación si cambia el alcance.** Por ejemplo, pasar de redactar borradores a enviar correos automáticamente cambia los permisos y las consecuencias de un error.

Puedes continuar la conversación con esta petición.

> Convierte las medidas en una tabla con riesgo, acción, responsable propuesto y evidencia necesaria. Marca como «por asignar» los responsables que el equipo aún no haya designado.

## Problemas frecuentes

| Qué ocurre | Cómo resolverlo |
| --- | --- |
| El chat dice que desconoce la skill. | Pega el contenido completo del archivo junto con el caso. El nombre por sí solo sirve cuando el agente ya dispone de la skill. |
| El asistente resume el archivo en vez de evaluar el caso. | Pídele «Aplica las instrucciones al proceso que he descrito y entrega el informe en cinco apartados». |
| El asistente pide un documento real. | Indica la categoría de información y ofrece un ejemplo ficticio. Pide que registre como pendiente lo que no pueda comprobar. |
| Continúa haciendo preguntas que no puedes responder. | Escribe «No tengo más información. Entrega el informe provisional y distingue los hechos de las hipótesis». |
| La recomendación es demasiado general. | Pide una prueba concreta para el riesgo principal y una explicación de qué resultado justificaría detener el piloto. |

[Ver otros informes de ejemplo](ejemplos.md) · [Volver al proyecto](../README.md)
