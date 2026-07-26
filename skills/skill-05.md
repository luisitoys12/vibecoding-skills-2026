# Skill 05 — Refactorizar código heredado con IA

**Nivel:** Código  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Pasarle código legacy o sucio a una IA para obtener una versión limpia, moderna y mantenible sin cambiar el comportamiento.

## ¿Por qué importa?
Todo proyecto tiene deuda técnica. Esta skill permite reducirla en minutos en lugar de días.

## Plantilla de prompt
```
Refactoriza el siguiente código:
[pegar código]

Reglas:
- No cambies el comportamiento ni los outputs
- Convierte callbacks a async/await
- Agrega types de TypeScript si aplica
- Elimina variables no usadas
- Usa nombres descriptivos
- Máximo 20 líneas por función
```

## Ejercicio
- [ ] Toma un archivo JS con callbacks anidados y refactorízalo
- [ ] Corre los tests existentes para verificar que nada se rompe
- [ ] Compara líneas de código antes y después
