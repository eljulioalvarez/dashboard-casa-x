# CLAUDE.md — Design System & Figma Integration Rules

Guía para que Claude (y el MCP de Figma) integren diseños en este proyecto de forma
consistente. **Lee este archivo antes de generar o modificar UI.**

> Idioma del producto: **español (es-MX)**. Toda la UI, copy, fechas y mensajes van en español.

---

## 0. TL;DR / Resumen del proyecto

`dashboard-casa-x` es una **aplicación de una sola página en un único archivo**:
[`index.html`](./index.html) (~2900 líneas). No hay framework, ni bundler, ni
`package.json`. Es **HTML + CSS embebido + JavaScript vanilla**, con tema oscuro,
persistencia en `localStorage` y dos dependencias por CDN (Chart.js y jsPDF).

Regla de oro: **todo cambio de UI se hace dentro de `index.html`.** No introduzcas
React/Vue, Tailwind, Sass, ni un sistema de build salvo que el usuario lo pida
explícitamente. Mantén el estilo del código que ya existe.

---

## 1. Token Definitions (Design Tokens)

### Dónde
Tokens definidos como **CSS Custom Properties** en `:root`, dentro del bloque
`<style>` de `index.html` (≈ líneas 106–120).

### Formato / estructura
Un único tema **oscuro** (`color-scheme: dark`). Valores hex planos, sin escalas
numéricas ni capas semánticas separadas:

```css
:root {
    --primary:   #e8eef2;   /* texto claro / azul muy claro */
    --secondary: #c5cfd8;   /* texto secundario / atenuado */
    --accent:    #f39c12;   /* naranja de marca (acción principal) */
    --success:   #27ae60;
    --warning:   #f39c12;   /* == accent */
    --danger:    #e74c3c;
    --light:     #2a2a3e;   /* superficie elevada (inputs, métricas) */
    --text:      #e8eef2;   /* color de texto base */
    --border:    #404050;
    --bg-dark:   #1a1a2e;   /* fondo de página (body) */
    --bg-darker: #0f0f1e;
    --card-bg:   #252539;   /* fondo de tarjetas / header / modales */
    color-scheme: dark;
}
```

### Transformación de tokens
**No existe** ningún sistema de transformación (Style Dictionary, Tokens Studio,
etc.). Los tokens se consumen directamente con `var(--nombre)`.

### Reglas al traer tokens de Figma
- Mapea las **Variables de Figma a estas CSS Custom Properties**. Si una variable de
  Figma no tiene equivalente, **añádela a `:root`** siguiendo la misma convención
  `--kebab-case` antes de usarla.
- **No hardcodees hex** en reglas nuevas: usa `var(--…)`. Excepción tolerada (ya
  presente en el código): los `rgba()` con opacidad para fondos de estado
  (p. ej. `rgba(231, 76, 60, 0.15)` para `danger`) y variantes de texto claras de
  badges (`#ff6b6b`, `#ffa94d`, `#51cf66`, `#74c0fc`).
- Conserva la **paleta de marca**: el acento es **naranja `#f39c12`**.

### ⚠️ Gotcha (deuda técnica conocida)
Hay estilos *inline* en plantillas JS que referencian variables **no definidas** en
`:root` — `--text-dark`, `--text-muted`, `--primary` usado como fondo de botón con
texto blanco (líneas ~1198, 1263–1278, 1709–1716). Estas resuelven a vacío y caen al
valor por defecto del navegador. Al tocar esas zonas, **prefiere las variables reales**
(`--text`, `--secondary`, `--accent`) en lugar de propagar las rotas.

---

## 2. Component Library

### Dónde / arquitectura
**No hay librería de componentes** ni archivos de componentes. Los "componentes" son
**clases CSS** en el bloque `<style>`, instanciadas como HTML estático (en el `<body>`)
o como **template strings** generadas por JS (`element.innerHTML = \`...\``).

