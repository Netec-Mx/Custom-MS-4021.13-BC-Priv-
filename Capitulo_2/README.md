# Demostración 2. Analizar información de adopción con Agente Analista

## Objetivo de la práctica:
Al finalizar la práctica, serás capaz de:
- Usar el Agente Analista para identificar tendencias de adopción, segmentos afectados y factores de impacto.
- Validar o descartar hipótesis iniciales usando un dataset de clientes, uso del servicio y experiencia.
- Generar un análisis estructurado con recomendaciones e indicadores para futuras consultas.

## Duración aproximada:
- 20 minutos.

## Tabla de ayuda:
| Elemento | Valor de referencia | Observaciones |
| --- | --- | --- |
| Agente principal | Agente Analista | Usar desde Microsoft 365 Copilot si está habilitado. |
| Archivo base | `Adopcion_Servicio_Digital_Banco.xlsx` | Dataset ficticio de clientes, uso y adopción. |
| Insumo requerido | `Hipotesis_Inicial_Adopcion_Digital.docx` | Generado en la Demostración 1. |
| Resultado | `Analisis_Estructurado_Adopcion_Digital.docx` | Será usado en la Demostración 3. |
| Respaldo | `Analisis_Agente_Analista_Fallback.docx` | Usar si Agente Analista no está disponible. |

## Contexto de la demostración

Después de formular una hipótesis inicial, el equipo necesita contrastarla con datos. El Agente Analista se utilizará para revisar información mensual de adopción, segmentos de clientes, canales, tickets de soporte, NPS y comentarios de experiencia. El objetivo es pasar de suposiciones a hallazgos sustentados.

## Instrucciones

### Tarea 1. Preparar el archivo de datos y la hipótesis inicial.

**Paso 1.** Abrir Microsoft 365 Copilot desde `https://m365.cloud.microsoft.com/`.

**Paso 2.** Abrir el **Agente Analista** desde el panel de navegación.

**Paso 3.** Verificar que el archivo `Adopcion_Servicio_Digital_Banco.xlsx` esté cargado en OneDrive o SharePoint.

**Paso 4.** Abrir el documento `Hipotesis_Inicial_Adopcion_Digital.docx` generado en la Demostración 1.

**Paso 5.** Copiar la hipótesis inicial o tenerla lista para pegarla en el prompt.

>[!Nota]
> La hipótesis de la Demostración 1 no se deja como un documento aislado. Se usa explícitamente en el prompt del Agente Analista para orientar el análisis de datos.

---

### Tarea 2. Ejecutar el análisis principal con Agente Analista.

**Paso 1.** Adjuntar el archivo `Adopcion_Servicio_Digital_Banco.xlsx` al Agente Analista.

**Paso 2.** Pegar la hipótesis inicial generada en la Demostración 1 dentro del prompt.

Prompt sugerido:

```text
Actúa como analista de negocio y experiencia de cliente para un banco.

Voy a adjuntar un archivo con información de clientes, uso del servicio y métricas de adopción del Portal PyME Digital 360.

Usa la siguiente hipótesis inicial como guía del análisis:

[PEGAR AQUÍ LA HIPÓTESIS INICIAL GENERADA EN LA DEMOSTRACIÓN 1]

Con base en el archivo adjunto, realiza un análisis estructurado para:
1. Identificar tendencias de adopción durante los últimos meses.
2. Detectar segmentos, regiones y canales con mayor disminución.
3. Comparar periodos antes y después de la caída.
4. Identificar posibles factores de impacto: onboarding, tickets, NPS, incidentes, canal, región o segmento.
5. Validar, descartar o ajustar la hipótesis inicial.
6. Generar explicaciones en lenguaje natural sobre los hallazgos.
7. Proponer acciones de mejora priorizadas.

Entrega el resultado separando hechos observados, inferencias y recomendaciones.
```

**Paso 3.** Esperar a que el Agente Analista procese el archivo.

**Paso 4.** Revisar si el análisis incluye tendencias, segmentos afectados y factores de impacto.

