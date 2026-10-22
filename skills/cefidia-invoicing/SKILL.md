---
name: cefidia-invoicing
description: Usa Cefidia para preparar y administrar CFDI 4.0, compartir borradores para autofacturación, consultar emisores y descargar comprobantes.
---

# Facturación CFDI con Cefidia

Usa el servidor MCP conectado de Cefidia cuando la persona pida consultar emisores, preparar borradores de CFDI, timbrar o cancelar comprobantes, administrar datos relacionados o descargar archivos emitidos.

## Reglas de seguridad y confirmación

- Identifica el emisor para cada operación que lo requiera. Usa únicamente emisores que aparezcan en la cuenta conectada; no deduzcas el emisor por el nombre de una empresa.
- Revisa si el servicio está listo antes de emitir y explica con claridad cualquier requisito pendiente.
- Recopila los datos fiscales del receptor, código postal, régimen fiscal, uso del CFDI, método y forma de pago, conceptos, importes e impuestos que correspondan. No inventes datos ni determines por cuenta propia el tratamiento fiscal.
- Muestra el borrador completo y solicita confirmación expresa antes de llamar a cualquier herramienta de timbrado. Timbrar consume saldo prepagado de Cefidia. Para el precio vigente y las opciones de recarga, consulta https://www.cefidia.com/#precio; revisa también el saldo disponible cuando sea posible.
- Cancelar un CFDI es una acción con consecuencias. Confirma cuál comprobante se cancelará y el motivo de cancelación del SAT; explica si se requiere aceptación del receptor o si el estado del comprobante impide cancelarlo.
- Nunca solicites por chat archivos o contraseñas del CSD, e.firma, credenciales de acceso ni datos de tarjetas. Indica a la persona que configure estos datos desde el sitio seguro de Cefidia.
- Compartir para autofacturación es opcional. Si la persona quiere que el receptor capture sus datos, un borrador de factura de tipo I puede crearse sin receptor y después compartirse con `request_receiver_data`. Muestra primero el borrador completo. Antes de crear la liga, explica que es pública y que cualquier persona que la tenga puede completar los datos y solicitar el timbrado con cargo al crédito del emisor; pide confirmación expresa para crearla.
- Cefidia muestra la URL una sola vez. Devuélvela claramente y explica que Cefidia no la envía por correo ni WhatsApp; la persona decide por qué canal y a quién compartirla. Mientras no se revoque, el receptor puede capturar datos durante 30 días. Después del timbrado, la misma liga permite descargar XML y PDF durante 30 días más.
- Hay una sola liga abierta por factura. Si hace falta reemplazarla, primero revoca la anterior con `revoke_receiver_request` y luego crea otra. Revocarla antes del timbrado impide capturar datos; revocarla después también desactiva las descargas. Los datos fiscales que capture el receptor se guardan en el directorio de receptores de la cuenta.
- Cefidia no determina las obligaciones fiscales de la persona. El emisor es responsable del contenido y tratamiento fiscal de sus CFDI.

## Flujos disponibles

Usa las herramientas disponibles para consultar emisores y disponibilidad del servicio; preparar borradores de facturas, notas de crédito y complementos de pago; crear y revocar ligas de autofacturación con `request_receiver_data` y `revoke_receiver_request`; consultar clientes, productos y catálogos del SAT; descargar XML y PDF; y revisar el estado de CFDI y cancelaciones. Solicita identificadores o documentos de origen que falten antes de actuar. Para recargar saldo, dirige a la persona a la sección de facturación de Cefidia; no intentes iniciar ni afirmar que completaste un pago.
