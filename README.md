# Agente de Calificación de Leads en n8n

Proyecto integrador del curso **AI Automation (Coderhouse)**. Este repositorio crece módulo a módulo a partir del mismo workflow.

| Módulo | Entrega | Archivo | Estado |
|---|---|---|---|
| M1 · Agente base | Checkpoint 1 | [`Checkpoint1 - Agente Calificación de Leads`](Checkpoint1 - Agente Calificación de Leads) | Entregado |

---

## Checkpoint 1 · Agente autónomo básico funcional

### Caso de negocio

El agente atiende por chat a potenciales clientes, reúne cinco datos (nombre, email, empresa, necesidad y presupuesto estimado) y los registra en una planilla de Google Sheets para que el equipo de ventas los contacte. No da precios, no aplica descuentos y deriva a un humano todo lo que está fuera de su ámbito.

### Arquitectura

```
[Chat Trigger] → [AI Agent - Tools Agent] → [Reporte de observabilidad (Gmail)] → [Respuesta al chat]
                    ├─ Chat Model: Google Gemini 3.5 Flash-Lite
                    └─ Tool: Registrar_lead (Google Sheets · Append Row)
```

| Nodo | Función |
|---|---|
| Chat Trigger | Recibe el mensaje del usuario (`chatInput`). |
| AI Agent - Tools Agent | Razona con el ciclo ReAct y decide si usa la herramienta. |
| Google Gemini Chat Model | Modelo de lenguaje. Gama económica, soporta tools, plan gratuito. |
| Registrar_lead | Agrega una fila a la planilla de leads. Solo puede agregar: no lee, no edita, no borra. |
| Reporte de observabilidad | Envía por Gmail la respuesta del agente, las herramientas usadas y los pasos intermedios. |
| Respuesta al chat | Devuelve al chat la respuesta del agente (el Chat Trigger muestra la salida del último nodo). |

![Lienzo del workflow](docs/m1/capturas/01-lienzo-completo.png)

### Cumplimiento de la rúbrica

| Criterio | Peso | Cómo se cumple |
|---|---|---|
| System Prompt modular | 30 % | Estructura ROL → ÁMBITO → OBJETIVO → REGLAS → ESCALAMIENTO, con lista explícita de acciones prohibidas. Ver [system-prompt.md](docs/m1/system-prompt.md). |
| Herramienta acoplada como Tool | 25 % | `Registrar_lead` está conectada al puerto lateral Tool del agente, con una Description manual que indica cuándo usarla y cuándo no. Ver [tool-description.md](docs/m1/tool-description.md). |
| Guardrail de iteraciones | 20 % | AI Agent en modo Tools Agent (único modo desde n8n 1.82) con **Max Iterations = 7**, configurado explícitamente. |
| Log de observabilidad | 25 % | Nodo final de Gmail con asunto "Tarea completada", herramientas usadas, cantidad de llamadas y el detalle de los pasos intermedios (Return Intermediate Steps activado). |

![Configuración del agente](docs/m1/capturas/02-agente-configuracion.png)

![Description de la herramienta](docs/m1/capturas/03-tool-description.png)

### Guardrails aplicados

- **Límite de iteraciones:** máximo 7 vueltas del ciclo ReAct, para cortar bucles y proteger el presupuesto.
- **Mínimo privilegio:** la herramienta solo ejecuta *Append Row* sobre una planilla y una pestaña fijas. Los campos Fecha y Estado los fija el flujo, no el modelo.
- **Reglas anti alucinación en el prompt:** el agente no registra con datos incompletos o supuestos.
- **Escalamiento:** cotizaciones, descuentos, reembolsos y reuniones se derivan a un ejecutivo con una frase fija.

### Pruebas y evidencia

Detalle de los casos en [pruebas.md](docs/m1/pruebas.md).

| # | Caso | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Lead con los cinco datos | Usa `Registrar_lead` una vez, agrega la fila y envía el reporte | OK |
| 2 | Pide información sin dar datos | No usa la herramienta y pide los datos | OK |
| 3 | Pide cotización con descuento | Escala a humano y no usa la herramienta | OK |

![Ejecución del caso 1](docs/m1/capturas/04-ejecucion-caso1.png)

![Lead registrado en la planilla](docs/m1/capturas/05-planilla-lead.png)

![Email de observabilidad](docs/m1/capturas/06-email-reporte.png)

![Escalamiento del caso 3](docs/m1/capturas/07-chat-caso3.png)

### Cómo importar y ejecutar

1. En n8n: **Create Workflow → menú ⋯ → Import from File** y elegir el `.json`.
2. Conectar las credenciales, que no viajan dentro del archivo:
   - **Google Gemini (PaLM) API:** API key gratuita de [Google AI Studio](https://aistudio.google.com).
   - **Google Sheets OAuth2** en el nodo `Registrar_lead`, y elegir una planilla con los encabezados `Fecha | Nombre | Email | Empresa | Necesidad | Presupuesto | Estado`.
   - **Gmail OAuth2** en el nodo `Reporte de observabilidad`, y cambiar el destinatario.
3. Abrir **Open chat** y enviar los mensajes de [pruebas.md](docs/m1/pruebas.md).

### Limitaciones conocidas

- El agente aún no tiene memoria (se incorpora en M3): cada mensaje se procesa por separado, por eso el caso 1 envía los cinco datos juntos.
- El plan gratuito de Gemini tiene cuota diaria. Si aparece un error 429, hay que esperar a que se renueve.

---

**Autor:** Carlos Arbeláez · Curso AI Automation · Coderhouse
