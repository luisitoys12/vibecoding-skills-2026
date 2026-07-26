# Skill 06 — Documentar APIs automáticamente

**Nivel:** Código  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Usar IA para generar documentación OpenAPI/Swagger o README detallado de endpoints REST o GraphQL a partir del código fuente.

## ¿Por qué importa?
Documentar APIs es la tarea más aburrida y más ignorada del desarrollo. La IA lo hace en segundos.

## Plantilla de prompt
```
Genera documentación OpenAPI 3.0 en YAML para los siguientes endpoints:
[pegar código del router]

Incluye:
- Descripción de cada endpoint
- Parámetros (path, query, body)
- Tipos de respuesta (200, 400, 401, 404, 500)
- Ejemplos de request y response
```

## Ejercicio
- [ ] Genera el YAML para un router Express con al menos 5 endpoints
- [ ] Valídalo en https://editor.swagger.io
- [ ] Genera también un README de la API con ejemplos curl
