# Cefidia

Emite y administra facturas electrónicas mexicanas (CFDI 4.0) desde Claude: facturas, notas de crédito, complementos de pago y carta porte, con sus archivos XML y PDF.

El plugin instala guías de uso (skills) y conecta el servidor MCP remoto de Cefidia, `https://cefidia.com/mcp`. La persona inicia sesión en Cefidia con OAuth; el plugin no guarda contraseñas, certificados ni datos de pago.

Para instalarlo en Claude Code:

```text
/plugin install cefidia --marketplace cefidia/cefidia-plugin
```

- Sitio: <https://www.cefidia.com/>
- Documentación: <https://docs.cefidia.com/>
- Soporte: <https://docs.cefidia.com/ayuda/soporte/>
- Privacidad: <https://docs.cefidia.com/legal/privacidad/>
- Términos: <https://docs.cefidia.com/legal/terminos/>
- Editor: AUGE TEC, S.A.S. de C.V.
- País: México

## Quién timbra y cancela los CFDI

En México, solo un Proveedor de Certificación de CFDI (PAC) autorizado por el Servicio de Administración Tributaria (SAT) puede timbrar y cancelar un CFDI. Cefidia no es un PAC. El timbrado y la cancelación los realiza:

- **Prodigia Procesos Digitales Administrativos, S.A. de C.V.** (RFC PPD101129EA3)
- Regulador: Servicio de Administración Tributaria (SAT), México
- Autorización como PAC: número 09763 del SAT, publicada el 19 de febrero de 2013
- Países que atiende: México

Cefidia (AUGE TEC, S.A.S. de C.V.) prepara el comprobante, lo sella con el certificado (CSD) del propio emisor y lo envía al PAC. Ni Cefidia ni el plugin determinan el tratamiento fiscal de una operación: el emisor es responsable del contenido de sus CFDI.

## Qué pueden hacer las herramientas del servidor

El servidor tiene 47 herramientas. Muchas solo leen datos, pero otras **envían, publican, borran, cobran o cambian accesos**:

### Cobran saldo o mueven valor

