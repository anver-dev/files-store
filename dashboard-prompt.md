Actualiza el diseño y la estructura de la página existente del **Dashboard General** (actualmente titulada "Dashboard Interno HITSS" / "Dashboard General") en este proyecto **Astro** para migrarla al nuevo diseño **API Migration Manager**.

## 1. Reglas de implementación (obligatorias)
1. **Inspecciona primero el código existente** (layouts, páginas `.astro`, componentes, estilos actuales, lógica de carga de datos, filtros, gráficas de dona y conexión con Jira) antes de modificar nada.
2. **Conserva 100% la lógica y los datos reales**: no reemplaces datos dinámicos (conteos de APIs, endpoints, NOVA, waves, estatus, sesión de Jira, navegación existente) por valores hardcodeados. Si alguna sección nueva (p. ej. chips de GitHub/ServiceNow, barra de filtros de fixVersion, tabla de Assignees o Issues) aún no tiene fuente de datos en el proyecto, deja la estructura y los tipos listos con manejo limpio de estado vacío/desconectado o con props opcionales, sin inventar datos falsos en producción.
3. **Respeta el sistema de estilos del proyecto**: no instales Tailwind ni dependencias nuevas salvo que ya existan en `package.json`. Define los tokens de diseño como variables CSS en el archivo global/layout para que sean reutilizables en todas las vistas.
4. **Prioriza reutilización de componentes Astro** (o del framework de islas que ya use el proyecto): crea componentes limpios para `Sidebar`, `Topbar`, `ConnectionChip`, `KpiCard`, `DomainCard`, `StatTile`, `AssigneeTable`, `IssuesTable` y `SubtasksModal`.

---

## 2. Sistema de diseño (Tokens exactos)

Usa la fuente **Inter** (`400`, `500`, `600`, `700`, con fallback `system-ui, -apple-system, sans-serif`) y define estas variables CSS exactas:

```css
:root {
  /* Superficies y fondos */
  --bg-app: #f4f6fa;
  --bg-surface: #ffffff;
  --bg-subtle: #f1f4f9;
  --bg-sidebar: #14152b;
  --bg-sidebar-active: #282a45;

  /* Bordes */
  --border-default: #e3e8f0;

  /* Marca y acentos */
  --accent-sidebar: #db0011;
  --brand-primary: #1d4ed8;
  --brand-primary-soft: #e8eeff;

  /* Tipografía */
  --text-primary: #0f172a;
  --text-secondary: #5b6578;
  --text-muted: #94a0b4;
  --text-on-dark: #ffffff;
  --text-on-dark-muted: #a9adc1;

  /* Estados semánticos */
  --status-done: #16a34a;
  --status-done-soft: #e6f6ec;
  --status-progress: #2563eb;
  --status-progress-soft: #e8eeff;
  --status-review: #f59e0b;
  --status-review-soft: #fef3d9;
  --status-blocked: #dc2626;
  --status-blocked-soft: #fde8e8;
  --status-todo: #94a0b4;
  --status-todo-soft: #eef1f6;
}
```

---

## 3. Cambios exactos por sección (Actual → Nuevo diseño)

### A. Layout general
- Contenedor raíz `display: flex; min-height: 100vh; background: var(--bg-app);`.
- **Sidebar izquierdo oscuro fijo** de `260px` de ancho (`flex-shrink: 0`) + **área principal (`Main`)** fluida (`flex: 1; min-width: 0; padding: 28px; display: flex; flex-direction: column; gap: 20px;`).

### B. Sidebar oscuro (reemplaza el sidebar claro actual "Dashboard Interno HITSS")
- Fondo `var(--bg-sidebar)` (`#14152b`), `padding: 20px`, `display: flex; flex-direction: column; gap: 20px;`.
- **Bloque Brand (superior):**
  - Badge cuadrado/redondeado `background: var(--accent-sidebar)` (`#db0011`), `border-radius: 8px`, `padding: 8px`, texto `"API"` (`12px`, `font-weight: 700`, `#ffffff`).
  - A la derecha (`gap: 10px`): título `"Migration Manager"` (`14px`, `600`, `#ffffff`) y subtítulo `"APIs · Jira · Waves"` (`11px`, `400`, `#a9adc1`).
