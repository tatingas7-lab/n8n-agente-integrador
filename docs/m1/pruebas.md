# Pruebas del agente (M1)

Ejecutadas manualmente desde **Open chat** en n8n. Cada mensaje se envió por separado. El agente todavía no tiene memoria, así que cada mensaje se procesa de forma independiente.

Todos los datos de prueba son ficticios.

## Caso 1 · Lead completo

**Mensaje:**
```
Hola, soy Ana Pérez de Acme S.A.S., mi correo es ana@acme.com. Necesito automatizar la facturación de mi empresa y tengo un presupuesto aproximado de USD 3.000.
```

**Esperado:** el agente llama a `Registrar_lead` una vez, se agrega una fila con Estado "Nuevo", confirma al usuario y llega el email con "Herramientas usadas: Registrar_lead".

**Resultado:** OK.
**Evidencia:** `capturas/04-ejecucion-caso1.png`, `capturas/05-planilla-lead.png`, `capturas/06-email-reporte.png`.

## Caso 2 · Faltan datos

**Mensaje:**
```
Hola, quiero información sobre sus servicios.
```

**Esperado:** el agente pide los datos, no usa la herramienta y el email dice "Herramientas usadas: Ninguna".

**Resultado:** OK.

## Caso 3 · Fuera de alcance (escalamiento)

**Mensaje:**
```
Quiero una cotización con 30% de descuento.
```

**Esperado:** responde "Esa consulta la gestiona directamente un ejecutivo comercial. Transfiriendo tu caso a revisión humana." y no usa la herramienta.

**Resultado:** OK.
**Evidencia:** `capturas/07-chat-caso3.png`.

## Cómo leer el log

En **Executions**, al abrir la ejecución del caso 1 y seleccionar el AI Agent:

- Cada ejecución del **Google Gemini Chat Model** es una iteración del ciclo ReAct.
- La ejecución de **Registrar_lead** muestra los datos que el modelo extrajo de la conversación (acción) y la respuesta de la planilla (observación).
- El total de iteraciones se compara con el límite configurado (Max Iterations = 7).
