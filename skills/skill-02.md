# Skill 02 — Prompt chaining: encadenar tareas en secuencia

**Nivel:** Base  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot

## ¿Qué es?
Dividir una tarea grande en subtareas encadenadas donde el output de un prompt alimenta el siguiente. Es el patrón más poderoso del vibecoding.

## ¿Por qué importa?
Un solo prompt largo sobrecarga el contexto de la IA. El chaining mantiene cada paso enfocado y el resultado final es más preciso.

## Ejemplo de cadena para un CRUD
1. `Prompt 1:` Define el schema de la entidad Producto en TypeScript
2. `Prompt 2:` Usando ese schema, crea el servicio con operaciones CRUD
3. `Prompt 3:` Usando ese servicio, crea el controller REST con validaciones
4. `Prompt 4:` Usando ese controller, genera los tests de integración

## Ejercicio
- [ ] Implementa un CRUD completo usando exactamente 4 prompts encadenados
- [ ] Copia el output de cada prompt como contexto del siguiente
- [ ] Documenta cuántos tokens aproximados usaste vs hacerlo en un solo prompt
