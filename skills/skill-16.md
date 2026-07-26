# Skill 16 — Traducir código entre lenguajes

**Nivel:** Código  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor, Copilot

## ¿Qué es?
Convertir código de un lenguaje de programación a otro manteniendo la lógica y adoptando los idioms del lenguaje destino.

## ¿Por qué importa?
Cada lenguaje tiene sus patrones. Una traducción ingenua de Python a Go produce Go horrible. La IA conoce los idioms de cada lenguaje.

## Plantilla de prompt
```
Traduce el siguiente código de [lenguaje origen] a [lenguaje destino]:
[pegar código]

Reglas:
- Usa los patrones idiomáticos del lenguaje destino
- NO hagas una traducción literal línea por línea
- Si hay una biblioteca estándar que haga lo mismo, úsala
- Señala diferencias de comportamiento importantes
```

## Ejercicio
- [ ] Traduce una función de Python a TypeScript
- [ ] Traduce un script bash a Python
- [ ] Verifica que los outputs son idénticos con los mismos inputs
