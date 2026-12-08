# SVG Diagram for Logseq

Browse SVG Diagram templates, restyle an example, then insert it as an SVG after the selected block. Templates and their examples load from svgdiagram.ai; your notes are not sent.

Select a block and choose **SVG Diagram: Create a diagram** from the command palette, or use the **SVG Diagram** slash command. Pick a template, adjust its title, style, font and accent, and choose **Add to note**.

The marketplace release supports file-based graphs. Database graph attachment synchronization has not been verified.

Example Venn diagram created and inserted with the plugin:

![Example Venn diagram](assets/example.svg)

## Build

With Bun 1.4.3, run `bun install --frozen-lockfile --ignore-scripts` followed by `bun run --cwd apps/logseq package`. Load the `apps/logseq/dist` directory as an unpacked plugin in Logseq developer mode.
