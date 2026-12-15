# Sistema de Control de Rescate y Adopción — UI Kit

Actividad 5. Biblioteca de componentes basada en las tres páginas originales de la rama `feature/maquetacion-html`. Solo HTML5 y CSS3, sin dependencias.

## Ejecución
Abrir `index.html` en el navegador; los enlaces llevan a `reportar.html` y `rescates.html`. Los registros son ejemplos y el formulario no almacena datos. Usar exclusivamente información de prueba.

## Componentes

| Clase o variable | Uso |
|---|---|
| `--color-primary` | Acción principal, #a84210 |
| `--color-secondary` | Acción secundaria, #203a59 |
| `--color-success` | Éxito, #246746 |
| `--color-error` | Error, #a6263a |
| `--color-warning` | Advertencia, #805400 |
| `.btn` | Base de botón reutilizable |
| `.btn--primary`, `.btn--secondary`, `.btn--danger` | Variantes de acción |
| `.control` | Inputs, select y textarea |
| `.animal-card` | Tarjeta de animal |
| `.badge` | Base de etiqueta |
| `.badge--high`, `.badge--medium`, `.badge--low` | Urgencia de ejemplo |
| `.badge--warning`, `.badge--info`, `.badge--success` | Estado del registro |

### Ejemplos de uso

```html
<button class="btn btn--primary" type="submit">Enviar</button>
<button class="btn btn--danger" type="reset">Limpiar</button>
<label for="animal">Animal</label>
<input class="control" id="animal" name="animal" required>
<span class="badge badge--high">Alta</span>
<article class="animal-card"><h3>Max</h3><p>Perro</p></article>
```

La regla universal `box-sizing: border-box` incluye el relleno y borde dentro del ancho. Los estados `:hover`, `:focus` y `:focus-visible` permiten identificar la interacción. Las etiquetas de formulario están vinculadas con `for` e `id`. La urgencia se demuestra separada del estado original para no asignar prioridades clínicas sin información.

Las grillas de la actividad 6 se ajustan a 1024 y 640 píxeles. La tabla se desplaza dentro de su propio contenedor en pantallas estrechas. El archivo `style.css` es compartido por las tres páginas.

## Actividad 6 — Diseño adaptable

Se conserva el UI Kit y se integra en las tres páginas. La rama de trabajo es `feature/responsive-layout`.

| Ancho | Dashboard y tarjetas | Formulario | Navegación |
|---|---|---|---|
| Mayor que 1024 px | 4 columnas | 2 columnas y panel lateral | Horizontal flexible |
| 641 a 1024 px | 2 columnas | 2 columnas, panel debajo | Flexible |
| Hasta 640 px | 1 columna | 1 columna | Vertical |

CSS Grid organiza indicadores, tarjetas y formulario; Flexbox alinea navegación, botones y contenidos de los indicadores. `clamp()` ajusta márgenes y tamaños de manera fluida. `minmax(0,1fr)` permite reducir las columnas sin que su contenido fuerce el ancho. La tabla conserva su estructura semántica y se desplaza dentro de `.table-wrap`. Las tres páginas incluyen `viewport` y enlazan `style.css`.

### Comprobación manual
Abrir las tres páginas en el navegador. Pulsar F12 y Ctrl+Shift+M; comprobar 1440×900, 768×1024 y 375×667. Revisar navegación, reorganización de grillas, campos y desplazamiento de la tabla. Usar datos de prueba. No hay almacenamiento real.