### Catálogo de clases (úsalas; no inventes equivalentes)
| Componente            | Clase(s)                                                        |
|-----------------------|-----------------------------------------------------------------|
| Contenedor de página  | `.container` (max-width 1400px, centrado)                       |
| Encabezado            | `.header`, `.header h1`, `.header-info`                         |
| Navegación por pestañas | `.tabs`, `.tab-btn`, `.tab-btn.active`, `.tab-content`, `.tab-content.active` |
| Tarjeta               | `.card`, `.card.urgent`, `.card.important`, `.card-header`, `.card-title`, `.card-meta` |
| Badge / etiqueta      | `.badge` + `.urgent` / `.important` / `.success` / `.info`      |
| Ítem de tarea         | `.task-item`, `.task-checkbox`, `.task-content`, `.task-text`, `.task-meta`, `.task-due-date`, `.task-actions`, `.task-btn` |
| Tarea arrastrable     | `.task-draggable` (+ `.dragging`, `.drag-over`, `.urgent-task`), `.task-drag-*` |
| Modal                 | `.modal`, `.modal.active`, `.modal-content`, `.modal-title`, `.modal-field`, `.modal-actions`, `.modal-btn` (+ `.save` / `.cancel`) |
| Botón                 | `.btn` + `.btn-primary` / `.btn-secondary` / `.btn-sm`, `.button-group` |
| Métrica (KPI)         | `.metric-box`, `.metric-value`, `.metric-label`                 |
| Grids                 | `.grid-2`, `.grid-3`                                            |
| Tabla                 | `table`, `th`, `td`, `.status-badge` (+ `.success`/`.warning`/`.danger`) |
| Estados               | `.loading`, `.spinner`, `.error`, `.success-msg`, `.empty-state`, `.no-tasks-message` |
| Filtros               | `.filter-bar`                                                   |
| Agrupación por día    | `.day-group`, `.day-header`, `.day-tasks`                       |
| Pie de página         | `.footer`                                                       |

### Documentación / Storybook
No existe. Este archivo es la referencia de componentes.

### Reglas al traer componentes de Figma
1. **Reutiliza antes de crear.** Si el diseño de Figma es un botón/tarjeta/badge/modal,
   úsalo con las clases existentes. No dupliques estilos.
2. Si necesitas una **variante nueva**, añade una clase modificadora siguiendo el patrón
   existente (p. ej. `.badge.<estado>`, `.btn-<tipo>`), no estilos inline.
3. Patrones de espaciado/forma actuales: `border-radius` 4px (controles), 6px (tarjetas/
   métricas), 8px–12px (modales/badges); `padding` típico 10–20px; `gap` 8–20px.
4. Sombra estándar de superficie: `box-shadow: 0 2px 8px rgba(0,0,0,0.3)`.
5. Transición estándar: `transition: all 0.2s ease` (botones) / `0.3s ease` (tabs).

---

## 3. Frameworks & Libraries

- **UI framework:** ninguno. **JavaScript vanilla** (funciones globales en `window`,
  handlers `onclick="..."` inline).
- **Styling:** CSS plano en un único `<style>` embebido. Sin Tailwind/Sass/CSS-in-JS.
- **Build / bundler:** **ninguno.** Se abre `index.html` directamente en el navegador.
- **Dependencias (CDN):**
  - `chart.js@4.5.0` — gráficas (`new Chart(...)`).
  - `jspdf@2.5.1` — exportación a PDF.
- **Persistencia:** `localStorage` (no hay backend ni API; ver §7).

Regla: no agregues dependencias npm ni un paso de compilación. Si una integración de
Figma requiere una librería, **propónlo primero** vía pregunta al usuario.

---

## 4. Asset Management

- **No hay carpeta de assets** ni imágenes locales: el repo es solo `index.html`.
- Las dependencias visuales externas son los **scripts CDN**.
- No hay CDN propio, ni pipeline de optimización de imágenes.

### Reglas al traer assets de Figma
- Evita imágenes de mapa de bits salvo necesidad real. Prefiere **CSS** (colores,
  bordes, sombras) y **SVG inline** para ilustraciones simples (ya se usa SVG inline en
  `.empty-state svg`).
- Si hay que incrustar una imagen, usa **data URI** o un **SVG inline** dentro del HTML
  para mantener el modelo de archivo único; no introduzcas archivos sueltos sin acordarlo.

---

## 5. Icon System

- **Iconos = emoji Unicode** en el texto. No hay set de iconos ni sprites.
  Ejemplos: pestañas `📈 🚀 📧 📅 ⌛ ✅`; acciones `➕ 📧 🚀 ✏️ ✕ 🏷️ 🚫`.
- Excepción: `.empty-state` usa un `<svg>` inline.

### Reglas al traer iconos de Figma
- Mantén la convención **emoji** para iconografía de UI, salvo que el usuario pida lo
  contrario. Si un icono de Figma no tiene emoji razonable, usa **SVG inline** (sin
  dependencias de librerías de iconos).
- No hay convención de nombres de archivos de icono (no aplica, son inline).

---

## 6. Styling Approach

- **Metodología:** CSS global con **selectores de clase** estilo BEM ligero
  (`bloque` + `.modificador`, p. ej. `.card.urgent`, `.btn-primary`). Sin CSS Modules ni
  styled-components.
