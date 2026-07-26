# Skill 11 — Generar datos de prueba realistas

**Nivel:** Código  
**Compatible con:** Claude, ChatGPT, Gemini, Cursor

## ¿Qué es?
Pedirle a una IA que genere seed data, fixtures o factories con datos realistas y tipados para poblar bases de datos o mocks de API.

## ¿Por qué importa?
Datos de prueba malos (foo, bar, test123) hacen que los bugs de producción sean invisibles en desarrollo. Datos realistas los exponen.

## Plantilla de prompt
```
Genera [N] registros de seed data para la entidad [nombre] con este schema:
[pegar schema o tipo TypeScript]

Requisitos:
- Datos realistas (nombres, emails, fechas coherentes)
- Variedad suficiente para probar edge cases
- Formato: [JSON / SQL INSERT / código de factory]
- Idioma de los datos: [español/inglés]
```

## Ejercicio
- [ ] Genera 20 usuarios ficticios con datos mexicanos (nombres, CURPs, teléfonos)
- [ ] Genera productos con precios en rango realista para un e-commerce
- [ ] Úsalos en un seed script y verifica que no rompen constraints de la BD
