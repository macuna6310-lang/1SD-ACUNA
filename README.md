# UI Kit — Sistema de Control de Rescate y Adopción de la UTM-Quito

Design System oficial del proyecto, hecho con CSS3 puro.

## Archivos
- `style.css`: variables, reglas base y componentes.
- `index.html`: página de demostración con todos los componentes.

## Uso
Enlaza la hoja de estilos en el `<head>`:
```html
<link rel="stylesheet" href="style.css">
```

## Componentes
- **Botones:** `btn` + `btn--primario` | `btn--secundario` | `btn--peligro` (opcional `btn--pequeno`).
- **Formularios:** `campo`, `campo__etiqueta`, `campo__control` (sirve para `input` y `select`).
- **Tarjetas:** `tarjeta`, `tarjeta__cuerpo`, `tarjeta__titulo`, `tarjeta__dato`, `tarjeta__pie`.
- **Badges de urgencia:** `badge--alta`, `badge--media`, `badge--baja`.
- **Badges de estado:** `badge--rescatado`, `badge--tratamiento`, `badge--adopcion`.
- **Alertas:** `alerta--exito`, `alerta--advertencia`, `alerta--error`.
- **Layout:** `contenedor`, `grilla` (se adapta sola), `fila`.

## Accesibilidad y responsive
- Cada campo tiene su `<label>` y los estados de foco son visibles con teclado.
- Breakpoint en 768 px: botones y pie de tarjetas pasan a columna.