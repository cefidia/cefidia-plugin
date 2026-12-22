---
name: cancelar-documento
description: "Procedimiento para cancelar un CFDI timbrado y, con el motivo 01, emitir antes el que lo sustituye. Úsala cuando el usuario quiere cancelar, corregir o reemplazar una factura u otro documento, también uno timbrado en otro sistema."
---

# Cancelar y corregir

Para elegir el motivo lee antes `references/motivos.md`.

1. Identifica el documento con `get_document` (`document`: id o folio fiscal) o `list_documents`. Solo se cancela uno emitido en `stamped`; en `cancel_pending` ya hay una cancelación en curso.
2. Elige el motivo con el usuario (01 a 04).
3. Solo con motivo 01, antes de cancelar:
   1. Prepara el CFDI que sustituye con `prepare_document`, con `CfdiRelacionados` de `TipoRelacion` 04 que cite el UUID del documento a cancelar.
   2. Muestra su resumen y, cuando el usuario confirme, timbra con `stamp_document` (`document` y el `confirmation_token` de `prepare_document`).
   3. Su `uuid` o id es el `replacement`.
4. `cancel_document` con `document`, `motivo` y, con motivo 01, `replacement`. La primera llamada no cancela: devuelve un resumen y `confirmation_token`. Muéstralo y, cuando el usuario confirme, llama otra vez con los mismos argumentos y el `confirmation_token`.
5. La respuesta es `canceled` o `waiting_acceptance`. Mientras el receptor no responde, Cefidia consulta al SAT y avisa por correo cuando se resuelve; `get_document` da el estado actual. Si el receptor la rechaza, el documento vuelve a `stamped` y sigue vigente.

Un documento que no está en Cefidia se cancela con su folio fiscal como `document`, más `receiver` (RFC del receptor, o `{id}` o `{name}` del directorio) y `total`; Cefidia confirma antes con el SAT que existe y está vigente. Cancelar necesita el CSD del contribuyente (`get_status` dice si falta).

Un documento que el SAT marca no cancelable (por ejemplo, porque otros documentos vigentes lo relacionan) se rechaza con `invalid_state`. Cancela antes los que lo relacionan o, para corregir un importe sin cancelar, emite una nota de crédito (plantilla `nota-de-credito`, con `get_cfdi_template`).
