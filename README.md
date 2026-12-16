# IA con Propósito | Enterprise Toolkit

Dos skills gratuitas de IA con Propósito para usar desde un chat o un agente compatible con Agent Skills.

## Software Agent Governance · v0.3.0

Genera un **libro de gobernanza común para todos tus proyectos de software**. La skill pregunta cómo quieres que trabajen los agentes y concreta los pasos, las aprobaciones, los avisos y la entrega. Cada lenguaje tiene su propio flujo de trabajo y buenas prácticas verificables.

**[Manual de uso y libro de ejemplo](docs/gobernanza-agentes.md)** · [Descargar ZIP](https://github.com/hecnabae/ia-con-proposito/raw/main/dist/software-agent-governance-v0.3.0.zip) · [Copiar instrucciones](skills/software-agent-governance/SKILL.md)

Copia las instrucciones desde el título hasta el final en tu asistente y añade tu caso. También puedes descomprimir el ZIP en el directorio de skills de tu agente.

> Aplica software-agent-governance. Redacta el libro común para todos nuestros proyectos. Usamos Java, Python y TypeScript. Los agentes pueden proponer cambios. Solo las personas pueden integrarlos o desplegarlos.

El documento está pensado para revisión humana. Las reglas propuestas requieren validación del equipo y su redacción no configura permisos técnicos.

## AI Governance Check · v0.1.0 · Edición gratuita

¿Puede un asistente redactar respuestas a clientes? ¿Y enviarlas sin revisión? Esta guía ayuda a identificar qué cambia entre ambas decisiones y qué conviene comprobar antes de iniciar un piloto.

**[Manual de uso paso a paso](docs/manual-de-uso.md)** · [Descargar la skill en ZIP](https://github.com/hecnabae/ia-con-proposito/raw/v0.1.0/dist/ai-governance-check-v0.1.0.zip) · [Leer o copiar las instrucciones](skills/ai-governance-check/SKILL.md) · [Ver dos informes](docs/ejemplos.md)

### Empieza en un chat

1. Abre el archivo SKILL.md y copia desde el título «AI Governance Check» hasta el final. Puedes omitir la cabecera entre líneas de tres guiones.
2. Pega el texto en un chat que acepte instrucciones y añade tu caso en el mismo mensaje. Si admite archivos, también puedes adjuntar SKILL.md y pedirle que lo aplique.
3. Describe el proceso sin incluir información real de clientes, secretos ni documentos internos. Por ejemplo, prueba con este mensaje.

> Aplica AI Governance Check. Queremos redactar respuestas a preguntas frecuentes usando solo el catálogo público. Una persona comprobará los precios antes de enviar cada correo. ¿Qué debemos verificar antes del piloto?

Responde a las preguntas que puedas o pide un informe provisional. Recibirás un resumen, riesgos, dudas pendientes, controles recomendados y una conclusión razonada.

### Instalación en agentes con soporte nativo

Descomprime el ZIP y coloca la carpeta completa `ai-governance-check` en el directorio de skills que indique tu agente. Comprueba que dentro esté directamente `SKILL.md`. Actívala según tu aplicación y pide «Aplica ai-governance-check a este proceso…».

El archivo sigue la [especificación Agent Skills](https://agentskills.io/specification). El modo de texto está pensado para cualquier agente que siga instrucciones en lenguaje natural. La instalación automática, la lectura de adjuntos y la calidad de las respuestas dependen del producto y del modelo. Consulta las [pruebas y su alcance](tests/casos.md).

### Criterios y límites

IA con Propósito promueve el uso responsable y proporcionado de la tecnología. Partimos del problema, consideramos alternativas sencillas, minimizamos datos y pedimos evidencias. La revisión cubre finalidad, datos, seguridad, verificación, responsabilidad y contingencia.

La skill solo contiene instrucciones. No necesita scripts, claves ni servicios adicionales. El asistente elegido puede procesar mensajes fuera de tu organización. Usa un entorno autorizado y casos ficticios. El informe orienta una conversación interna y carece de valor de certificación o aprobación.

## Proyecto

Autoría de [IA con Propósito · @hecnabae](https://github.com/hecnabae). Consulta la [hoja de ruta](ROADMAP.md) y la [guía de contribución](CONTRIBUTING.md).

**Licencia pendiente de aprobación.** Se propone [MIT](https://opensource.org/license/mit) por su sencillez para compartir y adaptar la edición pública. Las futuras herramientas profesionales se desarrollarán por separado. Esta propuesta aún no concede una licencia MIT.
