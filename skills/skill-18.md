# Skill 18 — Diseñar flujos de autenticación con IA

**Nivel:** Backend  
**Compatible con:** Claude, ChatGPT, Cursor

## ¿Qué es?
Usar IA para diseñar e implementar sistemas de autenticación completos (JWT, OAuth, magic links, MFA) con las mejores prácticas de seguridad.

## ¿Por qué importa?
La autenticación mal implementada es el vector de ataque #1. La IA conoce las mejores prácticas y evita los errores clásicos.

## Plantilla de prompt
```
Implementa autenticación [tipo] para una app [stack].

Requisitos:
- [lista de providers o métodos]
- Manejo de sesiones: [JWT / cookies / sessions]
- Refresh tokens: [sí/no]
- Rate limiting en login: [sí/no]

Incluye:
1. Código de implementación
2. Middleware de protección de rutas
3. Lista de vulnerabilidades que el código previene
```

## Ejercicio
- [ ] Implementa JWT auth con refresh tokens en tu stack
- [ ] Pide a la IA que haga un security audit del resultado
- [ ] Agrega rate limiting en el endpoint de login
