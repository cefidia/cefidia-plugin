---
name: nomina-del-periodo
description: "Procedimiento para timbrar la nómina de un periodo de pago a varios empleados, un recibo por empleado. Úsala cuando el usuario quiere pagar la semana, la quincena o el mes a todos o a varios empleados."
---

# Nómina de un periodo

El CFDI de partida de cada recibo es la plantilla `nomina` (`get_cfdi_template`). Cada recibo es un documento y consume un timbre.

1. `get_status`: confirma que el contribuyente tiene `can_stamp` y que `stamping_available` es verdadero.
2. Pregunta o confirma el periodo: `FechaInicialPago`, `FechaFinalPago`, `FechaPago`, `NumDiasPagados` y `PeriodicidadPago`. Son los mismos para todos los recibos ordinarios del periodo.
3. Por cada empleado, `find_receiver` con `query` y `kind` `employee`. Si `missing` no está vacío, pide al usuario lo que falta y guárdalo con `save_receiver` (`id`, `name` y `employee`). Los datos de un empleado nunca se piden por enlace.
4. Pide las percepciones, deducciones y otros pagos de cada uno; arma su CFDI a partir de esa plantilla y recalcula sus totales.
5. `prepare_document` por cada recibo. Guarda cada `document` con su `confirmation_token`.
6. Presenta al usuario la lista: empleado, neto y total de cada recibo. Cuando confirme, `stamp_document` por cada `document` con su `confirmation_token`. Timbrar no envía correo. Para enviar cada recibo timbrado al correo del empleado, llama `send_document` con `document` y `send_to`, muestra su resumen y, cuando el usuario confirme, llama otra vez con los mismos argumentos y el `confirmation_token`. Un token vencido devuelve uno nuevo.
7. Si el PAC rechaza un recibo, queda preparado y no consume timbre: corrige el campo que indica, prepáralo de nuevo con `document` y timbra. Los demás siguen. Uno en `stamping` se consulta después con `get_document`.
8. Al terminar, reporta los recibos timbrados con su folio fiscal y los que siguen pendientes.
