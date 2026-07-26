# Skill 10 — Migrar entre frameworks con IA

**Nivel:** Código  
**Compatible con:** Cursor, Claude, ChatGPT, Copilot

## ¿Qué es?
Usar IA para convertir código de un framework a otro (Express → Hono, Vue 2 → Vue 3, CRA → Vite, etc.) manteniendo la lógica intacta.

## ¿Por qué importa?
Las migraciones son lentas y riesgosas. La IA conoce las diferencias entre frameworks y puede hacer conversiones mecánicas en segundos.

## Plantilla de prompt
```
Migra el siguiente código de [framework origen] a [framework destino].

[pegar código]

Reglas:
- Mantén exactamente la misma lógica de negocio
- Usa las APIs y patrones idiomáticos del nuevo framework
- Señala cualquier comportamiento que NO pueda migrarse directamente
- Agrega comentarios donde el comportamiento cambie sutilmente
```

## Ejercicio
- [ ] Migra un componente de Vue 2 Options API a Vue 3 Composition API
- [ ] Migra un servidor Express básico a Hono
- [ ] Verifica con tests que el comportamiento es idéntico
