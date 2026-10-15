# Plugin de Cefidia

Plugin para conectar ChatGPT u otro cliente MCP compatible con el servicio de CFDI 4.0 de Cefidia.

- Servidor MCP: `https://cefidia.com/mcp` (OAuth con registro dinámico de clientes)
- Documentación de Cefidia: <https://docs.cefidia.com>
- País: México
- Editor que aparece en el borrador de la ficha: AUGE TEC, S.A.S. de C.V.

El plugin se conecta al servidor MCP alojado por Cefidia; no aloja un servicio de facturación independiente. Timbrar consume saldo prepagado de Cefidia. El precio publicado actualmente es de $2 MXN, IVA incluido, por comprobante timbrado. El saldo se recarga en Cefidia mediante Mercado Pago. El plugin no procesa datos de pago.

## Instalación

Este repositorio aún no corresponde a una publicación en el directorio público de plugins. Mientras tanto, puedes conectar el servidor MCP directamente:

### ChatGPT

1. Abre **Plugins** en ChatGPT y selecciona **+ → Agregar servidor MCP personalizado**.
2. Escribe **Cefidia** como nombre y usa `https://cefidia.com/mcp` como URL del servidor.
3. Elige OAuth si se solicita autenticación y completa el acceso en Cefidia.
4. Revisa los permisos y selecciona **Crear como plugin**. Después, instálalo desde tu directorio de plugins y selecciónalo en un chat nuevo.

La disponibilidad de MCP con acciones de escritura depende del plan y la configuración del espacio de trabajo. Consulta la [guía oficial de OpenAI para conectar un servidor MCP personalizado](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Claude

En Claude, agrega Cefidia como un conector MCP personalizado y completa la autorización de OAuth. Sigue la [guía de conexión de Claude de Cefidia](https://docs.cefidia.com/empezar/conectar-claude/). Usa el mismo servidor: `https://cefidia.com/mcp`.

El ZIP que se adjunte a los GitHub Releases es el paquete del plugin para su distribución y revisión. Descargarlo desde GitHub no significa que Cefidia ya aparezca en el directorio público de ChatGPT o Codex.

## Contenido del paquete

- `plugin.json`: manifiesto del plugin, borrador de ficha y casos de revisión
- `mcp.json`: configuración de OAuth y del servidor MCP de Cefidia
- `skills/cefidia-invoicing/SKILL.md`: guía de uso y confirmación de operaciones
- `assets/cefidia-icon.png`: icono de 512 × 512 para el directorio, con el logotipo oficial de Cefidia sobre el color de marca
- `assets/cefidia-icon-composer.png`: icono de 180 × 180 proporcionado para el compositor

Este repositorio es un borrador de desarrollo. Las páginas de términos y privacidad de Cefidia se identifican actualmente como borradores legales y tienen campos pendientes; por eso, los metadatos del plugin no las presentan como políticas publicadas. El plugin todavía no está listo para enviarse al directorio público: antes deben publicarse las políticas finales, un medio de contacto de soporte y una grabación real de demostración. Los casos de revisión del manifiesto también son borradores; no indican que el plugin ya haya aprobado una revisión pública.

## Licencia

Aún no se ha elegido una licencia de código abierto para este repositorio. Que sea público no concede por sí solo permiso para reutilizar o redistribuir su contenido.
