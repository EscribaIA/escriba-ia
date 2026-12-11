# 0003. Usar una cola para procesar los webhooks de pago

- **Estado:** Aceptada
- **Fecha:** 2026-11-18
- **Decisores:** Líder técnico, equipo de backend

## Contexto

La pasarela de pago nos notifica cada cobro con un webhook y espera una respuesta `200` en menos de 5 segundos. Si no la recibe, reintenta hasta 3 veces y después marca la notificación como fallida.

Hoy procesamos todo dentro del mismo request: validamos la firma, actualizamos el pedido, generamos la factura y enviamos el correo al cliente. En los picos de fin de mes ese proceso tarda entre 6 y 9 segundos, la pasarela corta la conexión y reintenta. En noviembre esto generó 41 pedidos con el pago aplicado dos veces y 12 notificaciones perdidas que hubo que conciliar a mano.

## Opciones consideradas

### Opción A: Optimizar el proceso actual

- A favor: no agrega infraestructura nueva.
- En contra: la factura y el correo dependen de servicios externos que no controlamos. Aunque optimicemos nuestro código, un servicio lento vuelve a romper el límite de 5 segundos.

### Opción B: Responder `200` de inmediato y procesar con una cola

- A favor: el endpoint solo valida la firma y encola el evento, lo que tarda menos de 200 ms. Un worker procesa los eventos con reintentos controlados por nosotros.
- En contra: agrega una pieza más (la cola) y un proceso worker que hay que desplegar y monitorear. El pedido se actualiza unos segundos después, no al instante.

### Opción C: No hacer nada y conciliar a mano

- A favor: cero esfuerzo de desarrollo.
- En contra: el equipo de finanzas dedica unas 6 horas al mes a conciliar, y los cobros duplicados generan reclamos de clientes.

## Decisión

**Elegimos la opción B**: el endpoint de webhooks valida la firma, guarda el evento en la cola y responde `200`. Un worker procesa cada evento de forma idempotente usando el `id` del evento de la pasarela como clave, de modo que un reintento nunca aplica el mismo pago dos veces.

## Consecuencias

- **Positivas:**
  - Se eliminan los cobros duplicados por timeout.
  - Los reintentos dependen de nosotros, con espera creciente y una cola de errores para revisar a mano.
- **Negativas y costos aceptados:**
  - Un servicio más que operar: la cola y el worker.
  - El cliente puede ver el pedido como "pendiente" durante unos segundos después de pagar.
  - Las pruebas de integración se vuelven más complejas porque el flujo pasa a ser asíncrono.
- **Qué tendremos que vigilar:**
  - El tamaño de la cola y el tiempo de espera de los eventos (alerta si un evento espera más de 2 minutos).
  - La cola de errores: debe revisarse a diario.

## Referencias

- Incidente de conciliación de noviembre (issue #214).
- Reemplaza a la decisión 0001 (Procesar pagos de forma síncrona), que queda marcada como "Reemplazada por 0003" en el índice.
