# VETIA · Agente comercial (Preentrega 1)

**Curso:** AI Automation Avanzado · Coderhouse — Módulo 1: Agentes autónomos con n8n
**Autora:** Emilce Paola Caba

## Qué hace
VETIA es una plataforma de agentes para **distribuidoras de productos veterinarios**. Esta primera versión implementa el **agente comercial**: una veterinaria cliente hace un pedido por chat y el agente:

1. Identifica al cliente por email y verifica que su cuenta esté activa.
2. Consulta stock, precio y **vencimiento** de cada producto.
3. Decide qué hacer en cada caso: entrega normal, **entrega parcial** si falta stock, **aviso de vencimiento próximo** (menos de 90 días) o **sin stock** si el producto está vencido.
4. Muestra un resumen y, solo con confirmación explícita, registra el pedido como `pendiente_aprobacion`. La facturación queda en manos de una persona.
5. Escala a revisión humana los casos sensibles: cliente no registrado, cuenta suspendida, pedidos de descuento o reclamos.
6. Reporta cada ejecución a Telegram: herramientas usadas, líneas registradas, si escaló y vueltas sobre 8.

## Arquitectura
```
Chat Trigger → AI Agent → Log Telegram (observabilidad) → Respuesta al chat
                  │
                  ├─ Chat Model: OpenAI gpt-4o-mini (temperatura 0.2, 600 tokens)
                  ├─ Memory: Simple Memory (10 mensajes por sesión)
                  ├─ Tool: buscar_cliente    (Google Sheets · Get rows · hoja Clientes)
                  ├─ Tool: consultar_stock   (Google Sheets · Get rows · hoja Catalogo)
                  └─ Tool: registrar_pedido  (Google Sheets · Append row · hoja Pedidos)
```
- **Guardrails:** Max Iterations = 8. Cada herramienta tiene mínimo privilegio: dos leen y una solo agrega filas. El pedido queda pendiente de aprobación humana.
- **Patrón híbrido:** la planilla calcula `dias_para_vencer` con una fórmula y el agente solo decide. Así se evita que el modelo haga cuentas con fechas.

## Cómo importarlo en n8n
1. Subí `data/VETIA_datos.xlsx` a Google Drive y abrilo como Hoja de cálculo de Google (Archivo → Guardar como Hojas de cálculo de Google). Tiene tres pestañas: `Clientes`, `Catalogo` y `Pedidos`.
2. Compartí la planilla con el `client_email` de tu cuenta de servicio, con rol **Editor**.
3. En n8n: workflow nuevo → menú ⋯ → **Import from File** → `workflows/checkpoint1_emilce_caba.json`.
4. En `buscar_cliente`, `consultar_stock` y `registrar_pedido`: elegí tu credencial de Google y reemplazá `REEMPLAZAR_CON_ID_DE_LA_PLANILLA` por el ID de tu planilla. En `registrar_pedido`, recargá las columnas.
5. En `Log Telegram (observabilidad)`: elegí tu credencial y reemplazá `REEMPLAZAR_CON_TU_CHAT_ID`.
6. En `OpenAI Chat Model`: elegí tu credencial y verificá que el modelo sea `gpt-4o-mini`.
7. Guardá y corré los casos de `docs/casos_de_prueba.md`.

## Módulo 2 · Manager-Worker (Preentrega 2)
El agente se separa en tres workflows independientes, en `workflows/modulo2/`:

| Archivo | Workflow |
|---|---|
| `worker1_modulo2_caba_emilce.json` | VETIA M2 · Worker 1 · Stock y vencimiento |
| `worker2_modulo2_caba_emilce.json` | VETIA M2 · Worker 2 · Registro de pedido |
| `manager_modulo2_caba_emilce.json` | VETIA M2 · Manager (Coordinador) |

1. Importá primero los dos Workers. En sus nodos de Google Sheets reemplazá `REEMPLAZAR_CON_ID_DE_LA_PLANILLA` y elegí tus credenciales de Google y OpenAI. Guardá y publicá cada uno.
2. Importá el Manager. En los nodos `Delegar a Worker…` reemplazá `REEMPLAZAR_CON_ID_WORKER_1` y `REEMPLAZAR_CON_ID_WORKER_2` por los IDs de tus Workers (están en la URL de cada uno).
3. En `Log Telegram (observabilidad)` reemplazá `REEMPLAZAR_CON_TU_CHAT_ID`.

## Credenciales necesarias (sin valores)
| Credencial | Uso |
|---|---|
| OpenAI API | Modelo gpt-4o-mini |
| Google Service Account API | Lectura y escritura de la planilla |
| Telegram API | Log de observabilidad |

## Estructura
```
├── README.md
├── .gitignore
├── workflows/checkpoint1_emilce_caba.json
├── prompts/system_prompt_v1.md
├── data/VETIA_datos.xlsx        ← datos ficticios de prueba
└── docs/
    ├── casos_de_prueba.md
    └── execution_log.png        ← captura del caso 1 auditado
```

## Evidencia
![Execution log](docs/execution_log.png)

## Hoja de ruta
| Módulo | Evolución de VETIA |
|---|---|
| M1 | Agente comercial + 3 tools + vencimiento simple + log (esta entrega) |
| M2 | Coordinador + agentes de stock (lotes y criterio FEFO) y de facturación como sub-workflows |
| M3 | Memoria por cliente: historial de compras y detección de reposiciones |
| M4 | WhatsApp, CRM y agenda de viajantes |
| M5 | RAG sobre vademécum y fichas técnicas para sugerir alternativas |
| M6 | Pedidos por voz de los viajantes |

> Todos los datos de clientes y productos son ficticios.
