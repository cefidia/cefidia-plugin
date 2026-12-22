---
name: receptor-del-cfdi
description: "Procedimiento para obtener los datos fiscales del receptor de un CFDI: buscarlo en el directorio, guardarlo con los datos que da el usuario o pedírselos al cliente por un enlace. Úsala antes de preparar un documento cuando no tienes todos los datos del receptor."
---

# Datos del receptor

1. `find_receiver` con `query` (nombre o RFC). Si lo encuentra y `missing` está vacío, escribe su nombre, RFC, código postal, régimen y `cfdi_use` en el `Receptor` del CFDI. Si hay varios, pregunta cuál.
2. Si no existe o le falta algo y el usuario tiene los datos: `save_receiver` con `name`, `rfc`, `fiscal_regime`, `postal_code` y, si los da, `cfdi_use` y `email`; con `id` actualiza uno existente. El nombre va exacto, como en la Constancia de Situación Fiscal y sin régimen societario. Un empleado lleva además `employee` con CURP, NSS y cuenta.
3. Si el usuario solo tiene el contacto de un cliente: `request_receiver_data` con `name` y `email`; sin `email` la respuesta trae la `url`, que no se puede volver a obtener. El cliente captura RFC, nombre, régimen y código postal; Cefidia lo guarda como receptor y avisa al usuario por correo. Después, `find_receiver` de nuevo. A un empleado no se le piden datos por enlace.
4. Mientras el enlace siga abierto no se puede pedir otro (`already_requested`). Si el cliente nunca respondió, `revoke_receiver_data_link` con `receiver` (`{id}` o `{name}`) lo cierra.
5. Si el cliente mismo capturará sus datos y timbrará la factura, usa la habilidad `autofactura`.
