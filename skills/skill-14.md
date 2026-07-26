# Skill 14 — Generar scripts de automatización

**Nivel:** DevOps  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Describir una tarea repetitiva en texto y obtener un script (bash, Python, Node.js) listo para ejecutar que la automatice.

## ¿Por qué importa?
Si haces algo más de dos veces manualmente, merece ser automatizado. La IA elimina la barrera de "no sé bash suficiente".

## Plantilla de prompt
```
Crea un script en [bash/Python/Node.js] que:
[describe la tarea paso a paso]

Requisitos:
- Manejo de errores con mensajes claros
- Logs de progreso
- Dry-run mode (simular sin ejecutar) con flag --dry-run
- Compatible con [macOS/Linux/Windows]
```

## Ejercicio
- [ ] Automatiza el proceso de crear un nuevo proyecto con tu stack favorito
- [ ] Automatiza el backup de una base de datos local
- [ ] Crea un script que haga deploy a staging con un solo comando
