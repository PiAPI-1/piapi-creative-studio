# PiAPI Creative Studio for Claude

Create a square post, a vertical story and a wide banner from the same product photo. Save the copy in Claude, place your picture and logo in the [PiAPI editor](https://piapi.ai/mcp/layouts), and export PNG, ZIP or PDF for free.

## Install in Claude Code

Run each command separately in Claude Code.

```text
/plugin marketplace add PiAPI-1/piapi-creative-studio
/plugin install piapi-creative-studio@piapi-layouts
/reload-plugins
/mcp
```

Choose **piapi-layouts** in the MCP menu and sign in to PiAPI. If you already have Creative Studio from the older PiAPI marketplace, disable that copy before enabling this one. You can reopen your saved layouts with the same PiAPI account.

## Try it

> Save a square layout for Hearth. Use “Handmade ceramics” as the headline, “Shop mugs” as the button text and #184D41 as the brand color.

Open the editor link in the same account, select an existing photo and check each crop. Choose **All sizes · ZIP** to download three PNGs. To save a PDF, use the browser print dialog.

The plugin uses only PiAPI’s [layout service](https://piapi.ai/mcp/design) to save, list and reopen layouts. The service stores the account ID, member email, project text and layout settings. Local pictures stay in the browser tab. Choose them again when reopening a project. No media generation, API key or paid balance is needed.

## Source and support

This is the standalone distribution of [PiAPI Creative Studio 0.4.0](https://github.com/PiAPI-1/piapi-plugin/tree/e83a88b9f4148106a3acfa6bf60bfeb2376b34fe/plugins/creative-studio). The skill, MCP configuration and icon are unchanged. The marketplace name, installation instructions and repository links point to this distribution.

[User guide](plugins/creative-studio/README.md) · [Support](plugins/creative-studio/README.md#support) · [Privacy](https://piapi.ai/privacy-policy) · [Terms](https://piapi.ai/terms-and-conditions) · [MIT license](LICENSE)
