# Motivos de cancelación (CFDI 4.0)

| Motivo | Cuándo | Sustituto |
|---|---|---|
| 01 | Comprobante emitido con errores con relación: el documento tiene un error y se emite otro que lo sustituye. | Obligatorio: el CFDI nuevo, ya timbrado, que relaciona al cancelado con `TipoRelacion` 04. |
| 02 | Comprobante emitido con errores sin relación: tiene un error y no se emite otro en su lugar. | No lleva. |
| 03 | No se llevó a cabo la operación. | No lleva. |
| 04 | Operación nominativa relacionada en una factura global: una venta incluida en una factura global a público en general se facturó después a nombre del cliente. | No lleva. |

`cancel_document` responde `invalid_input` a un motivo 01 sin `replacement` y a un `replacement` con otro motivo.
