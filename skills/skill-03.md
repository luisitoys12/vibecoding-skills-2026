# Skill 03 — Debugging con contexto correcto

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Dar a la IA el error, stack trace y contexto mínimo necesario para obtener una solución precisa al primer intento, sin intercambios innecesarios.

## ¿Por qué importa?
El 80% de los errores en vibecoding se resuelven lento porque el dev no sabe qué contexto dar. Esta skill elimina ese problema.

## Plantilla de prompt
```
Tengo el siguiente error:
[pegar error completo]

Ocurre en este archivo:
[pegar solo el fragmento relevante, no el archivo completo]

Contexto adicional:
- [versión del framework]
- [qué acción lo dispara]
- [qué ya intenté]

Necesito: [solución específica / explicación / ambas]
```

## Ejercicio
- [ ] Resuelve tu próximo bug usando solo esta plantilla
- [ ] Mide si lo resolviste en el primer intento
- [ ] Refina la plantilla con lo que aprendiste
