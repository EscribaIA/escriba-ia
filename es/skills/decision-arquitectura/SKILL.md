---
name: decision-arquitectura
description: Registra decisiones técnicas como ADR (Architecture Decision Records) en docs/decisiones, con contexto, opciones evaluadas, decisión, consecuencias y estado, numeradas y enlazadas entre sí. Úsala cuando el usuario diga "documenta esta decisión", "ADR", "por qué elegimos X", "dejemos registro de esto", cuando se compare tecnologías o enfoques en la conversación, o cuando se reemplace una decisión anterior.
---

# Registro de decisiones de arquitectura (ADR)

Un ADR responde dentro de seis meses la pregunta "¿por qué está hecho así?". Es corto, honesto sobre los costos y nunca se borra: si cambia la decisión, se escribe uno nuevo que reemplaza al anterior.

## Idioma

Escribe todo lo que entregues (documentos, títulos, tablas, mensajes en el chat) en el idioma en que te escribe el usuario. Si el usuario te habla en inglés, entrega en inglés aunque estas instrucciones estén en español. Si el proyecto ya tiene documentación en otro idioma, pregunta cuál prefiere antes de mezclar. Los nombres de carpetas y archivos sugeridos aquí son un ejemplo: si el proyecto ya tiene sus propias carpetas de documentación, respétalas.

## Paso 1: Ubicar el registro

- Busca una carpeta existente: `docs/decisiones/`, `docs/adr/`, `adr/`, `doc/architecture/decisions/`. Si existe, respeta su formato y numeración.
- Si no existe, crea `docs/decisiones/` con un `README.md` que sea el índice.

## Paso 2: Reunir el contexto

Saca la información de la conversación y del código. Si falta algo esencial, pregunta en una sola tanda:

- ¿Qué problema o fuerza obliga a decidir? (requisito, incidente, costo, plazo)
- ¿Qué opciones se consideraron? Mínimo dos, incluida "no hacer nada" si es real.
- ¿Qué se eligió y quién lo decidió?

## Paso 3: Escribir el ADR

Nombre de archivo: `NNNN-titulo-en-kebab-case.md` (por ejemplo `0007-usar-postgresql-en-vez-de-mongodb.md`). El número es el siguiente disponible.

```markdown
# NNNN. Título en forma de decisión

- **Estado:** Propuesta | Aceptada | Reemplazada por [NNNN](NNNN-....md) | Obsoleta
- **Fecha:** AAAA-MM-DD
- **Decisores:** nombres o roles

## Contexto
Qué está pasando, qué restricciones hay. Hechos, no opiniones. 1 a 3 párrafos.

## Opciones consideradas
### Opción A: ...
- A favor: ...
- En contra: ...
### Opción B: ...

## Decisión
"Elegimos X porque ..." Una frase clara y luego la justificación principal.

## Consecuencias
- Positivas: ...
- Negativas y costos aceptados: ...
- Qué tendremos que vigilar: ...

## Referencias
Enlaces a issues, PRs, benchmarks, documentación.
```

Reglas:

- El título es la decisión, no el tema: "Usar colas SQS para los webhooks", no "Webhooks".
- Las consecuencias negativas son obligatorias. Una decisión sin costos no es creíble.
- Máximo una página. Si necesitas más, el detalle va en un documento de diseño enlazado.

## Paso 4: Mantener el índice y los enlaces

- Agrega la línea al índice `docs/decisiones/README.md`: `| NNNN | Título | Estado | Fecha |`.
- Si la nueva decisión reemplaza a otra, edita el ADR anterior solo para cambiar su estado a "Reemplazada por NNNN". No borres su contenido.

## Paso 5: Confirmar

Muestra al usuario el título, el estado y la ruta del archivo. Si lo dejaste en "Propuesta", recuérdale quién debería aprobarlo.
