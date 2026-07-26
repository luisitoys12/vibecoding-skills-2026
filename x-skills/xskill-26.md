# X-Skill 26 — Usar Gemini para planear, Claude Code para ejecutar

**Nivel:** Flujo de trabajo  
**Compatible con:** Claude Code + Gemini (cualquier agente con CLI)  
**Fuente:** [@resdegen en X](https://x.com/resdegen/status/2008277182238343636) — post viral enero 2026

---

## ¿Qué es?
Dividir el vibecoding en dos roles: un LLM potente para **planear** (Gemini 3 Pro) y un agente de código para **ejecutar** (Claude Code). El planeador crea el documento de tareas; el ejecutor lo lee y lo implementa.

## ¿Por qué funciona?
Cada modelo hace lo que mejor sabe. Gemini en modo planeación genera planes detallados sin distraerse con implementación. Claude Code es el mejor ejecutor de tareas de código en CLI. Separar roles elimina la confusión de "planea y codifica al mismo tiempo".

## Flujo completo

```
# Paso 1 — En Gemini (o cualquier LLM conversacional)
Prompt:
"Crea un archivo PLAN.md con el plan de implementación para [describe la feature].
Incluye: tareas numeradas, archivos a crear/modificar, dependencias entre tareas.
NO escribas el código, solo el plan. Claude Code lo leerá y ejecutará."

# Paso 2 — Guardar el PLAN.md en la raíz del proyecto

# Paso 3 — En Claude Code (terminal)
Prompt:
"Lee el archivo PLAN.md, entiéndelo y ejécutalo tarea por tarea.
Confirma cada tarea antes de pasar a la siguiente."
```

## Variante de ahorro de créditos
Pide a Gemini que escriba el código como comentario dentro del archivo para que Claude Code lo lea, entienda y ejecute sin gastar tokens en generación.

## Ejercicio
- [ ] Implementa una feature mediana (formulario con validación + API) usando este flujo
- [ ] Compara tokens gastados vs hacerlo con un solo agente
- [ ] Experimenta con otros pares: GPT-4o para planear + Cursor para ejecutar
