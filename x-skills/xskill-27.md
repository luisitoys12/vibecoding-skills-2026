# X-Skill 27 — PRD de 10 minutos antes de escribir el primer prompt

**Nivel:** Planeación  
**Compatible con:** Cursor, Claude, ChatGPT, Gemini, Copilot, Bolt, v0  
**Fuente:** [Vibe Coding Best Practices 2026](https://www.youtube.com/watch?v=b49qBJM8rTk) — best practice #1 más compartida en X

---

## ¿Qué es?
Antes de abrir cualquier agente IA, escribir un mini PRD (Product Requirements Document) de una página que responde 5 preguntas clave. La regla viral: **10 minutos de PRD = horas de rework evitado**.

## ¿Por qué funciona?
Sin un PRD, el agente inventa requisitos. Con uno, el agente tiene un norte claro y produce código coherente desde el primer prompt.

## Plantilla de mini PRD (copiable)

```markdown
# PRD: [nombre del proyecto]

## ¿Qué estoy construyendo?
[1-2 oraciones. Qué es, para quién, cuál es el valor]

## Stack elegido
- Frontend: 
- Backend: 
- BD: 
- Auth: 
- Deploy: 

## Features del MVP (máximo 5)
1. 
2. 
3. 
4. 
5. 

## Lo que NO entra en el MVP
- 
- 

## Éxito se ve como...
[describe el estado final cuando el MVP esté listo]
```

## Regla de oro
Si no puedes completar este PRD en 10 minutos, el proyecto no está suficientemente claro en tu cabeza. Piensa más antes de promtear.

## Ejercicio
- [ ] Escribe el PRD de tu próximo proyecto antes de abrir el agente
- [ ] Pega el PRD completo como primer mensaje al agente
- [ ] Mide cuantas iteraciones necesitaste vs proyectos sin PRD