- **Reset global:** `* { margin:0; padding:0; box-sizing:border-box; }`.
- **Tipografía base:** `font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;`
  `line-height: 1.6`. Tamaños comunes: 11–13px (meta/labels), 14–16px (cuerpo/títulos),
  28px (h1), 32px (`.metric-value`).
- **Responsive:** un solo breakpoint — `@media (max-width: 768px)` colapsa
  `.grid-2`/`.grid-3` a una columna y hace scroll horizontal en `.tabs`. Diseño
  **desktop-first**, ancho máx. 1400px.
- **Animaciones:** keyframes `fadeIn` (tab-content) y `spin` (spinner).
- **Print:** deshabilitado a propósito — `@media print { body { display:none !important } }`
  y `window.print` está bloqueado en JS. **No "arregles" esto**, es intencional.
- **Estilos inline:** abundan en las plantillas JS. Son tolerados por el patrón actual,
  pero para reglas reutilizables prefiere **añadir una clase** al `<style>`.

### Reglas al traer estilos de Figma
- Traduce a **clases CSS en el `<style>`** + `var(--token)`. Respeta el tema oscuro.
- No cambies la tipografía base ni el esquema de color sin acordarlo.

---

## 7. Project Structure

```
dashboard-casa-x/
└── index.html        # TODA la app: <head> (scripts CDN + debug log) → <style> → <body> → <script>
```

Organización interna de `index.html`:
1. **`<head>`** — meta, scripts CDN, sistema de *debug log* (`window.addDebugLog`),
   bloqueo de `window.print` y atajo Ctrl/Cmd+P.
2. **`<style>`** — tokens (`:root`) + todas las clases de componentes + media query.
3. **`<body>`** — `.container` → `.header` → `.tabs` (6 pestañas) → 6 `div#tab-N.tab-content`
   → modales → `.footer`.
4. **`<script>`** — lógica: `switchTab(n)`, render por pestaña, CRUD de tareas, drag &
   drop, gráficas Chart.js, export PDF (jsPDF), backup/restore.

### Pestañas (features)
`0` Status Operativo · `1` Deployments Casa X · `2` Inquiries · `3` Calendario ·
`4` Tareas pendientes · `5` Tareas completadas. (Ver `.tab-btn onclick="switchTab(n)"`,
líneas ~818–823.)

### Capa de datos
**Sin backend.** Estado en `localStorage` con claves dedicadas:
`taskDueDates`, `taskTitles`, `taskDescriptions`, `completedTasks`, `deletedTasks`,
`taskCategories`, `urgentTasks`, `newTasks`, `lastBackupTime`, `lastBackupRestored`.
Al añadir features con persistencia, **reutiliza estas claves y sus getters/setters**
(p. ej. `loadTaskDueDates()` / `saveTaskDueDates()`).

### Patrones a seguir
- Funciones expuestas como globales (`window.fn = ...`) e invocadas vía `onclick` inline.
- Render con **template strings** + `innerHTML`. **Escapa siempre** el contenido del
  usuario con la función existente `escapeHtml(...)` (prevención de XSS) — ya se usa de
  forma consistente; no introduzcas `innerHTML` sin escapar.
- Fechas/horas con locale **`es-MX`**.

---

## 8. Checklist de integración con Figma (MCP)

Antes de aplicar un diseño traído de Figma:

- [ ] ¿El componente ya existe como clase? → reutilízala (§2).
- [ ] ¿Los colores existen como token en `:root`? → usa `var(--…)`; si no, añade el token (§1).
- [ ] ¿Respeta el **tema oscuro** y el acento naranja `#f39c12`?
- [ ] ¿Iconos como **emoji** o **SVG inline** (no librerías)? (§5)
- [ ] ¿Todo dentro de `index.html`, sin nuevas dependencias ni build? (§3)
- [ ] ¿Texto/copy en **español**? ¿Contenido dinámico pasado por `escapeHtml`? (§7)
- [ ] ¿Responsive con el breakpoint de 768px si aplica? (§6)
- [ ] No reintroducir print; no propagar variables CSS rotas (§1, §6).

---

## 9. Flujo de trabajo Figma → código (resumen)

1. Pide al usuario la **URL del nodo** de Figma (`…?node-id=1-2`).
2. Usa el MCP de Figma: `get_design_context` (código de referencia + screenshot),
   `get_variable_defs` (tokens) y/o `get_metadata` (estructura).
3. **Adapta**, no copies: mapea tokens a `:root`, componentes a las clases existentes.
4. Aplica el cambio en `index.html` y verifica visualmente abriendo el archivo.
5. Commit + push a la rama de trabajo; abre PR en borrador.
