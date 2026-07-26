# Skill 13 — Code review asistido por IA

**Nivel:** Código  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Usar IA para hacer code review de un PR o archivo, identificando bugs, problemas de seguridad, code smells y mejoras de rendimiento.

## ¿Por qué importa?
Un segundo par de ojos (aunque sea de silicio) encuentra cosas que el autor no ve. Especialmente útil en equipos pequeños o proyectos en solitario.

## Plantilla de prompt
```
Haz un code review del siguiente código:
[pegar código]

Revisa:
- Bugs potenciales o lógica incorrecta
- Vulnerabilidades de seguridad
- Problemas de rendimiento
- Violaciones de principios SOLID
- Código duplicado o innecesario

Formato: lista priorizada por severidad (crítico, medio, bajo).
```

## Ejercicio
- [ ] Haz review de tu último PR con esta plantilla
- [ ] Compara con los comentarios de un reviewer humano
- [ ] Implementa al menos el 70% de las sugerencias críticas
