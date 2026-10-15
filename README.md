# Cefidia plugin

Plugin package for connecting ChatGPT or another compatible MCP client to Cefidia's CFDI 4.0 service.

- MCP endpoint: `https://cefidia.com/mcp` (OAuth dynamic client registration)
- Cefidia documentation: <https://docs.cefidia.com>
- Supported country: Mexico
- Publisher shown in the draft listing: AUGE TEC, S.A.S. de C.V.

The plugin connects to Cefidia's existing hosted MCP server. It does not host a separate billing or invoicing service. Stamping consumes prepaid Cefidia credit; the current published price is MXN $2 per stamped document, VAT included. Credit is purchased through Cefidia using Mercado Pago. The plugin does not process payment details.

## Package contents

- `plugin.json`: plugin manifest, listing draft, and review cases
- `mcp.json`: Cefidia MCP server and OAuth configuration
- `skills/cefidia-invoicing/SKILL.md`: usage and transaction guidance
- `assets/cefidia-icon.png`: 512 × 512 listing icon with the official Cefidia mark on a brand-color background
- `assets/cefidia-icon-composer.png`: supplied 180 × 180 Cefidia app icon for the composer

This repository is a development draft. Cefidia's linked terms and privacy pages currently identify themselves as legal drafts with incomplete fields; the public listing metadata intentionally does not claim that they are published policies. The plugin is not ready for submission to a public plugin directory until those policies are finalized, a support contact is published, and a real demo recording is prepared. The review cases in the manifest are drafts, not a claim that public review has passed.

## Create a GitHub Release

The workflow in `.github/workflows/release-plugin.yml` builds a ZIP and attaches it to a GitHub Release whenever a version tag is pushed. It packages the plugin as `cefidia/` at the archive root, as expected by the plugin package layout.

1. Update `version` in `plugin.json`.
2. Commit and push the change.
3. Create and push a matching tag, for example `v0.1.0` for version `0.1.0`:

   ```sh
   git tag v0.1.0
   git push origin v0.1.0
   ```

The workflow checks that the tag matches the manifest version. It uses the repository's automatically provided `GITHUB_TOKEN` to create the release and upload `cefidia-<version>.zip`; no personal access token or extra secret is needed. GitHub Actions must be enabled, and the token must have permission to create releases.

## License

No open-source license has been selected for this repository. Public visibility alone does not grant permission to reuse or redistribute its code.
