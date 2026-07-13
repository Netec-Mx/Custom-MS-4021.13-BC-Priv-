# Demostración 1. Comprender la disminución de adopción y formular hipótesis con Microsoft 365 Copilot Chat

## Objetivo de la práctica:
Al finalizar la práctica, serás capaz de:
- Usar Microsoft 365 Copilot Chat para explorar posibles causas de disminución en la adopción de un servicio digital.
- Identificar variables, riesgos y preguntas clave antes de analizar datos.
- Generar una hipótesis inicial de trabajo que será usada como insumo por el Agente Analista.

## Duración aproximada:
- 20 minutos.

## Tabla de ayuda:
| Elemento | Valor de referencia | Observaciones |
| --- | --- | --- |
| Aplicación principal | Microsoft 365 Copilot Chat | Usar cuenta corporativa con acceso a Copilot. |
| Modo sugerido | Trabajo o Web | Usar Trabajo si se referencian documentos internos; Web si se requiere razonamiento general. |
| Servicio ficticio | `Portal PyME Digital 360` | Servicio digital bancario con disminución de adopción. |
| Insumo de apoyo | `Brief_Contexto_Adopcion_Servicio_Digital.docx` | Documento ficticio con contexto del caso. |
| Entregable | `Hipotesis_Inicial_Adopcion_Digital.docx` | Será usado en la Demostración 2. |

## Contexto de la demostración

Un área del banco detectó una disminución en la adopción del servicio `Portal PyME Digital 360` durante los últimos meses. Antes de analizar datos, la dirección necesita entender qué podría estar ocurriendo, qué variables conviene revisar, qué riesgos genera la caída de adopción y qué preguntas deben orientar el análisis posterior.

## Instrucciones

### Tarea 1. Preparar el contexto de trabajo.

**Paso 1.** Abrir Microsoft 365 Copilot desde `https://m365.cloud.microsoft.com/`.

**Paso 2.** Confirmar que la sesión esté iniciada con la cuenta corporativa asignada.

**Paso 3.** Verificar que el documento `Brief_Contexto_Adopcion_Servicio_Digital.docx` esté disponible en OneDrive o SharePoint.

**Paso 4.** Abrir un nuevo chat en Microsoft 365 Copilot Chat.

>[!NOTE]
> Explicar que esta primera actividad no busca resolver el problema, sino formular un marco de análisis. La hipótesis inicial será validada o descartada con datos en la Demostración 2.

---

### Tarea 2. Explorar causas posibles de la disminución de adopción.

**Paso 1.** Pedir a Copilot Chat que actúe como asesor de negocio y experiencia de cliente.

Prompt sugerido:

```text
Actúa como asesor de negocio y experiencia de cliente para un banco. Un área del banco detectó una disminución en la adopción del servicio digital Portal PyME Digital 360 durante los últimos meses.

Antes de analizar datos, ayúdame a identificar posibles causas de esta disminución.

Organiza la respuesta en estas categorías:
1. Experiencia de usuario.
2. Onboarding y activación.
3. Comunicación de beneficios.
4. Soporte y operación.
5. Segmentos de clientes.
6. Canales digitales y presenciales.
7. Competencia o alternativas de mercado.
8. Riesgos asociados para el banco.

Para cada categoría, incluye señales que deberían buscarse en los datos.
```

**Paso 2.** Revisar la respuesta y resaltar las causas que parezcan más relevantes para el caso.

**Paso 3.** Solicitar a Copilot que convierta las causas en variables de análisis.

Prompt sugerido:

```text
Convierte las causas anteriores en variables concretas que debería analizar en un dataset de clientes, uso del servicio y métricas de adopción.

Incluye una tabla con las columnas:
- Variable a analizar.
- Por qué es relevante.
- Qué comportamiento podría confirmar un problema.
- Qué área debería revisar el hallazgo.
```
![Variables de análisis](../images/Capitulo1/1.png)
---

### Tarea 3. Generar una hipótesis inicial de trabajo.

**Paso 1.** Pedir a Copilot que formule una hipótesis inicial para orientar el análisis del Agente Analista.

Prompt sugerido:

```text
Con base en las causas y variables anteriores, genera una hipótesis inicial de trabajo para investigar la disminución de adopción del servicio Portal PyME Digital 360.

La hipótesis debe incluir:
1. Problema central observado.
2. Posibles causas principales.
3. Segmentos que podrían estar más afectados.
4. Canales donde podrían concentrarse las fricciones.
5. Riesgos para el banco si no se actúa.
6. Preguntas clave que debe responder el análisis de datos.
7. Evidencia esperada para validar o descartar la hipótesis.

Entrega el resultado en formato ejecutivo y claro.
```
**Paso 2.** Pedir a Copilot que entregue la hipótesis en una estructura lista para reutilizarse en el Agente Analista.

Prompt sugerido:

```text
Organiza la hipótesis inicial en una estructura que pueda copiarse directamente como insumo para el Agente Analista.

Usa esta estructura:
1. Contexto del problema.
2. Hipótesis inicial.
3. Variables que deben analizarse.
4. Preguntas de análisis.
5. Criterios para validar o descartar la hipótesis.
6. Resultado esperado del análisis.
```

**Paso 3.** Copiar la respuesta generada y guardarla temporalmente.

>[!NOTE]
> Esta hipótesis será pegada explícitamente en el prompt del Agente Analista en la Demostración 2. Así se mantiene continuidad entre el análisis conceptual y el análisis de datos.


**Paso 4.** Exportar a word y nombrar el documento como `Hipotesis_Inicial_Adopcion_Digital`.

**Paso 5.** Confirmar que el documento incluya:
- Problema central.
- Hipótesis inicial.
- Variables de análisis.
- Preguntas clave.
- Criterios para validar o descartar la hipótesis.

![Guardar hipótesis](../images/Capitulo1/2.png)

### Resultado esperado

Al finalizar la demostración, el instructor debe contar con una hipótesis inicial clara y reutilizable para guiar el análisis de datos con el Agente Analista.

| Elemento | Resultado esperado |
| --- | --- |
| Contexto del problema | Disminución de adopción del servicio digital. |
| Hipótesis inicial | Posibles causas y segmentos afectados. |
| Variables de análisis | Indicadores de uso, experiencia, soporte y canal. |
| Preguntas clave | Preguntas que orientarán el análisis del Agente Analista. |
| Insumo para Demo 2 | Documento listo para pegar o adjuntar en el Agente Analista. |