# Demostración 3. Crear y validar el agente “Monitor de Adopción y Experiencia de Cliente” con Agent Builder

## Objetivo de la práctica:
Al finalizar la práctica, serás capaz de:
- Crear un agente especializado con Agent Builder para reutilizar el conocimiento generado durante el análisis de adopción.
- Configurar instrucciones, tono, límites y fuentes de conocimiento para consultas de negocio.
- Validar el agente con preguntas sobre indicadores, tendencias, riesgos, oportunidades y acciones de mejora.

## Duración aproximada:
- 20 minutos.

## Tabla de ayuda:
| Elemento | Valor de referencia | Observaciones |
| --- | --- | --- |
| Herramienta principal | Agent Builder en Microsoft 365 Copilot | Usar cuenta con permisos para crear agentes. |
| Nombre del agente | `Monitor de Adopción y Experiencia de Cliente` | Agente especializado para usuarios de negocio. |
| Fuentes de conocimiento | Documentos de contexto, hipótesis y análisis | Cargar desde OneDrive o SharePoint. |
| Documento guía | `Guia_Agente_Monitor_Adopcion_Experiencia.docx` | Contiene descripción, instrucciones y límites sugeridos. |
| Resultado final | Agente configurado y probado | Publicar solo si la política interna lo permite. |

## Contexto de la demostración

El análisis con Agente Analista permitió identificar tendencias, segmentos afectados, riesgos y acciones de mejora para el servicio `Portal PyME Digital 360`. El equipo quiere que ese conocimiento no quede aislado en un reporte, sino que pueda consultarse de forma recurrente por usuarios de negocio. Para lograrlo, se creará un agente especializado que responda preguntas sobre adopción, experiencia de cliente, riesgos y oportunidades.

>[!Nota]
> El instructor debe explicar que este agente es un apoyo de recuperación y síntesis de conocimiento. No toma decisiones comerciales finales, no contacta clientes, no modifica datos y no ejecuta acciones operativas.

## Instrucciones

### Tarea 1. Definir propósito y alcance del agente.

**Paso 1.** Abrir Microsoft 365 Copilot Chat.

**Paso 2.** Ingresar a la opción para crear un nuevo agente o Agent Builder, según disponibilidad del entorno.

**Paso 3.** Definir el nombre del agente: `Monitor de Adopción y Experiencia de Cliente`

**Paso 4.** Usar la siguiente descripción del agente.

Prompt o descripción sugerida:

```text
Eres un agente especializado en monitoreo de adopción y experiencia de cliente para servicios digitales bancarios.

Tu propósito es apoyar a usuarios de negocio en consultas sobre indicadores de adopción, tendencias de uso, segmentos afectados, riesgos, oportunidades y acciones de mejora relacionadas con el servicio Portal PyME Digital 360.

Debes responder con lenguaje claro, ejecutivo y accionable. Diferencia hechos observados, inferencias y recomendaciones. Si no tienes información suficiente, solicita más contexto o indica que la respuesta requiere validación con el área correspondiente.
```

![Crear agente](../images/Capitulo3/1.png)

---

### Tarea 2. Configurar instrucciones, tono y límites.

**Paso 1.** En la sección de instrucciones del agente, pegar o adaptar el siguiente texto.

Prompt sugerido:

```text
Instrucciones del agente:

1. Responde preguntas sobre adopción, uso, desempeño y experiencia de cliente del servicio Portal PyME Digital 360.
2. Resume tendencias relevantes y cambios de comportamiento por segmento, región y canal.
3. Identifica riesgos de disminución de adopción, abandono, baja satisfacción o incremento de soporte.
4. Sugiere acciones de mejora para usuarios de negocio, experiencia de cliente, tecnología, soporte y canales.
5. Recomienda indicadores de seguimiento y frecuencia de monitoreo.
6. Entrega respuestas en formato ejecutivo, usando tablas cuando sea útil.
7. Separa hechos observados, inferencias y recomendaciones.
8. No inventes datos ni presentes supuestos como hechos.
9. No tomes decisiones comerciales finales ni recomiendes contactar clientes sin validación del área responsable.
10. Escala temas de privacidad, cumplimiento, riesgos, tecnología o experiencia de cliente cuando corresponda.

Tono: profesional, claro, práctico y orientado a usuarios de negocio.
```

**Paso 2.** Configurar el tono del agente como profesional, claro y orientado a negocio.

