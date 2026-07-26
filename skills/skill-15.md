# Skill 15 — Crear pipelines CI/CD con IA

**Nivel:** DevOps  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Generar configuraciones de GitHub Actions, GitLab CI o similares describiendo el flujo de trabajo deseado en lenguaje natural.

## ¿Por qué importa?
La sintaxis de CI/CD es tediosa y fácil de romper. La IA la conoce a la perfección y genera workflows correctos en segundos.

## Plantilla de prompt
```
Crea un workflow de GitHub Actions para:
[describe el pipeline]

Detalles:
- Trigger: [push a main / PR / manual]
- Stack: [lenguaje y runtime]
- Pasos: [lint, test, build, deploy]
- Secrets necesarios: [lista]
- Environments: [staging, production]
```

## Ejercicio
- [ ] Crea un workflow que corra tests en cada PR
- [ ] Agrega un paso de deploy automático a Vercel/Railway en merge a main
- [ ] Verifica que el YAML sea válido con actionlint
