---
name: cobrar-factura-ppd
description: "Procedimiento completo de una venta a crédito: emitir la factura PPD y, por cada pago que llega, su complemento de pago con el saldo correcto. Úsala al facturar a crédito o en parcialidades, o cuando el usuario dice que le pagaron una factura PPD."
---

# Factura PPD y sus complementos de pago

Dos documentos, en momentos distintos. Los CFDI de partida son las plantillas `factura-ppd` y `complemento-de-pago` (`get_cfdi_template`).

Para timbrar cualquiera de ellos: muestra el resumen de `prepare_document` y, cuando el usuario confirme, llama `stamp_document` con `document` y el `confirmation_token` que devolvió. Timbrar no envía correo. Si hay que enviarlo, después de timbrar llama `send_document` con `document` y `send_to`, muestra su resumen y, cuando el usuario confirme, llama otra vez con los mismos argumentos y el `confirmation_token`.

## Emitir la factura

1. `find_receiver` con `query` para el receptor; si no existe, sigue la habilidad `receptor-del-cfdi`.
2. Toma el CFDI de la plantilla `factura-ppd`, complétalo y envíalo con `prepare_document` (`cfdi`).
3. Timbra y guarda el `uuid` de la respuesta: los complementos lo citan.

## Registrar cada pago

1. Pregunta fecha, forma y monto del pago. Si no tienes el UUID de la factura, búscalo con `list_documents` (`receiver`, `type` `["I"]`, `state` `stamped`) y confírmalo con `get_document`.
2. Busca los complementos previos de esa factura: `list_documents` (`receiver`, `type` `["P"]`, `state` `stamped`) y `get_document` de cada uno, buscando un `DoctoRelacionado` con su UUID. Sin ninguno, `NumParcialidad` es 1 e `ImpSaldoAnt` el total de la factura; con alguno, `NumParcialidad` es el siguiente al mayor e `ImpSaldoAnt` el `ImpSaldoInsoluto` de ese último.
3. Toma el CFDI de la plantilla `complemento-de-pago` y llénalo con ese UUID como `IdDocumento`, `NumParcialidad`, `ImpSaldoAnt`, `ImpPagado` (no mayor que el saldo) e `ImpSaldoInsoluto = ImpSaldoAnt - ImpPagado`. El receptor es el de la factura.
4. `prepare_document` y timbra.
5. La factura queda pagada cuando `ImpSaldoInsoluto` es 0. Un pago que cubre varias facturas lleva un solo complemento con un `DoctoRelacionado` por factura.
