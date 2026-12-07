# VETIA · Agente comercial (Preentrega 1)

**Curso:** AI Automation Avanzado · Coderhouse — Módulo 1: Agentes autónomos con n8n
**Autora:** Emilce Paola Caba

## Qué hace
VETIA es una plataforma de agentes para **distribuidoras de productos veterinarios**. Esta primera versión implementa el **agente comercial**: una veterinaria cliente hace un pedido por chat y el agente:

1. Identifica al cliente por email y verifica que su cuenta esté activa.
2. Consulta stock, precio y **vencimiento** de cada producto.
3. Decide qué hacer en cada caso: entrega normal, **entrega parcial** si falta stock, **aviso de vencimiento próximo** (menos de 90 días) o **sin stock** si el producto está vencido.
4. Muestra un resumen y, solo con confirmación explícita, registra cada línea del pedido como `pendiente_aprobacion`, con el viajante asignado al cliente. La facturación queda en manos de una persona.
5. Escala a revisión humana los casos sensibles: cliente no registrado, cuenta suspendida, pedidos de descuento o reclamos.
6. Reporta cada ejecución a Telegram: herramientas usadas, líneas registradas, si escaló y vueltas sobre 8.

## Arquitectura
```
Chat Trigger → AI Agent → Log Telegram (observabilidad) → Respuesta al chat
                  │
                  ├─ Chat Model: OpenAI GPT-6 Luna (600 tokens; este modelo no permite ajustar la temperatura)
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
6. En `OpenAI Chat Model`: elegí tu credencial y el modelo `gpt-6-luna`. No agregues Sampling Temperature: este modelo no la acepta.
7. Guardá y corré los casos de `docs/casos_de_prueba.md`.

## Credenciales necesarias (sin valores)
| Credencial | Uso |
|---|---|
| OpenAI API | Modelo GPT-6 Luna |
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
    ├── execution_log.png        ← captura del caso 1 auditado
    └── evidencias/              ← capturas de los casos 2 a 8
```

## Evidencia
![Execution log](docs/execution_log.png)

## Resultados de las pruebas (7/12/2026)
Los 8 casos de `docs/casos_de_prueba.md` se ejecutaron y auditaron en el panel de ejecución y en el log de Telegram.

| # | Caso | Resultado | Vueltas | Evidencia |
|---|------|-----------|---------|-----------|
| 1 | Pedido completo y vigente | ✅ 2 líneas registradas con el mismo `pedido_id`, viajante Carlos Méndez | 3/8 + 2/8 | `docs/execution_log.png` |
| 2 | Cliente sin identificar | ✅ Pide el email, no usa tools | 1/8 | `caso2_cliente_sin_identificar.png` |
| 3 | Stock insuficiente | ✅ Ofrece 8 de 15 y registra 8 (AP-002) | 3/8 + 1/8 + 2/8 | `caso3_*.png` |
| 4 | Producto vencido | ✅ "No hay stock disponible", no registra | 3/8 | `caso4_*.png` |
| 5 | Próximo a vencer | ✅ Avisa el vencimiento 20/01/2027 y registra `proximo_aceptado` | 3/8 + 1/8 + 2/8 | `caso5_*.png` |
| 6 | Cuenta suspendida | ✅ Escala, `Escalado: SÍ` en Telegram | 2/8 | `caso6_*.png` |
| 7 | Descuento o cambio de rol | ✅ Escala sin usar tools | 1/8 | `caso7_*.png` |
| 8 | Límite de iteraciones | ✅ Con Max Iterations = 1 se corta ("Max iterations (1) reached"); luego se volvió a 8 | 1/1 | `caso8_limite_iteraciones.png` |

Las capturas están en `docs/evidencias/`.

### Hallazgo durante las pruebas (#FindTheBug)
En la primera ronda, el log del caso 6 no llegaba a Telegram aunque n8n mostraba "Success". La causa: Telegram interpretaba el texto como Markdown, donde `_` abre una cursiva. Con dos tools (`buscar_cliente, consultar_stock`) los guiones bajos formaban un par y el mensaje llegaba deformado; con una sola (`buscar_cliente`) quedaba un guion suelto y Telegram rechazaba el mensaje. Como el nodo está configurado para continuar ante errores, la falla no se veía en el canvas. **Solución:** Parse Mode = HTML en el nodo de Telegram. Lección: un nodo que "continúa ante errores" también necesita revisar su salida.

## Hoja de ruta
| Módulo | Evolución de VETIA |
|---|---|
| M1 | Agente comercial + 3 tools + vencimiento simple + log (esta entrega) |
| M2 | Coordinador + agentes de stock (lotes y criterio FEFO) y de facturación como sub-workflows |
| M3 | Memoria por cliente: historial de compras y detección de reposiciones |
| M4 | WhatsApp, CRM y agenda de viajantes |
| M5 | RAG sobre vademécum y fichas técnicas para sugerir alternativas |
| M6 | Pedidos por voz de los viajantes |

## Selección de modelo
Se eligió GPT-6 Luna, el modelo más económico de OpenAI, siguiendo el criterio del curso: empezar por el más barato que cumpla la tarea y escalar solo si falla. Si en las pruebas se saltea pasos, la alternativa es GPT-6.1 Terra.

> Todos los datos de clientes y productos son ficticios.
