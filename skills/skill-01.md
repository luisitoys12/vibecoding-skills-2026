# Skill 01 — Escribir prompts de arquitectura de sistema

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Capacidad de redactar un prompt que describa toda la arquitectura de una app (stack, estructura de carpetas, relaciones entre módulos) para que cualquier IA la implemente correctamente desde cero.

## ¿Por qué importa?
Sin un prompt de arquitectura claro, la IA inventa su propia estructura. Con uno bueno, el código generado es coherente y escalable desde el primer mensaje.

## Plantilla de prompt
```
Crea una app [tipo de app] con el siguiente stack:
- Frontend: [framework + librería de estilos]
- Backend: [runtime + framework]
- Base de datos: [motor + ORM]
- Auth: [método]

Estructura de carpetas:
[describe las carpetas principales y su propósito]

Reglas:
- Usa TypeScript en todo el proyecto
- Sigue la estructura sin inventar carpetas extra
- No generes código por ahora, solo confirma la arquitectura
```

## Ejercicio
- [ ] Escribe un prompt de arquitectura para una app de notas con Next.js + Supabase
- [ ] Valida que la IA respete la estructura sin agregar módulos no solicitados
- [ ] Guarda el prompt como plantilla reutilizable