- `stamp_document` y `stamp_signed_xml` timbran un CFDI ante el PAC. Cada timbre consume saldo prepagado de Cefidia (precio vigente en <https://www.cefidia.com/#precio>). Ambas piden confirmación: la primera llamada solo devuelve un resumen y un token, y timbran únicamente al llamarlas de nuevo con ese token. Ninguna de las dos envía correos.
- `move_stamps` mueve timbres prepagados entre la cuenta de un distribuidor y las de sus clientes.
- `create_price_list`, `update_price_list`, `assign_price_list` y `delete_price_list` fijan el precio por timbre que pagan los clientes de un distribuidor.
- El plugin no hace pagos ni recargas: el saldo se recarga en el sitio de Cefidia mediante Mercado Pago.

### Envían o publican

- `send_document` envía por correo un CFDI ya timbrado, con un enlace a su XML y PDF, al correo guardado del receptor o a un máximo de 5 direcciones. La primera llamada solo muestra el documento y todas las direcciones; envía únicamente al llamarla de nuevo con el token, y cambiar una dirección exige otra confirmación.
- `stamp_document` y `stamp_signed_xml` envían el CFDI al PAC y al SAT; el comprobante timbrado queda registrado ante el SAT.
- `cancel_document` envía al SAT la cancelación de un CFDI emitido; `answer_cancellation_request` acepta o rechaza ante el SAT la cancelación que pidió otro emisor. Ambas piden la misma confirmación en dos llamadas.
- `request_receiver_data` crea un enlace público para que un cliente capture sus datos fiscales. Cualquiera que tenga el enlace puede completar los datos y solicitar el timbrado con cargo al saldo del emisor. Pedir el enlace de una factura aprueba su timbrado, una sola vez y tal como está preparada: el cliente solo agrega sus datos fiscales y el uso del CFDI, no puede cambiar conceptos ni importes, y al enviarlos se timbra sin volver a preguntar; el cliente recibe por correo el CFDI timbrado. Si se indica un correo, Cefidia envía el enlace a esa dirección.
- `invite_client` hace que Cefidia envíe un correo de invitación a la dirección indicada.
- `start_sat_sync` descarga del SAT, con la e.firma (FIEL) del contribuyente, sus CFDI emitidos y recibidos; `import_xml_documents` importa CFDI timbrados en otro sistema.

### Borran

- `delete_document` borra un documento preparado que aún no se timbra.
- `delete_receiver`, `delete_waybill_part`, `delete_invoicing_preference` y `delete_price_list` borran receptores, datos de carta porte, preferencias de facturación y listas de precios.
- `remove_taxpayer` quita un contribuyente de la cuenta y destruye su CSD y su FIEL; `remove_taxpayer_logo` quita su logotipo.
- `revoke_receiver_data_link` cierra un enlace de captura de datos.

### Cambian accesos o datos de la cuenta

- `add_taxpayer`, `add_test_taxpayer` y `update_taxpayer` agregan o modifican contribuyentes (emisores) de la cuenta; `set_taxpayer_logo` cambia el logotipo de sus PDF.
- `invite_client` y `release_client` dan de alta o liberan a un cliente de un distribuidor, que así gana o pierde acceso a sus timbres y precios.
- `save_receiver`, `save_waybill_part`, `create_invoicing_preference`, `update_invoicing_preference`, `prepare_document` y `set_referral_name` crean o modifican datos guardados en la cuenta. Una preferencia de facturación es contenido del usuario: sus criterios y, si quiere, un CFDI.

### Solo leen

`get_status`, `list_documents`, `get_document`, `find_receiver`, `list_waybill_parts`, `list_invoicing_preferences` y `get_invoicing_preference` (lo que el usuario guardó, tal como lo guardó), `list_cfdi_templates` y `get_cfdi_template` (CFDI de ejemplo, como datos), `list_clients`, `list_stamp_moves`, `list_price_lists`, `get_referral_link`, `search_catalog` y `check_rfc` (consulta si un RFC aparece en las listas del SAT de los artículos 69 y 69-B del CFF).

## Guías que instala

Son archivos fijos del plugin; el servidor no envía instrucciones a Claude.

- `cefidia-invoicing`: uso general y confirmaciones.
- `receptor-del-cfdi`: obtener los datos fiscales del receptor.
- `cobrar-factura-ppd`: factura a crédito y sus complementos de pago.
- `cancelar-documento`: cancelar un CFDI y, con el motivo 01, sustituirlo.
- `nomina-del-periodo`: la nómina de un periodo, un recibo por empleado.
- `autofactura`: el cliente captura sus datos en un enlace y con eso se timbra su factura.

Indican a Claude que muestre el borrador completo y pida confirmación expresa antes de timbrar, cancelar o compartir un enlace, y que nunca pida por chat archivos o contraseñas del CSD o la e.firma ni datos de tarjetas.

---

## Summary in English

Cefidia issues and manages Mexican electronic invoices (CFDI 4.0) from Claude. The plugin installs six skills, which are fixed files, and connects Cefidia's remote MCP server at `https://cefidia.com/mcp` (OAuth sign-in). It stores no passwords, certificates or payment data.

**Licensed party.** In Mexico only a certification provider (PAC) authorized by the tax authority (Servicio de Administración Tributaria, SAT) may certify ("stamp") and cancel a CFDI. Cefidia is not a PAC. Stamping and cancellation are performed by **Prodigia Procesos Digitales Administrativos, S.A. de C.V.** (RFC PPD101129EA3), regulated by the SAT, SAT PAC authorization no. 09763 (published 2013-02-19), serving Mexico. Neither Cefidia nor the plugin decides the tax treatment of a transaction; the issuer is responsible for its CFDI.

**What the server's 47 tools can do:**

- **Pay / move value:** `stamp_document` and `stamp_signed_xml` spend Cefidia prepaid credit per stamp (both require a second call with a confirmation token, and neither sends email); `move_stamps` moves prepaid stamps between a reseller and its clients; the price-list tools set what clients pay per stamp. The plugin never makes payments or top-ups.
- **Send / publish:** `send_document` emails a stamped CFDI (a link to its XML and PDF) to the receiver's saved address or up to 5 addresses, only after a second call confirms the document and every address; stamping submits the CFDI to the PAC and the SAT; `cancel_document` and `answer_cancellation_request` file cancellations with the SAT, with the same two-call confirmation; `request_receiver_data` creates a public link anyone holding it can use to enter data and request stamping charged to the issuer. Asking for an invoice's link approves stamping that invoice once, exactly as prepared: the customer adds only their tax data and CFDI use, cannot change concepts or amounts, and submitting stamps it without asking again (the customer then gets the stamped CFDI by email), and emails the link if an address is given; `invite_client` sends an email invitation; `start_sat_sync` downloads the taxpayer's CFDI from the SAT using their e.firma.
- **Delete:** `delete_document`, `delete_receiver`, `delete_waybill_part`, `delete_invoicing_preference`, `delete_price_list`, `remove_taxpayer` (also destroys its stored CSD and e.firma), `remove_taxpayer_logo`, `revoke_receiver_data_link`.
- **Change access / account data:** adding, changing or removing taxpayers; inviting or releasing a reseller's clients; saving receivers, waybill data, invoicing preferences (the user's own criteria and CFDI) and prepared documents.
- **Read only:** status, documents, directory, the user's saved invoicing preferences, sample CFDI templates (data), catalogs, price lists, stamp moves and SAT blacklist checks (`check_rfc`).

The bundled skills tell Claude to show the full draft and get explicit confirmation before stamping, cancelling or sharing a link, and never to ask for certificate files, passwords or card data in chat.
