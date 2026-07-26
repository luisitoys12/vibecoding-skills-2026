# X-Skill 30 — El prompt del primer mensaje: full stack desde el inicio

**Nivel:** Base / Flujo de trabajo  
**Compatible con:** Cursor, Claude Code, Bolt.new, Windsurf, v0, ChatGPT  
**Fuente:** [Vibe Coding Best Practices 2026](https://www.youtube.com/watch?v=b49qBJM8rTk) — best practice #5, la más retwitteada del video

---

## ¿Qué es?
La regla viral: **tu primer prompt debe generar un skeleton full stack funcional**, no una landing page estática ni un componente aislado. Auth, BD, backend y frontend listos desde el mensaje 1.

## ¿Por qué funciona?
Empezar con solo el frontend crea deuda de arquitectura desde el inicio. Cuando agregas el backend después, el agente tiene que reescribir todo. Empezar full stack evita ese problema.

## Plantilla del primer prompt

```
Crea el skeleton completo de una app [descripción] con:

Stack:
- Frontend: [framework] + [estilos]
- Backend: [runtime/framework] con API REST
- BD: [motor] con [ORM] y migraciones
- Auth: [método] con rutas protegidas
- Deploy: lista para [Vercel/Railway/Fly.io]

El skeleton debe incluir:
✓ Estructura de carpetas completa
✓ Autenticación funcionando (register + login + logout)
✓ Al menos una tabla en BD con su migración
✓ Un endpoint protegido de ejemplo
✓ Variables de entorno documentadas en .env.example
✓ Rate limiting básico en el backend
✓ Manejo de errores global

No necesito features de negocio todavía, solo la base sólida.
```

## Por qué pedir "no features de negocio todavía"
Evita que el agente invente lógica de negocio incorrecta. Primero la base sólida, luego las features encima.

## Ejercicio
- [ ] Usa este prompt para iniciar tu próximo proyecto
- [ ] Verifica que el skeleton levante localmente antes de agregar cualquier feature
- [ ] Compáralo con tu flujo anterior de "empieza por el frontend"
