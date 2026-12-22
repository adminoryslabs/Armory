> Generado desde el vault. No editar aquí; para cambiarlo, usa OrysLabsSystem.

# Armory — contenido del catálogo

Repo público `adminoryslabs/Armory`: las skills, los prompts y los MCP del catálogo Armory, en Markdown con frontmatter YAML. No es un servicio: no tiene build, ni dependencias, ni pruebas.

Este repo es la única fuente del contenido. `registry-api` lo lee desde GitHub, lo guarda en su base y lo sirve por HTTP; `registry-web` lo muestra en `armory.oryslabs.com`. Ninguno de los dos clona este repo.

## Qué hay

- **`skills/<nombre>/SKILL.md`:** una skill completa para un agente. Puede traer `assets/` o `references/` al lado. Se instala con `npx skills add adminoryslabs/Armory --skill <nombre>`.
- **`prompts/<nombre>.md`:** un texto corto para pegar tal cual en el agente, sin instalar nada.
- **`mcps/<nombre>.md`:** una entrada del catálogo de servidores MCP. El cuerpo es un prompt que guía la instalación.
- **`openspec/`:** las especificaciones de los cambios hechos al catálogo.
- **`README.md`:** la lista de skills con su comando de instalación.

## Frontmatter

Cada entrada empieza así:

```yaml
---
name: nombre-de-la-entrada
description: qué hace y cuándo usarla
type: skill | prompt | mcp
tags: [tag1, tag2]
---
```

- `name` y `description` son obligatorios. Si falta alguno, `registry-api` salta el archivo y solo deja un aviso en su log: la entrada no aparece en el catálogo.
- `type` y `tags` son opcionales. Sin `type`, la entrada es una skill; sin `tags`, queda sin tags.
- Las entradas `mcp` pueden llevar además `repo_url` y `docs_url`; el sitio los muestra como enlaces.
- El `name` es la clave del catálogo: dos entradas con el mismo `name` se pisan.

## Cómo se trabaja

No hay nada que levantar: se editan archivos Markdown.

1. Antes de crear una skill, revisa `skills/` para no duplicar otra.
2. Para probarla de punta a punta, instálala desde GitHub: `npx skills add adminoryslabs/Armory --skill <nombre>`. Esto lee lo que ya está en `main`, no tu copia local.
3. Al agregar una skill, súmala a mano a la lista del `README.md`: no se actualiza sola.

No hay validación del frontmatter en este repo (no tiene `.github/`). Un frontmatter mal formado recién falla en `registry-api` al sincronizar, o en `npx skills add`.

## Cómo llega al catálogo

- Un push a `main` que toque `skills/`, `prompts/` o `mcps/` avisa a `registry-api` por webhook, y el catálogo se actualiza en segundos.
- Un cambio fuera de esas carpetas (por ejemplo, solo el `README.md`) no dispara nada.

## Trampas conocidas

- **Borrar o renombrar una entrada no la saca del catálogo.** El sync solo agrega y actualiza. La entrada vieja sigue apareciendo en el sitio hasta que alguien la quite de la base de `registry-api`.
- **El repo es público.** Todo lo que se commitea aquí se ve: nada de datos de clientes, rutas de una computadora ni credenciales.

## Relación con los otros repos

- `armory-registry-api`: lee este repo y expone el catálogo por HTTP.
- `armory-registry-web`: el sitio del catálogo; consume solo `registry-api`.
