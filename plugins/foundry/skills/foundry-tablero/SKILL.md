---
name: foundry-tablero
description: Trabajar con tarjetas de Foundry por el MCP foundry-boards en cualquier proyecto y cliente. Usar al planificar, crear o editar historias, redactar descripciones y comentarios en Markdown, registrar avances y verificaciones o consultar qué sigue en el tablero.
---

# Skill: foundry-tablero

Procedimiento **genérico**: sirve en cualquier proyecto y contra cualquier tablero. Lo
específico de un tablero concreto vive en la skill de ese repo (p. ej. `tarjeta-fnv` en
Foundry), que se apoya en ésta.

## 0. Antes de nada: ¿hay tablero?

- Si las herramientas de `foundry-boards` (también `foundry_boards`) **no aparecen**, el MCP no está conectado: dilo en una
  línea y sigue con el trabajo sin tablero. No lo intentes ni inventes ids.
- Si aparecen, `whoami` dice **quién eres, no contra qué backend**: eso lo dicen los datos
  (`list_spaces`). El endpoint sale de `FOUNDRY_API_BASE`, en el `env` de la entrada
  `foundry-boards` (el `.mcp.json` del proyecto o `~/.claude.json`); sin él, el MCP apunta a
  **producción**. Si hay varias entradas, la de ámbito local le gana al `.mcp.json`. Solo cambia
  **al reiniciar el cliente MCP**: si estás operando contra producción, actúa como tal.

## 1. Ubicarse (no supongas nada)

`list_spaces` → `list_boards` / `list_all_boards` → `get_board`.

> **Las columnas se leen, no se suponen.** Cada tablero tiene las suyas (de
> «To Do · In Progress · In QA · Pending To Deploy · Done» a «Backlog · Por hacer · En progreso
> · En revisión · Hecho», o las que haya montado el equipo). Lo único estable es la `category`
> de cada columna: `todo` / `in_progress` / `done`. El nombre lo cambia quien quiera.

Una tarjeta creada sin `column` nace en la columna de entrada del tablero.

## 2. El ciclo de una tarjeta

1. **Plan visible** — lo que vas a atacar sube a la columna `todo` con `transition_task`
   (`order` = 0 arriba; **el orden ES el plan**). Lo que no puedas cerrar tú (una decisión de
   producto) no lo muevas: déjale el análisis en un aporte.
2. **Al empezar** — `transition_task` → columna `in_progress`. **Una tarjeta a la vez.**
3. **Al entregar** — después de verificar el código de verdad:
   - `report_progress(content, percent, repo_url)` — QUÉ se construyó respondiendo al alcance
     de la tarjeta, y qué quedó fuera y por qué. `repo_url` = el commit. Si la rama no está
     pusheada, avisa de que el enlace vive tras el push.
   - `report_verification(status ok|fallo|parcial, detail, url)` — la EVIDENCIA con números
     (tests, e2e, build). `parcial` cuando falta la prueba de fuego humana: dilo tal cual.
   - `transition_task` → la columna de revisión.
4. **`done` lo decide el humano.** Nunca muevas una tarjeta a `done` por tu cuenta.
5. **Historias y épicas** — al mover las hijas, deja el estado del conjunto en la madre. Una
   historia solo pasa a revisión con TODOS sus criterios cubiertos; si uno queda pendiente, se
   dice en el avance y se queda en `in_progress`.
6. **Hallazgos colaterales** (bugs, deudas) — tarjeta nueva con `create_task`, con el
   cómo-reproducir en la descripción. No se arreglan en silencio ni se pierden.

## 3. Cómo escribir para quien abre la tarjeta

Empieza por la idea principal, legible también en la vista resumida del tablero. Si cabe
en una frase, úsala sola. Con varias ideas, separa los bloques con una línea en blanco.
Elige solo los apartados que aporten información.

- **Descripción de historia o tarea.** Explica quién necesita qué y para qué. Usa
  `## Alcance` y `## Fuera de alcance` si ayudan a delimitar el trabajo.
- **Incidencia.** Indica el impacto. En `## Cómo reproducirlo` numera los pasos.
  Distingue el resultado observado del esperado.
- **Comentario o avance.** Abre con el cambio o la pregunta. Usa viñetas para puntos
  independientes. Identifica lo pendiente y qué permitiría resolverlo, si lo hay.
