# Skill 22 — Generar configuraciones de entorno

**Nivel:** DevOps  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Usar IA para generar archivos de configuración de entorno (.env, docker-compose, nginx, etc.) correctos para un stack específico.

## ¿Por qué importa?
Las configuraciones de entorno tienen detalles que es fácil olvidar (variables faltantes, puertos incorrectos, permisos). La IA los conoce todos.

## Plantilla de prompt
```
Genera la configuración de entorno completa para:
Stack: [describe el stack]
Ambiente: [desarrollo / staging / producción]

Incluye:
- .env.example con todas las variables y descripción de cada una
- docker-compose.yml si aplica
- Configuración de [Nginx/Caddy] si aplica
- Variables de CI/CD necesarias

Separa claramente qué variables son secretas vs públicas.
```

## Ejercicio
- [ ] Genera el .env.example completo para tu proyecto actual
- [ ] Genera el docker-compose para desarrollo local
- [ ] Verifica que no hay variables secretas hardcodeadas
