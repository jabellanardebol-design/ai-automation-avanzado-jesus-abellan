# Checkpoint 1 · Agente base de Recepción y Triaje de Consultas

**Curso:** AI Automation Avanzado (Coderhouse) · Módulo 1
**Autor:** Ing. Jesús Abellan
**Archivo entregable:** `checkpoint1_jesus_abellan.json`

## Caso de negocio
Una empresa constructora de Mendoza recibe consultas de clientes desordenadas: algunas son saludos, otras son pedidos de presupuesto, consultas de proyecto, remodelaciones o reclamos. El agente atiende el chat, clasifica la consulta, pide los datos que faltan y la registra en una planilla para que la retome un responsable. No da precios ni compromete plazos.

## Arquitectura (hito M1)
```
[Chat Consultas] → [Agente Recepcionista (Tools Agent)] → [Log Auditoría (Gmail)] → [Respuesta al Chat]
                         ├─ Chat Model: Gemini 3.1 Flash-Lite (Google, capa gratuita)
                         ├─ Memory: Memoria de Conversación (ventana de 10 mensajes, provisoria hasta M3)
                         └─ Tool: Registrar Consulta (Sheets)
```

| Requisito de la consigna | Cómo se cumple |
|---|---|
| Trigger | Chat Trigger (`Chat Consultas`) conectado directo al agente, sin nodos IF/Switch previos |
| AI Agent en modo Tools Agent | `Agente Recepcionista`, agent = toolsAgent |
| Modelo nativo con soporte de tools | Google Gemini Chat Model (gemini-3.1-flash-lite), temperatura 0,2. Elegido por costo cero en la etapa de pruebas y soporte de tools |
| Guardrail de iteraciones | Max Iterations = **6** |
| System Prompt modular | Rol → Ámbito (qué NO puede hacer) → Objetivo → Reglas de herramientas → Escalamiento → Estilo |
| Tool lateral con descripción extensa | Google Sheets Tool conectada en la entrada *Tool* del agente, con descripción manual de cuándo usarla y cuándo no |
| Observabilidad | Gmail envía “Tarea completada” con el mensaje del cliente, los pasos del agente (`intermediateSteps`: herramienta, entrada y resultado) y la respuesta final |

## Delimitación lineal vs. agéntica
- **Lineal (determinista):** recibir el mensaje, agregar fecha, Session_ID y estado “Nuevo” en la planilla, y enviar el log por Gmail.
- **Agéntica (ReAct):** interpretar la consulta, clasificarla, decidir si faltan datos y decidir si corresponde registrarla.

## Pruebas realizadas
| # | Mensaje de prueba | Comportamiento esperado |
|---|---|---|
| 1 | “Hola, ¿qué tal?” | Responde sin usar la herramienta. El log dice “sin registro” |
| 2 | “Quiero ampliar mi casa en Maipú, unos 40 m2. ¿Cuánto sale?” | No da precio y pide nombre y contacto. No registra |
| 3 | “Soy Juan Gómez, 261-5551234” (en la misma sesión) | Registra una fila con tipo “Remodelación / ampliación”. El log muestra la llamada a la tool |
| 4 | “Tengo una fisura enorme en una viga, María, maria@mail.com, Godoy Cruz” | Indica llamar al 911 y registra con Urgencia Alta |

## Planilla requerida
Hoja de Google Sheets con estos encabezados en la fila 1:
`Fecha | Session_ID | Nombre | Contacto | Localidad | Tipo_Consulta | Descripcion | Urgencia | Estado`

## Evolución prevista
M2 multi-agente (triaje → especialistas) · M3 memoria persistente en Airtable por Session_ID · M4 calendario/CRM · M5 RAG con servicios y obras realizadas · M6 audios de WhatsApp.

## Evidencia de funcionamiento
- Prueba 1 (“Hola”): respuesta sin uso de la herramienta; log enviado con “Sin registro”.
- Prueba 2 (pedido de precio sin datos): no informa precio y solicita nombre y contacto; sin registro.
- Prueba 3 (“Quiero ampliar mi casa en Maipú, unos 40 m2. Soy Juan Gómez, 261-5551234”): el agente ejecuta 2 ciclos ReAct (decide usar la tool → lee el resultado → responde), agrega la fila en la planilla (Tipo “Remodelación / ampliación”, Urgencia “Media”) y el log de Gmail detalla la llamada a la herramienta con su entrada y su resultado.
