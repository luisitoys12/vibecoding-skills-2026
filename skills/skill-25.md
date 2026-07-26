# Skill 25 — Evaluar y corregir output de la IA

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Habilidad crítica de revisar, validar y corregir el código generado por una IA antes de usarlo en producción. La IA no siempre tiene razón.

## ¿Por qué importa?
El vibecoding sin criterio propio produce código que funciona en apariencia pero falla en producción. Esta skill es el control de calidad del flujo.

## Checklist de evaluación de output IA
```
[ ] ¿El código compila/corre sin errores?
[ ] ¿Hace exactamente lo que pedí, ni más ni menos?
[ ] ¿Hay dependencias que no necesito o que no pedí?
[ ] ¿Hay hardcoded values que deberían ser variables?
[ ] ¿Hay vulnerabilidades obvias (SQL injection, XSS, secrets expuestos)?
[ ] ¿El código es testeable (sin side effects ocultos)?
[ ] ¿Escalaría con 10x más usuarios o datos?
[ ] ¿Entiendo cada línea? (si no, es deuda técnica)
```

## Ejercicio
- [ ] Aplica este checklist a tu próximo bloque de código generado por IA
- [ ] Documenta los errores más frecuentes que encuentras
- [ ] Agrega al checklist cualquier error recurrente de tu agente favorito