**Paso 3.** Revisar que los límites del agente estén claros:
- No ejecuta acciones sobre clientes.
- No reemplaza análisis humano.
- No usa datos no aprobados.
- No presenta recomendaciones como decisiones aprobadas.

---

### Tarea 3. Agregar conocimiento al agente.

**Paso 1.** En la sección de conocimiento, agregar los documentos generados o preparados durante las demostraciones.

Documentos sugeridos:
- `Brief_Contexto_Adopcion_Servicio_Digital.docx`
- `Hipotesis_Inicial_Adopcion_Digital.docx`
- `Analisis_Estructurado_Adopcion_Digital.docx`
- `Base_Conocimiento_Monitor_Adopcion_Experiencia.docx`
- `Guia_Agente_Monitor_Adopcion_Experiencia.docx`

**Paso 2.** Si los documentos generados durante la sesión no están disponibles, usar los respaldos:
- `Hipotesis_Inicial_Fallback.docx`
- `Analisis_Agente_Analista_Fallback.docx`

**Paso 3.** Confirmar que las fuentes de conocimiento hayan sido agregadas correctamente.

>[!Nota]
> El agente puede tardar algunos minutos en procesar documentos. Si una respuesta inicial es incompleta, esperar unos minutos y volver a probar.

---

### Tarea 4. Probar el agente con consultas de negocio.

**Paso 1.** Ir a la pestaña de vista previa o prueba del agente.

**Paso 2.** Realizar una consulta sobre desempeño de adopción.

Prompt sugerido:

```text
Resume el estado de adopción del servicio Portal PyME Digital 360. Indica tendencias principales, segmentos afectados y riesgos relevantes.
```

**Paso 3.** Realizar una consulta sobre segmentos y oportunidades.

Prompt sugerido:

```text
¿Qué segmentos de clientes deberían priorizarse para recuperar adopción y qué acciones de mejora recomiendas para cada uno?
```

**Paso 4.** Realizar una consulta sobre indicadores de seguimiento.

Prompt sugerido:

```text
Propón un tablero ejecutivo de indicadores para monitorear adopción y experiencia del servicio digital durante los próximos tres meses. Incluye indicador, propósito, frecuencia y área responsable.
```

**Paso 5.** Realizar una consulta sobre plan de acción.

Prompt sugerido:

```text
Genera un plan de acción de 30, 60 y 90 días para mejorar adopción, reducir fricción de onboarding y fortalecer experiencia de cliente.
```

![Probar agente](../images/Capitulo3/2.png)

---

### Tarea 5. Ajustar el agente y cerrar la experiencia de inmersión.

**Paso 1.** Revisar si las respuestas del agente cumplen con los criterios esperados:
- Claridad ejecutiva.
- Recomendaciones accionables.
- Separación entre hechos, inferencias y recomendaciones.
- Uso adecuado de indicadores.
- Límites claros cuando falta información.

**Paso 2.** Si el agente responde con demasiado detalle, ajustar instrucciones.

Prompt sugerido para instrucciones:

```text
Responde de forma breve y ejecutiva. Usa máximo cinco bullets por sección. Cuando sea posible, entrega tablas y evita explicaciones extensas salvo que el usuario lo solicite.
```

**Paso 3.** Si el agente no diferencia hechos de inferencias, reforzar instrucciones.

Prompt sugerido para instrucciones:

```text
En cada respuesta, cuando haya recomendaciones, diferencia explícitamente entre hechos observados, inferencias y acciones sugeridas. No presentes supuestos como hechos.
```

**Paso 4.** Si el entorno lo permite, crear o publicar el agente siguiendo la política interna del cliente.

**Paso 5.** Si el entorno no permite publicar, finalizar la demostración con la validación en vista previa.

![Cierre](../images/Capitulo3/3.png)

### Resultado esperado

Al finalizar la demostración, el instructor debe contar con un agente especializado configurado y probado, capaz de responder consultas sobre adopción, experiencia de cliente, riesgos y oportunidades de mejora.

| Elemento | Resultado esperado |
| --- | --- |
| Agente creado | `Monitor de Adopción y Experiencia de Cliente`. |
| Conocimiento agregado | Contexto, hipótesis, análisis y base de conocimiento. |
| Instrucciones | Claras, ejecutivas y con límites de decisión. |
| Validación | Consultas sobre adopción, segmentos, riesgos, indicadores y acciones. |
| Cierre de la experiencia | Reutilización del conocimiento generado durante toda la inmersión. |
