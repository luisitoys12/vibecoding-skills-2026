# Skill 12 — Optimizar queries SQL/NoSQL con IA

**Nivel:** Backend  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Pasarle una query lenta o ineficiente a la IA para obtener una versión optimizada con explicación de por qué es mejor.

## ¿Por qué importa?
Las queries lentas matan el rendimiento en producción. La IA puede identificar N+1, missing indexes y joins innecesarios al instante.

## Plantilla de prompt
```
Optimiza la siguiente query SQL:
[pegar query]

Contexto:
- Motor: [PostgreSQL/MySQL/SQLite]
- Tamaño estimado de tablas: [filas aproximadas]
- Índices actuales: [lista o "no sé"]

Quiero:
1. La query optimizada
2. Explicación de cada mejora
3. Índices recomendados para agregar
4. EXPLAIN ANALYZE esperado
```

## Ejercicio
- [ ] Toma la query más lenta de tu proyecto y optimízala
- [ ] Compara el tiempo de ejecución antes y después
- [ ] Pide a la IA que identifique el problema N+1 en tu ORM
