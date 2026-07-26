# X-Skill 28 — AGENTS.md: el README para tus agentes IA

**Nivel:** Configuración de agente  
**Compatible con:** Claude Code, Cursor, Copilot CLI, Codex, Gemini CLI  
**Fuente:** [vibecoding.app/skills](https://vibecoding.app/skills) — 60,000+ proyectos open source lo usan (Agentic AI Foundation / Linux Foundation)

---

## ¿Qué es?
Un archivo `AGENTS.md` en la raíz de tu repo que le dice a cualquier agente IA cómo trabajar en ese proyecto específico: comandos de setup, convenciones de código, cómo correr tests, qué no tocar.

## ¿Por qué funciona?
Sin AGENTS.md, cada sesión nueva el agente empieza de cero y hace las mismas preguntas. Con él, el agente entiende el proyecto desde el primer token. Es contexto persistente gratis.

## Plantilla de AGENTS.md

```markdown
# AGENTS.md

## Setup
```bash
npm install
cp .env.example .env
npm run db:migrate
npm run dev
```

## Stack
- Runtime: Node.js 22 + TypeScript
- Framework: [tu framework]
- BD: [tu BD + ORM]
- Tests: Vitest

## Convenciones de código
- Usa async/await, nunca callbacks
- Tipos explícitos en TypeScript (sin `any`)
- Funciones de máximo 20 líneas
- Un archivo = una responsabilidad

## Cómo correr tests
```bash
npm test          # todos
npm test -- watch # modo watch
npm test -- coverage
```

## Archivos que NO debes modificar
- `prisma/migrations/` — solo agregar, nunca editar
- `.env` — usa .env.example como referencia

## Patrones del proyecto
[describe los patrones arquitectónicos principales]
```

## Ejercicio
- [ ] Crea un AGENTS.md para tu proyecto actual
- [ ] Abre una sesión nueva con tu agente y ve si entiende el proyecto sin que lo expliques
- [ ] Itera el AGENTS.md con lo que el agente sigue preguntando
