# Skill 19 — Crear seeders y migraciones con IA

**Nivel:** Backend  
**Compatible con:** Claude, ChatGPT, Cursor, Copilot

## ¿Qué es?
Generar scripts de migración de base de datos y seeders coherentes con el schema actual, listos para ejecutar en cualquier ambiente.

## ¿Por qué importa?
Las migraciones mal escritas corrompen datos en producción. La IA puede generar migraciones seguras con rollback incluido.

## Plantilla de prompt
```
Genera una migración para [ORM: Prisma/Drizzle/Knex] que:
[describe el cambio: agregar columna, crear tabla, cambiar tipo, etc.]

Schema actual:
[pegar schema relevante]

Incluye:
- Migration up (aplicar cambio)
- Migration down (revertir cambio)
- Validación de que no se pierden datos existentes
```

## Ejercicio
- [ ] Genera una migración que agrega soft delete a una tabla existente
- [ ] Genera el seeder correspondiente con datos de prueba
- [ ] Prueba el rollback sin perder datos
