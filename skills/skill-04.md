# Skill 04 — Generar tests unitarios con IA

**Nivel:** Código  
**Compatible con:** Cursor, Claude, ChatGPT, Copilot

## ¿Qué es?
Pedirle a una IA que genere tests unitarios completos para funciones o módulos existentes, incluyendo casos borde.

## ¿Por qué importa?
Los tests son la parte que más se omite en vibecoding. Esta skill cierra esa brecha sin esfuerzo manual.

## Plantilla de prompt
```
Escribe tests unitarios para la siguiente función usando [Jest/Vitest]:
[pegar la función]

Incluye casos:
- Happy path
- Inputs nulos o indefinidos
- Valores fuera de rango
- Strings vacíos
- Errores esperados

No modifiques la función original.
```

## Ejercicio
- [ ] Genera tests para una función de validación de email
- [ ] Verifica que todos los tests pasen sin tocar el código fuente
- [ ] Pide a la IA agregar mocks para dependencias externas
