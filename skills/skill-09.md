# Skill 09 — Escribir system prompts efectivos

**Nivel:** Base  
**Compatible con:** Claude, ChatGPT, Gemini, cualquier API de LLM

## ¿Qué es?
Redactar el system prompt (instrucciones de sistema) que define el rol, tono, restricciones y formato de respuesta de un agente IA.

## ¿Por qué importa?
El system prompt es el código fuente de un agente. Un buen system prompt define la diferencia entre una IA genérica y una especializada en tu caso de uso.

## Estructura de un buen system prompt
```
Rol: Eres [descripción específica del rol].
Contexto: [en qué proyecto/empresa/contexto opera].
Tareas principales: [lista de lo que debe hacer].
Restricciones: [lista de lo que NO debe hacer].
Formato de respuesta: [cómo debe estructurar sus respuestas].
Tono: [formal/informal/técnico/amigable].
```

## Ejercicio
- [ ] Escribe un system prompt para un agente que revisa PRs
- [ ] Pruébalo con 3 PRs reales y evalúa la calidad de las respuestas
- [ ] Itera hasta que el 80% de sus comentarios sean útiles