![Análisis de datos](../images/Capitulo2/1.png)

---

### Tarea 3. Profundizar en segmentos y factores de impacto.

**Paso 1.** Solicitar al Agente Analista una comparación por segmento.

Prompt sugerido:

```text
Profundiza el análisis por segmento de cliente. Compara Microempresa, PyME Crecimiento, PyME Consolidada e Independientes.

Identifica:
- Segmento con mayor disminución de adopción.
- Segmento con mayor abandono de onboarding.
- Segmento con mayor volumen de tickets o menor NPS.
- Posibles acciones diferenciadas por segmento.

Presenta el resultado en una tabla ejecutiva.
```

**Paso 2.** Solicitar una lectura por región y canal.

Prompt sugerido:

```text
Analiza la disminución de adopción por región y canal.

Identifica si la caída está concentrada en alguna región, canal digital o combinación de segmento y canal.

Incluye una explicación en lenguaje natural que pueda entender un gerente de negocio.
```

**Paso 3.** Pedir visualizaciones o gráficos si el Agente Analista los soporta.

Prompt sugerido:

```text
Genera visualizaciones que ayuden a explicar:
1. Evolución de adopción mensual.
2. Adopción por segmento.
3. Adopción por región.
4. Relación entre tickets de soporte, NPS y adopción.

Incluye una breve interpretación debajo de cada visualización.
```

![Visualizaciones](../images/Capitulo2/2.png)

---

### Tarea 4. Validar o descartar la hipótesis inicial.

**Paso 1.** Pedir al Agente Analista que contraste los datos contra la hipótesis inicial.

Prompt sugerido:

```text
Contrasta los hallazgos del análisis con la hipótesis inicial.

Entrega una tabla con las columnas:
- Hipótesis o causa propuesta.
- Evidencia encontrada en los datos.
- Resultado: validada, parcialmente validada, descartada o requiere más información.
- Comentario ejecutivo.
- Acción recomendada.
```

**Paso 2.** Revisar que el Agente Analista no presente inferencias como hechos.

**Paso 3.** Si alguna conclusión no está sustentada, solicitar aclaración.

Prompt sugerido:

```text
Revisa tu análisis anterior y separa claramente:
1. Hechos observados directamente en los datos.
2. Inferencias razonables.
3. Supuestos que requieren validación adicional.
4. Recomendaciones para la dirección.
```
![Validación de hipótesis](../images/Capitulo2/3.png)
---

### Tarea 5. Preparar el análisis estructurado para Agent Builder.

**Paso 1.** Solicitar al Agente Analista que genere un resumen estructurado para reutilizar en la siguiente demostración.

Prompt sugerido:

```text
Genera un análisis estructurado que pueda usarse como base de conocimiento para crear un agente especializado de adopción y experiencia de cliente.

Incluye:
1. Resumen ejecutivo.
2. Tendencias principales de adopción.
3. Segmentos, regiones y canales afectados.
4. Hipótesis validadas y descartadas.
5. Riesgos y oportunidades.
6. Acciones de mejora recomendadas.
7. Indicadores que deberían monitorearse.
8. Preguntas frecuentes que el agente debería poder responder.

Usa lenguaje claro para usuarios de negocio.
```

**Paso 2.** Exportar o copiar el análisis final.

**Paso 3.** Guardar el resultado con el nombre: `Analisis_Estructurado_Adopcion_Digital`


![Resultado estructurado](../images/Capitulo2/4.png)

### Resultado esperado

Al finalizar la demostración, el instructor debe contar con un análisis estructurado que valida o ajusta la hipótesis inicial y que explica la disminución de adopción con base en datos.

| Elemento | Resultado esperado |
| --- | --- |
| Tendencias de adopción | Evolución mensual y caída identificada. |
| Segmentos afectados | Segmentos con mayor deterioro o riesgo de abandono. |
| Factores de impacto | Onboarding, soporte, NPS, canal, región o comunicación. |
| Hipótesis | Validada, descartada o ajustada con base en datos. |
| Insumo para Demo 3 | Análisis listo para construir el agente especializado. |