- **Grupos de navegación** (títulos de grupo en `10px`, `600`, uppercase, `letter-spacing: 1px`, `#a9adc1`, `padding: 6px 12px`; ítems de `13px`, `padding: 9px 12px`, `border-radius: 8px`, color `#a9adc1`; ítems hijos/waves con `padding-left: 28px`; ítem activo con `background: var(--bg-sidebar-active)`, `border-left: 3px solid var(--accent-sidebar)`, `border-radius: 2px`, texto `#ffffff` `600`):
  - **DASHBOARDS**: `Overview` (activo por defecto en esta vista), `KPIs`, `Nova & Avon`.
  - **WAVES**: `Banking 2.0` (con sub-ítems indentados de sus waves dinámicas: `nova_b2_wave_1`, `nova_b2_wave_2`, etc.), `MOBILE` (y sus waves si se expande), `Offers`, `L4`.
  - **GESTIÓN**: `Projects`, `Reportes`, `Governance` (reemplaza etiqueta "A&CS Governance"), `CHG Validator`, `Procesos`.
  - *(Mantén funcionales todas las rutas actuales del proyecto y agrega estado hover sutil en ítems inactivos).*
- **Pie del sidebar (reemplaza el bloque "Conexión Jira" actual):**
  - Empujar al fondo con `margin-top: auto`.
  - Tarjeta de usuario con `border: 1px solid rgba(169, 173, 193, 0.45)` (o `#a9adc1`), `border-radius: 10px`, `padding: 10px`, `gap: 10px`: avatar circular de `32px` (`#1d4ed8`) + identificador del usuario conectado (ej. `45264676`, `13px`, `600`, `#ffffff`).

### C. Topbar del área principal
- `display: flex; align-items: center; justify-content: space-between; gap: 16px; flex-wrap: wrap;`.
- **Izquierda (jerarquía tipográfica):**
  - Overline: `DASHBOARD GENERAL` (`11px`, `600`, uppercase, `letter-spacing: 1px`, `#94a0b4`).
  - Título H1: `Migración de APIs` (`26px`, `700`, `#0f172a`).
  - Subtítulo: `Seguimiento por dominio, wave y fixVersion con datos de Jira.` (`13px`, `400`, `#5b6578`).
- **Derecha (`gap: 10px`, alineados al centro):**
  - **Connection Chips** (`border-radius: 99px`, `padding: 5px 10px`, `gap: 6px`, punto circular de `7px`, texto `11px`, `600`):
    - `Jira · v1.5.0` (o versión/estado dinámico real de Jira), `GitHub`, `ServiceNow`.
    - Variantes de estado: **Conectado** (`#e6f6ec` / `#16a34a`), **Expirando / Alerta** (`#fef3d9` / `#f59e0b`), **Desconectado** (`#fde8e8` / `#dc2626`).
    - Permitir acción de conectar/desconectar Jira (conservando la funcionalidad que antes estaba en el botón "Desconectar" del sidebar).
  - **Gear Button** (`36px × 36px`, `border-radius: 8px`, `background: #ffffff`, `border: 1px solid #e3e8f0`, ícono de engrane `18px`; al abrir menú: `background: #e8eeff`, `border-color: #1d4ed8`). Al hacer clic despliega un menú flotante (`background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 10px`, sombra suave) con las opciones `Configuración IA` y `Configuración global`.

### D. Barra de filtros (Filter Bar)
- Tarjeta blanca (`background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 12px`, `padding: 16px`, `display: flex; align-items: flex-end; gap: 16px;`).
- Campos con label superior (`10px`, `600`, uppercase, `letter-spacing: 1px`, `#94a0b4`) e input/select (`background: #f1f4f9`, `border: 1px solid #e3e8f0`, `border-radius: 8px`, `padding: 10px 12px`, `13px`, `#0f172a`):
  1. `PROYECTO` (ancho base `200px`, ej. `MXMS`)
  2. `FIX VERSION` (`flex: 1`, ej. `26Q4-NOVA-SHP-Banking-Demises`)
  3. `DOMINIO` (ancho base `180px`, selector: `Todos`, `Banking 2.0`, `MOBILE`, `Offers`, `L4`)
  4. Botón primario `Consultar Jira` (`background: #1d4ed8`, texto `#ffffff` `13px` `600`, `padding: 11px 22px`, `border-radius: 8px`, hover ligeramente más oscuro).