- **Verificación.** Di qué se comprobó, en qué entorno y con qué resultado.
  Distingue lo observado de lo que falta probar. Usa `status` y `url` para el veredicto
  y la evidencia. Conserva `checklist`, `repo_url` y demás datos en sus campos.

Usa Markdown en `description`, `content`, `detail` o `reason`. El título de la tarjeta
es texto simple. Usa `##` para secciones y `###` para subdivisiones. Reserva **negritas**
para términos clave y numeración para secuencias. Evita secciones vacías, firmas y
repetir la misma información en varios campos. Respeta el formato que pida la persona.

**Ejemplo de verificación parcial**

```markdown
El archivo se descarga en escritorio. Falta comprobar la descarga en móvil.

## Pruebas en el emulador

- La exportación conservó las 12 filas.
- El archivo vacío mostró el aviso esperado.

## Siguiente paso

Repetir la descarga en un teléfono.
```

Si la herramienta anuncia `sections` puedes enviar la frase inicial en el campo de texto
y delegar el formato al MCP. Cada título agrupa texto Markdown o una lista de viñetas.
Este ejemplo muestra los argumentos de texto de `report_progress`.

```json
{
  "content": "La exportación ya está disponible en pruebas.",
  "sections": {
    "Cambios": ["Se conservan los filtros.", "Se respeta el orden de las filas."],
    "Cómo probarlo": "1. Aplica un filtro.\n2. Descarga el archivo."
  }
}
```

Si `sections` no aparece en el esquema, envía el Markdown completo en el campo habitual.
Elige una sola vía para cada bloque. En `edit_task`, `description` se reemplaza entera.
Lee la versión actual y conserva lo que no se te haya pedido modificar.

## 4. Cada dato en su flujo

Es el error más repetido: volcarlo todo en la descripción. El markdown lleva **el qué**; el
resto va por su tool, que es lo que hace el dato consultable:

| Dato | Tool |
|---|---|
| Depende de / bloquea | `link_tasks` |
| Commit, PR, repo | `link_repo` |
| Decisión tomada | `record_decision` |
| Criterio de aceptación | `propose_criterion` |
| Corregir lo tuyo que sigue propuesto | `edit_criterion` · `edit_decision` |
| Corregir o cambiar algo ya aceptado | `propose_criterion` · `record_decision` con `supersedes` = su id |
| Caso de prueba / veredicto | `add_test_case` · `mark_test_case` |
| Épica → historia → subtarea | `set_task_hierarchy` |
| Estimación, fechas, detalles | `set_task_details` |
| Etiquetas | `set_task_labels` |
| Está bloqueada | `flag_blocker` |
| Nota o acta relacionada | `link_note_to_task` |

`meta` es solo para contexto efímero.

## 5. Reglas duras

- **Declara tu modelo una vez**, al empezar, con `whoami(agent_model=...)`: el servidor lo
  recuerda y lo pone en todo lo que hagas en la sesión. Es la trazabilidad de identidad IA: lo
  que escribe el MCP ya queda con procedencia `ia`, así que **no firmes ni dupliques** la autoría.
- **No auto-apruebes lo tuyo.** `review_criterion`, `review_decision`, `review_task_proposal`,
  `retire_criterion` y `retire_decision` son del humano: úsalas solo si te lo piden. Tú propones.
- **Lo aceptado no se reescribe.** Si un criterio o una decisión aceptados están mal o dejaron de
  valer, propón el bueno con `supersedes`: lo oficial no cambia hasta que una persona lo acepte, y
  entonces el viejo queda retirado y enlazado al nuevo. `edit_*` solo corrige lo que sigue
  propuesto.
- **Escribe `<`, `>` y `&` tal cual**, no `&lt;` ni `&amp;`: los textos no son HTML. El MCP las
  convierte fuera del código y te avisa en la respuesta.
- **Antes de borrar**, el MCP pregunta de verdad (elicitation). No fuerces borrados de tarjetas,
  columnas o notas ajenas.
- **El WAF de producción** devuelve 403 «Blocked» si un texto contiene patrones tipo comando
  (p. ej. `python -m ...`): reescríbelo sin el patrón. Las rutas `/api/...` sí pasan.
- Tras un cambio en las tools del MCP hay que **reiniciar el cliente** para verlas.
