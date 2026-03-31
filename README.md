# Seguimiento de Tareas

**Sistema de seguimiento de órdenes de trabajo con alertas automáticas** — workflow en n8n que monitorea el avance de tareas desde Google Sheets, detecta cambios de estado, identifica estancamientos y entrega un reporte HTML por email dos veces por semana (o bajo demanda desde Telegram).

> ⚠️ El Sheet ID, email y credenciales han sido anonimizados. Ver [Configuración](#configuración) para adaptarlo a tu entorno.

---

## El problema que resuelve

Cuando un equipo gestiona decenas de órdenes de trabajo simultáneas en una hoja de cálculo, surgen estos problemas:

- Nadie sabe qué cambió desde la última revisión
- Las tareas estancadas pasan desapercibidas hasta que ya es tarde
- El seguimiento depende de que alguien revise manualmente la planilla
- Los reportes a gerencia se arman a mano, consumen tiempo y llegan tarde

Este workflow lo hace automáticamente: lee el estado actual, lo compara con el histórico, detecta cambios y estancamientos, y envía un reporte estructurado sin intervención humana.

---

## Arquitectura del sistema

```
[Schedule: lun/vie 7am]  ──┐
                            ├──→ Set Config ──→ Google Sheets (leer)
[Telegram: bajo demanda] ──┘         │
                                     ↓
                          Code: Filtrar OTs activas
                                     │
                                     ↓
                          Postgres: Leer snapshot anterior
                                     │
                                     ↓
                          Code: Calcular deltas + alertas
                                     │
                                     ↓
                          Postgres: Guardar snapshot actual
                                     │
                                     ↓
                          Code: Construir email HTML
                                     │
                                     ↓
                          Gmail: Enviar reporte
```

---

## Cómo funciona

### Dos modos de disparo
- **Automático**: se ejecuta los lunes y viernes a las 7am vía Schedule Trigger
- **Bajo demanda**: se dispara desde un bot de Telegram para obtener el reporte en cualquier momento

### Lectura de datos
Lee una hoja de Google Sheets con el listado de órdenes de trabajo activas. La fila de encabezados es configurable (por defecto: fila 4) para adaptarse a hojas con títulos o resúmenes en las primeras filas.

### Filtrado de OTs activas
Un nodo Code filtra únicamente las órdenes en estado activo, descartando las ya finalizadas o canceladas.

### Comparación con snapshot anterior
Consulta en PostgreSQL el último estado registrado de cada OT. Esto permite detectar:
- **Cambios de estado**: OTs que avanzaron o retrocedieron entre ejecuciones
- **Días en estado actual**: cuánto tiempo lleva una OT sin moverse

### Sistema de alertas por estancamiento
Evalúa cada OT contra umbrales configurables:

| Condición | Umbral por defecto | Tipo de alerta |
|-----------|-------------------|----------------|
| OT en estado inicial sin avance | 15 días | `ESTANCADA` |
| OT en etapa intermedia sin avance | 3 días | `PENDIENTE` |
| OT en etapas finales sin avance | 3 días | `ESTANCADA_POST_PROCESO` |

### Persistencia de snapshots
Guarda el estado completo de cada OT en la tabla `wf_seguimiento_snapshots` de PostgreSQL, con `run_id`, fecha, estado, días en estado y flag de cambio detectado. Esto construye un historial auditable ejecución a ejecución.

### Reporte HTML por email
Genera y envía un email HTML con cuatro secciones:

1. **Resumen ejecutivo**: total de OTs activas, cambios detectados, alertas activas y costo total
2. **Resumen por estado**: tabla con cantidad y costo acumulado por cada estado
3. **Cambios de estado**: OTs que cambiaron entre la ejecución anterior y la actual, con estado anterior y nuevo
4. **Alertas de estancamiento**: OTs que superaron los umbrales, con días acumulados en color (amarillo → naranja → rojo)

---

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Orquestación | n8n (self-hosted) |
| Fuente de datos | Google Sheets |
| Base de datos | PostgreSQL |
| Mensajería / demanda | Telegram Bot |
| Notificaciones | Gmail (OAuth2) |
| Lógica | JavaScript (nodos Code) |

---

## Resultado

| Métrica | Antes | Después |
|---------|-------|---------|
| Frecuencia de reporte | Cuando alguien lo hacía | Lunes y viernes automático |
| Tiempo en generar reporte | 30-60 min manual | 0 min (automático) |
| Detección de estancamientos | A ojo, con retraso | Alertas automáticas con días exactos |
| Historial de cambios | Ninguno | Auditable en PostgreSQL |
| Reporte bajo demanda | No disponible | Comando de Telegram |

---

## Requisitos

- n8n v1.x (self-hosted o cloud)
- PostgreSQL 13+
- Google Sheet con listado de órdenes de trabajo
- Cuenta de Gmail con OAuth2 configurado en n8n
- Bot de Telegram (opcional, para disparo bajo demanda)

### Estructura esperada del Google Sheet

La hoja debe tener al menos estas columnas (nombres adaptables en el código):

| Campo | Descripción |
|-------|-------------|
| `ot_number` | Identificador único de la orden |
| `nombre` | Descripción de la tarea |
| `estatus` | Estado actual |
| `jefe_grupo` | Responsable operativo |
| `coordinador` | Coordinador asignado |
| `fecha_inicio` | Fecha de inicio |
| `fecha_fin` | Fecha estimada de cierre |
| `costo` | Valor de la orden |

---

## Estructura de la base de datos

El workflow usa automáticamente la tabla `wf_seguimiento_snapshots`. Créala antes de la primera ejecución:

```sql
CREATE TABLE IF NOT EXISTS wf_seguimiento_snapshots (
  id               SERIAL PRIMARY KEY,
  run_id           VARCHAR(30),
  run_date         TIMESTAMP,
  ot_number        VARCHAR(50),
  anexo            VARCHAR(50),
  nombre           TEXT,
  tarea            VARCHAR(100),
  descripcion      TEXT,
  estatus          VARCHAR(50),
  jefe_grupo       VARCHAR(100),
  coordinador      VARCHAR(100),
  fecha_inicio     DATE,
  fecha_fin        DATE,
  costo            NUMERIC(12,2),
  dias_en_estatus  INTEGER DEFAULT 0,
  cambio_detectado BOOLEAN DEFAULT false,
  estatus_anterior VARCHAR(50),
  created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_snapshots_ot ON wf_seguimiento_snapshots(ot_number);
CREATE INDEX IF NOT EXISTS idx_snapshots_run ON wf_seguimiento_snapshots(run_id);
```

---

## Configuración

Edita el nodo **"Set Config (Schedule)"** y **"Set Config (Telegram)"** al inicio del workflow:

| Parámetro | Descripción | Ejemplo |
|-----------|-------------|---------|
| `sheet_id` | ID de tu Google Sheet | `YOUR_GOOGLE_SHEET_ID` |
| `sheet_tab` | Nombre de la pestaña | `"Mis Tareas"` |
| `header_row` | Fila donde están los encabezados | `4` |
| `email_to` | Destinatario del reporte | `"equipo@empresa.com"` |
| `umbral_post_construccion` | Días de alerta en etapas finales | `3` |
| `umbral_por_construir` | Días de alerta en etapa inicial | `15` |

### Ajustar los estados
Los estados que activan alertas de estancamiento se definen en el nodo **"Code - Compute Deltas + Alerts"**. Edita el array `statusPostConstruccion` con los estados que correspondan a las etapas finales de tu proceso.

---

## Estructura del repositorio

```
n8n-task-tracker/
├── WF_SEGUIMIENTO_TAREAS.json
└── README.md
```

---

## Notas de seguridad

- El workflow exportado no contiene credenciales reales — n8n exporta solo IDs de credencial, que no funcionan en otro servidor
- El Sheet ID y el email han sido reemplazados por placeholders
- Se recomienda usar variables de entorno en n8n para valores sensibles en producción

---

*Parte del portafolio de [William Rosales](https://github.com/datawilly) — Arquitecto de Automatización Operativa*