### E. Leyenda de importancia + Fila de 5 KPI Cards (reemplaza la tarjeta "Resumen global" de 3 cajas)
- **Leyenda de importancia** justo encima de los KPIs (`display: flex; gap: 16px; align-items: center;`, `12px`, `500`, `#5b6578`):
  - Cuadro `10px × 10px` (`border-radius: 2px`) + texto: `#dc2626` **Alta** · `#f59e0b` **Seguimiento** · `#1d4ed8` **Informativa**.
- **KPI Row**: grid de **5 columnas iguales** (`gap: 16px`).
- Cada **KPI Card**: `background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 12px`, `padding: 18px`, `position: relative; overflow: hidden;`, con una **barra superior de `4px` de alto** de lado a lado indicando el nivel de importancia:
  1. `NOVA (prioridad)` — barra `#dc2626` (Alta) — cifra grande (`32px`, `700`, `#0f172a`) + sufijo alineado a la base (`12px`, `400`, `#94a0b4`, ej. `38%`).
  2. `En progreso / Cerrados` — barra `#f59e0b` (Seguimiento) — ej. `0 / 0` + `sin cambios`.
  3. `Issues del release` — barra `#f59e0b` (Seguimiento) — ej. `35` + `fixVersion`.
  4. `Total APIs` — barra `#1d4ed8` (Informativa) — ej. `68` + `SAPIs + PAPIs`.
  5. `Endpoints activos` — barra `#1d4ed8` (Informativa) — ej. `161` + `en 4 dominios`.

### F. Grid de Dominios (cambia de 2×2 actual a 4 columnas en una sola fila en desktop)
- Grid de **4 columnas iguales** en desktop (`grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px;`), colapsando a 2 columnas en tablet/laptop estrecho y 1 columna en móvil.
- Tarjetas: `Banking 2.0`, `MOBILE`, `Offers`, `L4`.
- Estructura interna de cada tarjeta (`background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 12px`, `padding: 18px`, `display: flex; flex-direction: column; gap: 14px;`):
  1. **Encabezado compacto**: título (`15px`, `600`, `#0f172a`) + subtítulo en una sola línea (`12px`, `400`, `#5b6578`, formato `SAPIs y PAPIs · N waves`, o `SAPIs y PAPIs` si no tiene waves). Eliminar la línea redundante "Actualizado: X APIs y Y endpoints activos".
  2. **Fila de 3 Stat Tiles** (`grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px;`):
     - Reemplazar las cajas con borde actuales por tiles suaves sin borde: `background: #f1f4f9`, `border-radius: 8px`, `padding: 10px`, `gap: 2px`.
     - Etiquetas cortas (`10px`, `500`, `#94a0b4`): `APIs`, `Endpoints`, `NOVA`.
     - Valores (`18px`, `700`, `#0f172a`).
  3. **Gráfica de dona + leyenda compacta** (`display: flex; align-items: center; gap: 14px;`):
     - **Donut de `88px × 88px`** limpio, **sin el texto "Estatus" en el centro**, usando los colores semánticos: Completado `#16a34a`, Pend. revisión `#f59e0b`, En progreso `#2563eb`.
     - **Leyenda vertical** a la derecha (`gap: 5px`): punto circular `8px` + texto `11px` `#5b6578` en formato compacto `Completado · 20`, `Pend. revisión · 2`, `En progreso · 1` (sin separar los números hasta el borde derecho).

### G. Tablas inferiores (ancho completo, apiladas con `gap: 16px`)
1. **Tarjeta `Assignees del release`**:
   - `background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 12px`, `padding: 18px`, título `15px` `600`.
   - Encabezado de tabla (`background: #f1f4f9`, `border-radius: 6px`, `padding: 8px 12px`, `10px`, `600`, `#94a0b4`): `ASIGNADO` (`flex: 1`) y columnas numéricas alineadas a la derecha (`width: 64px` cada una): `TO DO`, `PROG`, `DONE`, `TOT`.
   - Filas (`padding: 10px 12px`, `border-bottom: 1px solid #e3e8f0`, `12px`; nombre y `TOT` en `#0f172a`, resto en `#5b6578`).
   - Fila resumen `TOTAL RELEASE` (`background: #f1f4f9`, `12px`, `600`) y pie sutil (`11px`, `#94a0b4`, ej. `Mostrando top 3 de 10.`).

