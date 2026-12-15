# Cheso for Cursor

Turn your ideas, files, and research into presentations (PPT), images, posters, videos, and motion graphics with Cheso. Connect your Cheso account to check your credit balance, work with existing projects, and translate or export files.

## Install and connect

Install **Cheso** from Cursor Marketplace once listed. Open Cursor Settings, find the Cheso MCP server under **Tools & MCP**, and select **Connect**. Sign in to your Cheso account in the browser and approve the requested access. The plugin uses Cheso's remote MCP server with OAuth.

For a local test, extract the package so `.cursor-plugin/plugin.json` is at `~/.cursor/plugins/local/cheso/.cursor-plugin/plugin.json`. Run **Developer: Reload Window** in Cursor. Confirm Cheso is loaded, connect the MCP server, and ask **“Show my Cheso credit balance”** to check the connection without creating work. If Cursor is managed by your organization, the administrator may need to enable local plugin imports.

## Try it

- “Use Cheso to make a three-slide presentation about the water cycle.”
- “Design a Chinese poster for a Saturday community book club.”
- “Find my recent Cheso projects.”
- “Export the presentation from this Cheso project as a PowerPoint file.”

The agent shares result files and a Cheso project link. Open the project in Cheso to view or edit Cheso-native files. Generation may use Cheso credits, and file exports may use your daily export allowance.

## Data and support

When you use Cheso tools, Cursor sends the prompts, selected files, and project or task identifiers needed for the request to `https://mcp.cheso.ai/mcp`. Cheso processes these under the Cheso account you authorize. [Privacy Policy](https://cheso.ai/policy/privacy) · [Terms of Service](https://cheso.ai/policy/terms) · [Support](https://cheso.fillout.com/t/czTVusabWNus)

The plugin source is available under the [MIT License](LICENSE). The Cheso name and logo are Cheso brand assets.
