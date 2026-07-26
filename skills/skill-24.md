# Skill 24 — Construir prompts iterativos

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Técnica de refinar un prompt en múltiples rondas hasta obtener exactamente el resultado deseado, tratando cada iteración como un experimento.

## ¿Por qué importa?
El primer prompt raramente es perfecto. Saber cómo iterar eficientemente es la diferencia entre un vibecoder novato y uno experto.

## Framework de iteración
```
Ronda 1: Prompt general → evalúa qué faltó o estuvo mal
Ronda 2: Agrega las restricciones que faltaron → evalúa
Ronda 3: Ajusta el formato o el nivel de detalle → evalúa
Ronda 4: Guarda el prompt final como plantilla
```

## Señales de que tu prompt necesita iteración
- La IA hace preguntas en vez de implementar
- El código generado tiene librerías que no pediste
- El nivel de abstracción no es el que necesitas
- La IA inventa requisitos que no especificaste

## Ejercicio
- [ ] Elige una tarea y documenta cada iteración de tu prompt
- [ ] Cuenta cuántas rondas necesitas en promedio
- [ ] Identifica el patrón de lo que siempre olvidas incluir en el primer prompt
