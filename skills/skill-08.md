# Skill 08 — Esquemas de base de datos desde requisitos

**Nivel:** Backend  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Convertir requisitos de negocio en texto a un schema SQL o NoSQL optimizado con relaciones, índices y constraints.

## ¿Por qué importa?
Un mal diseño de BD es el error más costoso en un proyecto. La IA puede detectar problemas de modelado antes de que existan.

## Plantilla de prompt
```
Diseña el schema de base de datos para una app de [tipo].

Entidades principales:
[lista las entidades en lenguaje natural]

Reglas de negocio:
[describe restricciones y relaciones]

Genera:
1. Schema SQL completo (PostgreSQL)
2. Índices para las queries más comunes
3. Script de migración con Prisma o Drizzle
```

## Ejercicio
- [ ] Diseña el schema para un sistema de reservas de citas
- [ ] Pide que identifique posibles problemas de performance
- [ ] Genera el código de migración listo para ejecutar
