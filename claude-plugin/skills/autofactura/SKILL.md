---
name: autofactura
description: "Procedimiento para que el cliente final capture sus datos fiscales en un enlace público y con eso timbre su factura. Úsala cuando el usuario vende a quien no conoce y no quiere pedirle sus datos, o quiere un enlace o QR para que el cliente se facture solo."
---

# El cliente se factura solo

Solo para una factura de ingreso sin carta porte. Cualquier otro documento lleva su receptor.

1. Prepara la factura con `prepare_document` y un CFDI completo, pero sin `Receptor` y sin `Fecha` (la fecha será la del momento en que el cliente envíe sus datos). Conceptos, impuestos y totales van definitivos. Guarda el `document`.
2. Muestra el resumen al usuario y pídele que confirme antes de crear el enlace: pedirlo aprueba el timbrado de esa factura, una sola vez y tal como está preparada. Cuando el cliente envíe sus datos se timbra de inmediato, con un timbre del usuario y sin volver a preguntar.
3. `request_receiver_data` con `document` y sin `name`. Opcionales: `cfdi_use`, el uso que el formulario muestra preseleccionado (G03 si se omite; el cliente puede cambiarlo) y `email` del cliente: con él Cefidia le envía el enlace; sin él la respuesta trae la `url`, que el usuario puede convertir en QR. Es un enlace por venta y vence en 30 días (`expires_at`).
4. El cliente abre el enlace, revisa la factura y captura RFC, nombre, régimen, código postal, uso del CFDI y correo. Cefidia escribe esos datos como `Receptor`, timbra, le envía el documento y avisa al usuario por correo.
5. `get_document` con `document` da el estado: `data_link` es `open`, con su `url`, mientras el enlace está abierto, y `stamped_by_receiver` cuando el cliente ya timbró.

Mientras el enlace está abierto el documento no se puede reemplazar ni borrar. Para cambiarlo: `revoke_receiver_data_link` con `document`, `prepare_document` con `document` y el CFDI corregido, y `request_receiver_data` de nuevo.

Si el PAC rechaza los datos del cliente, la página le muestra el motivo, no se usa timbre y puede corregir; tras 10 rechazos el enlace se cierra. Si el usuario no tiene timbres, el enlace sigue abierto y el cliente solo ve que no se puede timbrar por ahora; el usuario compra timbres en la página Timbres.
