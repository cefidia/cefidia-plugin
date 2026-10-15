# Plugin de Cefidia

Plugin para conectar ChatGPT u otro cliente MCP compatible con el servicio de CFDI 4.0 de Cefidia.

- Servidor MCP: `https://cefidia.com/mcp` (OAuth con registro dinámico de clientes)
- Documentación de Cefidia: <https://docs.cefidia.com>
- País: México
- Editor que aparece en el borrador de la ficha: AUGE TEC, S.A.S. de C.V.

El plugin se conecta al servidor MCP alojado por Cefidia; no aloja un servicio de facturación independiente. Timbrar consume saldo prepagado de Cefidia. El precio publicado actualmente es de $2 MXN, IVA incluido, por comprobante timbrado. El saldo se recarga en Cefidia mediante Mercado Pago. El plugin no procesa datos de pago.

## Instalación

El paquete incluye la configuración del servidor MCP en `mcp.json` y las instrucciones del plugin. En ChatGPT o Codex no hace falta agregar el servidor MCP por separado; durante la instalación, el usuario sólo debe autorizar el acceso a Cefidia mediante OAuth.

### ChatGPT y Codex desde GitHub

1. Instala Codex CLI si aún no lo tienes y agrega el catálogo de este repositorio:

   ```sh
   codex plugin marketplace add cefidia/cefidia-plugin
   ```

2. En la aplicación de escritorio de ChatGPT/Codex, abre el directorio de plugins, selecciona **Plugins de Cefidia** e instala **Cefidia CFDI**.
3. Autoriza el acceso en Cefidia cuando aparezca la pantalla de OAuth. Después puedes elegir el plugin desde un chat nuevo.

La instalación agrega el plugin y su conexión MCP de una vez. OAuth sigue siendo necesario para vincular la cuenta de cada usuario. Esta distribución desde GitHub es un catálogo del repositorio para la aplicación de escritorio; todavía no equivale a estar listado en el directorio público universal.

Cuando se apruebe la publicación pública, los usuarios podrán instalar Cefidia desde el directorio público de plugins y autorizar su cuenta, sin agregar el MCP manualmente.

### Claude

Claude no instala este paquete de ChatGPT/Codex. Para usar Cefidia en Claude, agrega el servidor MCP de Cefidia como conector personalizado y autoriza OAuth. Sigue la [guía de conexión de Claude de Cefidia](https://docs.cefidia.com/empezar/conectar-claude/); la URL del servidor es `https://cefidia.com/mcp`.

## Contenido del paquete

- `plugin.json`: manifiesto del plugin, borrador de ficha y casos de revisión
- `mcp.json`: configuración de OAuth y del servidor MCP de Cefidia
- `skills/cefidia-invoicing/SKILL.md`: guía de uso y confirmación de operaciones
- `assets/cefidia-icon.png`: icono de 512 × 512 para el directorio, con el logotipo oficial de Cefidia sobre el color de marca
- `assets/cefidia-icon-composer.png`: icono de 180 × 180 proporcionado para el compositor

Este repositorio es un borrador de desarrollo. Las páginas de términos y privacidad de Cefidia se identifican actualmente como borradores legales y tienen campos pendientes; por eso, los metadatos del plugin no las presentan como políticas publicadas. El plugin todavía no está listo para enviarse al directorio público: antes deben publicarse las políticas finales, un medio de contacto de soporte y una grabación real de demostración. Los casos de revisión del manifiesto también son borradores; no indican que el plugin ya haya aprobado una revisión pública.

## Licencia

Aún no se ha elegido una licencia de código abierto para este repositorio. Que sea público no concede por sí solo permiso para reutilizar o redistribuir su contenido.
