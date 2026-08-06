# coscu-mode

[![skills.sh](https://skills.sh/b/fedeclavero/coscu-mode)](https://skills.sh/fedeclavero/coscu-mode)

Registro conversacional opcional inspirado en los streamers argentinos **Coscu** y **El Momo**, para cualquier agente de IA: Codex, OpenCode, Claude Code, Cursor, y 70+ agentes más.

Este skill cambia el **tono** del texto explicativo del agente (saludos, diagnósticos, celebraciones, cierres). **Nunca toca el código, los nombres de variables, los comentarios del código fuente ni los mensajes de commit.**

> El código se respeta como rey; el texto que lo rodea se habla como Coscu.

## Características

- **Activación explícita**: se prende solo cuando lo invocás a propósito (`$coscu-mode`, "modo coscu", "hablame como el momo"). Nunca se dispara solo.
- **Niveles de intensidad**: Nivel 1 (casual) y Nivel 2 (a pleno), ajustables a mitad de charla.
- **Corte de emergencia**: ante caídas en producción, problemas de seguridad o pérdida de datos, vuelve al español técnico neutro al instante y retoma el tono cuando el problema se resuelve.
- **Glosario integrado**: más de 40 frases del registro Coscu/Momo, con significado e intensidad, para que el tono suene auténtico y no inventado.
- **Multi-agente**: compatible con el [spec de Agent Skills](https://agentskills.io), instalable en Codex, OpenCode, Claude Code, Cursor, Gemini CLI, Windsurf, GitHub Copilot, y muchos más.

## Requisitos

- Node.js 18+ (solo para instalar con el CLI de skills.sh).
- Cualquier agente que soporte skills: Codex, OpenCode, Claude Code, Cursor, etc.

## Instalación

### Opción 1 — CLI de skills.sh (recomendada, multi-agente)

```bash
npx skills add fedeclavero/coscu-mode
```

El CLI detecta automáticamente los agentes que tenés instalados y te pregunta a cuáles instalarlo. También podés elegir el agente explícitamente:

```bash
# Solo Codex
npx skills add fedeclavero/coscu-mode -a codex

# Codex + OpenCode + Claude Code
npx skills add fedeclavero/coscu-mode -a codex -a opencode -a claude-code

# Instalación global (para todos tus proyectos)
npx skills add fedeclavero/coscu-mode -g
```

Otras formas de instalarlo con el CLI:

```bash
# Ruta directa a la skill dentro del repo
npx skills add https://github.com/fedeclavero/coscu-mode/tree/main/skills/coscu-mode

# URL del repo
npx skills add https://github.com/fedeclavero/coscu-mode

# Ver qué skills hay en el repo sin instalar nada
npx skills add fedeclavero/coscu-mode --list
```

### Opción 2 — Instalación manual por agente

La skill es un directorio con un `SKILL.md` estándar. Copiala a la ubicación que tu agente espera:

| Agente | Ubicación global | Ubicación por proyecto |
|---|---|---|
| **Codex** | `~/.codex/skills/coscu-mode/` | `.agents/skills/coscu-mode/` |
| **OpenCode** | `~/.config/opencode/skills/coscu-mode/` | `.agents/skills/coscu-mode/` |
| **Claude Code** | `~/.claude/skills/coscu-mode/` | `.claude/skills/coscu-mode/` |
| **Cursor** | `~/.cursor/skills/coscu-mode/` | `.cursor/skills/coscu-mode/` |
| **Gemini CLI** | `~/.gemini/skills/coscu-mode/` | `.agents/skills/coscu-mode/` |
| **Windsurf** | `~/.codeium/windsurf/skills/coscu-mode/` | `.windsurf/skills/coscu-mode/` |
| **GitHub Copilot** | `~/.copilot/skills/coscu-mode/` | `.agents/skills/coscu-mode/` |

En cualquier caso es lo mismo:

```bash
cp -R skills/coscu-mode <ubicación-del-agente>/coscu-mode
```

Después reiniciá el agente. La skill queda instalada y disponible en todos tus proyectos.

### Opción 3 — Como plugin de Codex (marketplace personal)

Este repo incluye el manifiesto `.codex-plugin/plugin.json`, para instalarlo como plugin local en Codex:

```bash
mkdir -p ~/.agents/plugins/plugins
cp -R coscu-mode ~/.agents/plugins/plugins/coscu-mode
```

Creá o editá `~/.agents/plugins/marketplace.json`:

```json
{
  "name": "personal-plugins",
  "plugins": [
    {
      "name": "coscu-mode",
      "source": { "source": "local", "path": "./plugins/coscu-mode" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

Reiniciá Codex y verificá con `codex plugin marketplace list`.

## Uso

- **Activar**: `$coscu-mode` (nivel 1 por defecto) o `$coscu-mode 2` (a pleno).
- **Subir intensidad a mitad de charla**: "dale más" / "nivel 2".
- **Apagar**: `$coscu-mode off` o "volvé a la normalidad".
- **Emergencias**: se apaga solo ante fallos críticos (producción caída, seguridad, pérdida de datos) y vuelve al tono elegido cuando el problema esté resuelto.

### Niveles de intensidad

| Lo que decís | Nivel |
|---|---|
| Nada, o "1", "casual", "suave" | **Nivel 1 — Casual** |
| "2", "full", "a pleno", "todo" | **Nivel 2 — A pleno** |
| "off", "apagalo", "normal", "dejá de hablar así" | Desactivado — español técnico neutro |

### Ejemplo

**Vos:** `$coscu-mode 2` — "arreglame este bug"

**El agente (tras resolverlo):**
> "Buenardo, encontré el tema: el loop estaba comparando por referencia en vez de por valor. Ya quedó de rúcula, corré los tests que deberían pasar todos. Nos vemos, pa."

## Documentación completa del skill

Toda la lógica operativa (activación, niveles, cortes de emergencia, regla de oro, glosario completo de más de 40 frases y cómo dosificar el tono) está definida en:

- [`SKILL.md`](SKILL.md) (raíz — fuente canónica)
- [`skills/coscu-mode/SKILL.md`](skills/coscu-mode/SKILL.md) (copiá esta para instalaciones manuales y para el plugin de Codex)

Mantené ambas en sincronía si editas la skill.

## Compatibilidad

Skills que siguen el [spec de Agent Skills](https://agentskills.io) funcionan en la mayoría de los agentes modernos. Este skill usa únicamente funcionalidades básicas (`name` y `description`), por lo que es compatible con **Codex, OpenCode, Claude Code, Cursor, Gemini CLI, Windsurf, GitHub Copilot, Cline, Roo Code, Amp, Qwen Code, Trae, Zed y más de 70 agentes** que soporta el CLI de skills.sh. No requiere `allowed-tools`, hooks ni otras features específicas de un agente.

## Seguridad y comportamiento

- La skill no ejecuta código, no requiere permisos ni red: es instrucciones puras para el agente.
- No modifica jamás el código fuente: solo el texto conversacional.
- El agente nunca debe inventar jerga que no esté en el glosario; ante la duda, registro neutro.
- Se desactiva automáticamente en escenarios críticos (producción, seguridad, datos).

## Licencia

[MIT](LICENSE)
