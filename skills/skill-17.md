# Skill 17 — Generar regex desde descripción

**Nivel:** Código  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Describir en texto qué patrón quieres validar o extraer y obtener la expresión regular correcta con explicación.

## ¿Por qué importa?
El regex es uno de los temas más frustrantes en programación. La IA los genera en segundos y además los explica.

## Plantilla de prompt
```
Crea una expresión regular que:
[describe el patrón en español]

Ejemplos que DEBEN coincidir:
[lista de ejemplos válidos]

Ejemplos que NO deben coincidir:
[lista de contraejemplos]

Lenguaje: [JavaScript/Python/PHP/etc.]
Explica cada parte del regex.
```

## Ejercicio
- [ ] Genera regex para validar RFC mexicano
- [ ] Genera regex para extraer todos los URLs de un texto
- [ ] Genera regex para validar contraseñas seguras (8+ chars, mayúscula, número, símbolo)