2. **Tarjeta `Issues relacionados al fixVersion`**:
   - `background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 12px`, `padding: 18px`.
   - Encabezado con título `15px` `600` a la izquierda y control/selector `Agrupar por: Ninguno` a la derecha (`background: #f1f4f9`, `border: 1px solid #e3e8f0`, `border-radius: 8px`, `padding: 6px 12px`, `12px`, `500`, `#5b6578`).
   - Cabecera de columnas (`background: #f1f4f9`, `border-radius: 6px`, `padding: 8px`, `10px`, `600`, `letter-spacing: 0.8px`, `#94a0b4`): `KEY` (`90px`), `RESUMEN` (`flex: 1`), `ESTADO` (`80px`), `ASIGNADO` (`170px`), `PRIORIDAD` (`64px`), `CREADO` (`80px`).
   - Cada fila (`border-bottom: 1px solid #e3e8f0`, `padding: 10px 8px`, hover sutil y cursor pointer):
     - `KEY`: `12px`, `600`, `#1d4ed8`.
     - `RESUMEN`: primera línea con título del issue (`12px`, `500`, `#0f172a`) + contador `• N subtareas` (`11px`, `#5b6578`); segunda línea con botón compacto de subtareas (`background: #e8eeff`, `border-radius: 4px`, `padding: 4px 5px`, ícono `12px`) seguido de **Subtask Chips** (`background: #ffffff`, `border: 1px solid #e3e8f0`, `border-radius: 4px`, `padding: 3px 6px`, `gap: 4px`, ícono de estado `12px` + texto `11px` `500` `#5b6578`, ej. `Monitoring`, `Backend`, `DevOps`, `Governance`, `Operation`).
     - `ESTADO`: Badge pill (`border-radius: 99px`, `padding: 3px 10px`, `11px`, `600`) con colores semánticos (`LISTO` verde, `EN PROGRESO` azul, `REVISIÓN` ámbar, `BLOQUEADO` rojo, `NO LONGER REQUIRED` / `TO DO` gris).
     - `ASIGNADO` y `PRIORIDAD`: `12px`, `#0f172a`. `CREADO`: `12px`, `#5b6578`.

3. **Modal de Detalle de subtareas (interacción al hacer clic en una fila de Issue o su botón de subtareas)**:
   - Backdrop oscuro semitransparente con modal centrado (`background: #ffffff`, `border-radius: 16px`, `padding: 24px`, `max-width: 680px`, `width: 92%`).
   - Header con título completo del issue + botón cerrar (`×`) + subtítulo `N SUBTAREAS` (`11px` uppercase `#94a0b4`).
   - Leyenda horizontal de estados: `Done` (check verde), `In progress` (reloj ámbar), `To do` (círculo azul), `No longer required` (prohibido rojo).
   - Lista de tarjetas de subtareas (`border: 1px solid #e3e8f0`, `border-radius: 10px`, `padding: 12px 14px`) mostrando chip de clave (`#e8eeff` / `#1d4ed8`), asignado (`#5b6578`), título de la subtarea (`#0f172a`) y badge de estado a la derecha.
   - Botón inferior ancho completo `Cerrar` (`border: 1px solid #e3e8f0`, `border-radius: 8px`, `padding: 10px`).

---

## 4. Responsividad y verificación
- Asegura que en `1440px` coincida visualmente con la distribución de 5 KPI cards en fila y 4 tarjetas de dominio en fila; en pantallas medianas (`< 1200px`) los KPIs pasen a grid adaptable (`repeat(auto-fit, minmax(190px, 1fr))`), los dominios a 2 columnas y las tablas tengan scroll horizontal limpio (`overflow-x: auto`); en móvil el sidebar sea colapsable.
- Verifica que la compilación de Astro (`npm run build` / `pnpm build`) termine sin errores ni advertencias de tipos y comprueba visualmente la página levantando el servidor local.

Quiero rediseñar el estilo visual y la interactividad de mi componente de React Flow (API Tree Visualizer) para que pase de un tema oscuro con nodos sólidos a un diseño de diagrama de arquitectura claro, limpio y técnico.

Por favor, implementa los siguientes cambios manteniendo la lógica actual de carga de datos y el árbol de dependencias:

### 1. Canvas y Tema Visual
- Cambia el fondo del contenedor de React Flow a un tono claro minimalista (`#f8f9fa` o `#f4f5f7`) con un `<Background variant="dots" gap={20} size={1} color="#d1d5db" />`.
- Reemplaza los controles por defecto por controles minimalistas flotantes en la esquina inferior izquierda (fondo blanco, borde sutil `#e5e7eb`, esquinas redondeadas) y oculta o haz opcional el `<MiniMap />`.
- Agrega una leyenda horizontal discreta en la parte inferior izquierda que indique el significado de los estilos de línea (ej. línea sólida azul = llamada API/HTTPS, línea punteada gris/verde = MQ / Transformer ISM).

### 2. Nodos Personalizados (Custom Nodes)
- Rediseña los nodos para que sean tarjetas blancas (`bg-white`) con borde fino (`1px solid #e2e8f0`), esquinas redondeadas (`rounded-xl`) y sombra muy sutil (`shadow-sm`).
- Estructura interna de cada tarjeta:
  - **Encabezado:** Pequeño ícono o badge de color según el tipo de capa (`Experience API`, `Process API`, `System API`, `Transformer ISM`), nombre del servicio en negrita (`font-semibold text-slate-900`) y subtítulo técnico en fuente monoespaciada (`text-xs text-slate-500 font-mono`).
  - **Cuerpo (opcional/compacto):** Si el nodo tiene metadatos clave (ej. ambiente, protocolo o cantidad de operaciones), muéstralos como pequeños chips/pills internos con fondo `bg-slate-50` y borde `border-slate-200`.
- **Estado seleccionado/activo:** Cuando un nodo esté seleccionado, dale un borde de acento de 2px con el color de su capa y un fondo muy suavemente tintado (ej. `bg-blue-50/40` o `bg-emerald-50/40`).

### 3. Agrupación por Capas (Opcional / Subflows)
- Agrupa visualmente los nodos según su capa arquitectónica (Experience, Process, System, Backends/Transformers) dentro de contenedores padre (Group Nodes) con fondo semitransparente, borde punteado (`border-dashed border-slate-300`), esquinas redondeadas y una etiqueta en la esquina superior izquierda en mayúsculas, negrita y tamaño pequeño (`text-[10px] tracking-wider uppercase text-slate-500`).

### 4. Aristas (Edges) y Etiquetas
- Usa `type: 'smoothstep'` con puntas de flecha (`MarkerType.ArrowClosed`) limpias y discretas.
- Diferencia las conexiones visualmente: líneas sólidas para llamadas HTTP/REST y líneas punteadas (`strokeDasharray: '5,5'`) para colas MQ o transformadores.
- Haz las etiquetas de las aristas más compactas: píldoras blancas con borde fino (`bg-white border border-slate-200 text-slate-600 text-[10px] font-mono px-2 py-0.5 rounded-full`). Si el path es muy largo, truncalo visualmente en el diagrama (ej. mostrar solo el recurso final o el método + verbo) y muestra el path completo en el panel de detalles o en un tooltip.

### 5. Interactividad: Focus & Dimming
- Implementa un estado de enfoque al hacer clic en un nodo:
  - El nodo seleccionado, sus nodos padre/hijo directos y las aristas que los conectan deben mantenerse al 100% de opacidad y con el color de acento activo.
  - Todos los demás nodos y aristas no relacionados deben atenuarse suavemente (`opacity: 0.25`, con transición CSS `transition-opacity duration-200`).
  - Al hacer clic en el fondo del canvas (pane), restaura todos los nodos y aristas al 100% de opacidad.

### 6. Panel Lateral de Detalles (Inspector)
- Rediseña el panel derecho para que tenga una estética editorial limpia (fondo blanco, borde izquierdo `#e5e7eb`, buen padding):
  - **Cabecera:** Etiqueta de categoría en mayúsculas (`EXPERIENCE API` / `SYSTEM API`), título grande del componente y subtítulo con el archivo/ruta.
  - **Secciones claras:** Divide la información en bloques con títulos pequeños en mayúsculas (`CONFIGURACIÓN`, `ENDPOINTS / PATHS`, `CONEXIONES`).
  - **Sección de Conexiones:** Muestra una lista limpia de hacia dónde se conecta el nodo seleccionado usando flechas (`→`) y permitiendo hacer clic en cada conexión para navegar/enfocar ese nodo en el grafo.
