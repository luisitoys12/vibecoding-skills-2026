# X-Skill 29 — Superpowers: skills instalables para tu agente

**Nivel:** Avanzado  
**Compatible con:** Claude Code, Cursor, Codex, Copilot CLI, Windsurf, Gemini CLI  
**Fuente:** [vibecoding.app/skills](https://vibecoding.app/skills) — 250k+ GitHub stars, MIT license. Autor: Jesse Vincent (@obra)

---

## ¿Qué es?
**Superpowers** es un framework open source de skills instalables que le enseña a tu agente IA métodos de trabajo estructurados: TDD, planear antes de codificar, revisar con subagentes, aislar trabajo con git worktrees.

## ¿Por qué funciona?
En lugar de repetir instrucciones en cada prompt, instalas las skills una vez y el agente las aplica automáticamente. Es como darle un playbook profesional a tu agente.

## Habilidades que incluye Superpowers

| Skill | Qué hace |
|-------|----------|
| `brainstorm` | El agente genera 3+ enfoques antes de elegir uno |
| `plan` | Escribe un plan detallado antes de escribir código |
| `tdd` | Tests primero, implementación después |
| `subagent-review` | Un agente revisa el código de otro agente |
| `worktree` | Cada feature en su propio git worktree aislado |

## Cómo instalarlo

```bash
# Vía Skills.sh (Vercel)
skills install superpowers

# O manualmente: agrega superpowers.md a tu carpeta de skills
# Cursor: .cursor/rules/
# Claude Code: .claude/skills/
```

## Clave: es pasivo
Superpowers no intercepta tus prompts ni reemplaza el modo nativo del agente. Coexiste con GitHub Spec Kit y el modo plan de Claude Code.

## Ejercicio
- [ ] Instala Superpowers en tu agente favorito
- [ ] Activa el skill `plan` y observa cómo cambia el flujo
- [ ] Usa `tdd` en una feature nueva y compara la calidad del código
