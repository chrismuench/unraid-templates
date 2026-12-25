# Unraid templates

Unraid Community Applications templates by chrismuench.

| App | What it does | Template |
|---|---|---|
| [Quartermarr](https://github.com/chrismuench/quartermarr-mcp) | MCP server: your AI assistant requests movies and shows in Overseerr or Seerr and manages Plex collections | [templates/quartermarr.xml](templates/quartermarr.xml) |

## Install

Search for the app in the **Apps** tab once it is listed. Until then, follow the app's Unraid guide, for example [Quartermarr on Unraid](https://github.com/chrismuench/quartermarr-mcp/blob/main/docs/unraid.md).

## Maintaining

- One XML per Docker app in `templates/`, icons in `icons/` (PNG, 256x256, served from raw.githubusercontent.com).
- Every field is explained at https://ca.unraid.net/submit/help/xml-field-reference. Put starting values in `Default` and leave the element text empty.
- Changes are picked up the next time Community Applications reads this repo. Existing containers keep their old copy of the template, so mention new settings in the app's docs.
- Check changes with **Validate** and **Scan** at https://ca.unraid.net/submit/new.
