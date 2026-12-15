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

Las grillas se ajustan a 900 y 620 píxeles. La tabla se desplaza dentro de su propio contenedor en pantallas estrechas. El archivo `style.css` es compartido por las tres páginas.
