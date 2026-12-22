# Plugin de Cefidia

Plugins para conectar ChatGPT, Claude y otros clientes MCP compatibles con el servicio de CFDI 4.0 de Cefidia.

- Servidor MCP: `https://cefidia.com/mcp` (OAuth con registro dinámico de clientes)
- Documentación de Cefidia: <https://docs.cefidia.com>
- País: México
- Editor que aparece en el borrador de la ficha: AUGE TEC, S.A.S. de C.V.

El plugin se conecta al servidor MCP alojado por Cefidia; no aloja un servicio de facturación independiente. Timbrar consume saldo prepagado de Cefidia. Consulta el precio vigente y las opciones de recarga en la [página de Cefidia](https://www.cefidia.com/#precio), donde las recargas se realizan mediante Mercado Pago. El plugin no procesa datos de pago.

## Instalación

### ChatGPT

1. Abre **Plugins** en ChatGPT y selecciona **+ → Agregar servidor MCP personalizado**.
2. Escribe **Cefidia** como nombre y usa `https://cefidia.com/mcp` como URL del servidor.
3. Elige OAuth si se solicita autenticación y completa el acceso en Cefidia.
4. Revisa los permisos y selecciona **Crear como plugin**. Después, instálalo desde tu directorio de plugins y selecciónalo en un chat nuevo.

La disponibilidad de MCP con acciones de escritura depende del plan y la configuración del espacio de trabajo. Consulta la [guía oficial de OpenAI para conectar un servidor MCP personalizado](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Claude Code

```text
/plugin install cefidia --marketplace cefidia/cefidia-plugin
```

El plugin de Claude está en [`claude-plugin/`](claude-plugin/README.md).

Los GitHub Releases adjuntan un ZIP para ChatGPT/Codex. Descargarlo no significa que Cefidia ya aparezca en un directorio oficial de plugins.

## Contenido del paquete

- `plugin.json`: manifiesto del plugin, borrador de ficha y casos de revisión
- `mcp.json`: configuración de OAuth y del servidor MCP de Cefidia
- `skills/`: guías de uso
  - `cefidia-invoicing`: uso general y confirmaciones
  - `receptor-del-cfdi`: datos fiscales del receptor
  - `cobrar-factura-ppd`: factura a crédito y sus complementos de pago
  - `cancelar-documento`: cancelar y sustituir un CFDI
  - `nomina-del-periodo`: la nómina de un periodo
  - `autofactura`: el cliente captura sus datos y con eso se timbra su factura
  - `cefidia-support`: revisar un problema y preparar el mensaje a soporte
- `claude-plugin/` y `.claude-plugin/`: el plugin de Claude y su marketplace
- `assets/cefidia-icon.png`: icono de 512 × 512 para el directorio, con el logotipo oficial de Cefidia sobre el color de marca
- `assets/cefidia-icon-composer.png`: icono de 180 × 180 proporcionado para el compositor

El soporte se atiende en <hola@cefidia.com>; la [guía de soporte](https://docs.cefidia.com/ayuda/soporte/) dice qué incluir. Los casos de revisión del manifiesto no indican que el plugin ya haya aprobado una revisión pública.

## Licencia

[Apache 2.0](LICENSE).
