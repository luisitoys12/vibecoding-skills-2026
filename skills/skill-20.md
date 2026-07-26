# Skill 20 — Escribir prompts con restricciones claras

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Técnica de agregar restricciones explícitas al prompt para eliminar respuestas que la IA suele generar por defecto pero que no quieres.

## ¿Por qué importa?
Las IAs tienen comportamientos por defecto (comentarios excesivos, librerías innecesarias, código verboso). Las restricciones los eliminan.

## Restricciones más útiles en vibecoding
```
- No agregues comentarios al código
- No uses librerías externas, solo la stdlib
- No expliques el código, solo devuelve el resultado
- No cambies nada fuera del archivo mencionado
- No preguntes, implementa con tu mejor criterio
- Máximo [N] líneas por función
- Sin console.log de debug
- Sin tipos `any` en TypeScript
```

## Ejercicio
- [ ] Identifica las 5 cosas más molestas que la IA agrega por defecto en tu flujo
- [ ] Crea tu lista personal de restricciones estándar
- [ ] Agrégalas a tu system prompt o template de prompts
