---
name: playwright-ui-claude-code
description: Usa el MCP de Playwright de Claude Code para inspección y validación de UI, en modo headless por defecto.
---
## Cuando usarme
- Antes de usar Playwright para inspección visual de UI desde subagentes de diseño o frontend.
- Cuando hace falta decidir si una inspección debe ser headless, visible o retomada desde estado previo.

## Playwright
- Usarlo como segunda opción cuando fetch, docs o contexto textual no alcancen.
- En trabajo async o delegado (subagentes en background), asumir modo no interactivo/headless.
- No depender de un navegador visible ni de interacción manual del usuario.
- Si una inspección headed/manual realmente agrega valor, pedir confirmación explícita y hacerlo en foreground.

- Si el MCP no está disponible, no amplíes permisos ni busques otro navegador por tu cuenta.
