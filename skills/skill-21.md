# Skill 21 — Usar contexto de archivos múltiples

**Nivel:** Base  
**Compatible con:** Cursor, Claude (Projects), ChatGPT (memoria), Copilot Workspace

## ¿Qué es?
Habilidad de seleccionar y proporcionar el contexto mínimo necesario de múltiples archivos para que la IA entienda las dependencias sin sobrecargarse.

## ¿Por qué importa?
Pegar todo el proyecto en un prompt satura el contexto y baja la calidad. Elegir los 3-5 archivos relevantes da mejores resultados.

## Regla de los archivos de contexto
Para cualquier tarea, incluye solo:
1. **El archivo que vas a modificar**
2. **Sus dependencias directas** (imports relevantes)
3. **Los tipos o interfaces que usa**
4. **Un ejemplo de cómo se usa** (si aplica)

## Ejercicio
- [ ] Implementa una feature compleja usando máximo 4 archivos de contexto
- [ ] Compara el resultado vs dar todo el proyecto
- [ ] Documenta qué archivos son "esenciales" en tu proyecto para contexto
