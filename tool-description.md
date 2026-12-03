# Herramienta `Registrar_lead` (M1)

- **Tipo de nodo:** Google Sheets Tool, conectado al puerto lateral **Tool** del AI Agent.
- **Operación:** Append Row (solo agrega filas; mínimo privilegio).
- **Documento y pestaña:** fijos, no los elige el modelo.
- **Tool Description:** Set Manually.

## Description

```
Registra un nuevo lead calificado como una fila en la planilla comercial "Leads_Checkpoint1". Úsala ÚNICAMENTE cuando el usuario ya haya entregado en la conversación los cinco datos: nombre, email, empresa, necesidad y presupuesto estimado (o haya dicho explícitamente que no lo conoce). Caso de negocio típico: un potencial cliente terminó de explicar quién es y qué necesita, y ventas debe recibirlo para contactarlo. NO la uses si falta algún dato, si el usuario solo hace preguntas generales, si pide precios, descuentos o reuniones, ni para corregir un lead ya registrado. Úsala una sola vez por conversación.
```

## Mapeo de columnas

| Columna | Valor | Quién lo define |
|---|---|---|
| Fecha | `{{ $now.format('yyyy-MM-dd') }}` | El flujo |
| Nombre | `$fromAI('Nombre', ...)` | El modelo |
| Email | `$fromAI('Email', ...)` | El modelo |
| Empresa | `$fromAI('Empresa', ...)` | El modelo |
| Necesidad | `$fromAI('Necesidad', ...)` | El modelo |
| Presupuesto | `$fromAI('Presupuesto', ...)` | El modelo |
| Estado | `Nuevo` | El flujo |

Fecha y Estado quedan fijos para que el modelo no pueda inventarlos ni alterarlos.

## Separación de responsabilidades

- La **Description** dice qué hace la herramienta y en qué casos usarla.
- El **System Prompt** dice el orden y las condiciones generales (regla 2: solo con los cinco datos).
