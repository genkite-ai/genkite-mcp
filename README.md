<img src="https://genkite.ai/icon-512.png" width="72" height="72" alt="GenKite">

# GenKite MCP server

Make AI videos, pictures and short films from your AI app. GenKite's MCP server lets GitHub Copilot in VS Code, Claude, ChatGPT, Cursor and other MCP clients make videos and pictures on your [GenKite](https://genkite.ai) account, plan and render multi-shot films, and check models, prices and progress.

GenKite hosts the server, so there is nothing to install: you add one address to your app and sign in with your GenKite account.

| | |
|---|---|
| Server address | `https://mcp.genkite.ai` |
| Transport | Streamable HTTP |
| Sign-in | OAuth (sign in to GenKite and press **Allow**), or an API key |
| MCP Registry name | `ai.genkite/genkite` (entry: [`server.json`](server.json)) |
| Guide | [genkite.ai/mcp](https://genkite.ai/mcp) |

This repository holds the server's documentation. The server itself runs on GenKite and its code is not published here.

## What you can do

- **Make a video clip** from a written prompt, optionally starting from a picture (and ending on another, where the model allows).
- **Make pictures** from a written prompt.
- **Make a short film.** Describe it, and GenKite's writer plans a storyboard of shots with narration. Change it in plain words or shot by shot, then render it into one finished video with an AI voiceover.
- **Check before you spend.** List the models with the shapes, resolutions and lengths each one takes and its starting price, get a quote for exact settings, and see your credit balance.
- **Follow your work.** See progress, get the video and picture links, and list what you've made.

## Before you start

- You need a GenKite account: sign up at [genkite.ai](https://genkite.ai). GenKite is for adults (18+).
- Browsing works on any account: models, quotes and your library. Making videos and pictures spends credits and needs a paid GenKite plan or credit pack. `get_account` shows your balance.
- Nudity and sexual content aren't allowed. Prompts, uploads and results are checked.

## Add it to your app

Every app uses the same address, `https://mcp.genkite.ai`. You sign in with your GenKite account, so there's no key to paste. In GenKite, **Studio › AI apps** shows these steps too, with one-click install buttons for VS Code and Cursor.

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "genkite": { "type": "http", "url": "https://mcp.genkite.ai" }
  }
}
```

VS Code asks you to sign in to GenKite the first time Copilot (in agent mode) uses it.

### Claude (web and desktop)

1. In Claude open **Settings › Connectors** and choose **Add custom connector**.
2. Name it **GenKite**, paste the address and press **Add**, then **Connect**.
3. Sign in to GenKite and press **Allow**. Turn GenKite on from the tools menu in a chat.

### Claude Code

```sh
claude mcp add --transport http genkite https://mcp.genkite.ai
```

Start Claude Code, type `/mcp`, choose **genkite** and sign in to GenKite in the browser.

### ChatGPT

1. In ChatGPT open **Settings › Apps & Connectors**, then **Advanced settings**, and turn on **Developer mode**.
2. Choose **Create**. Name it **GenKite**, paste the address and pick **OAuth** as the sign-in.
3. GenKite opens: sign in and press **Allow**. In a chat, pick GenKite from the **+** menu and ask for a video.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "genkite": { "url": "https://mcp.genkite.ai" }
  }
}
```

In **Cursor Settings › MCP**, press **Connect** next to genkite and sign in to GenKite.

### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json` (or open **Windsurf Settings › Cascade › MCP servers › View raw config**):

```json
{
  "mcpServers": {
    "genkite": { "serverUrl": "https://mcp.genkite.ai" }
  }
}
```

Refresh the MCP servers in Cascade and sign in to GenKite when asked.

### Gemini CLI

Add this to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "genkite": { "httpUrl": "https://mcp.genkite.ai" }
  }
}
```

Start Gemini CLI and run `/mcp auth genkite` to sign in to GenKite.

### Any other MCP client

Give it the address `https://mcp.genkite.ai`. If it can't sign in with OAuth, create an API key in GenKite under **Studio › API keys** and send it as a header:

```
Authorization: Bearer gk_live_…
```

## Try it

- "What can I make with GenKite? Show me the video models and what they cost."
- "Make a 5-second video of a red kite flying over a beach at sunset, 16:9."
- "How much would a 10-second clip cost, and do I have enough credits?"
- "Turn this picture into a short video: https://…"
- "Plan a 30-second film about a coffee shop opening on a rainy morning, with narration. Show me the storyboard before rendering."
- "Make the second shot funnier, then render the film."

A clip takes one to several minutes. Your app gets an id straight away and checks progress with `get_generation`, or `get_film` for films.

## Tools

| Tool | What it does |
|---|---|
| `get_account` | Your plan, your credit balance, and whether the account can make videos and pictures from an AI app |
| `list_models` | The video and picture models: the shapes, resolutions and lengths each one takes, whether it makes sound, its starting price, and whether your account can use it |
| `quote_cost` | What a video or picture would cost with given settings, and whether you have enough credits. Nothing is made or charged |
| `create_video` | Starts a video clip from a prompt, optionally from a start (and end) picture |
| `create_image` | Makes pictures from a prompt |
| `get_generation` | Progress of one video or picture, and its links when it's done |
| `list_generations` | Your most recent videos and pictures, newest first |
| `start_film` | Starts a film from a brief: GenKite's writer plans a storyboard of shots |
| `get_film` | A film's storyboard and render status, the cost to render what's left, the voices, and the final video link |
| `list_films` | Your films, most recently changed first |
| `revise_film` | Asks the writer to change a film's storyboard in plain words |
| `edit_shot` | Rewrites one shot by hand: its title, scene, length and narration |
| `add_shot` | Adds an empty shot at the end of the storyboard |
| `move_shot` | Moves a shot one place earlier or later |
| `remove_shot` | Deletes a shot from the storyboard (its clip stays in your library) |
| `render_shot` | Renders one shot into a clip |
| `render_film` | Renders every shot that has no clip yet, then cuts the finished film with its voiceover |
| `make_final_cut` | Cuts the rendered shots (and voiceover) together into one finished video |
| `add_voiceover` | Records the film's narration with an AI voice |

`create_video`, `create_image`, `render_shot`, `render_film` and `add_voiceover` spend credits each time they run, and their descriptions tell your app so. Planning a film with `start_film` is free with the standard writer. Every tool carries MCP annotations (read-only, destructive, open-world).

## Good to know

- Everything you make is saved in your GenKite library. The links your app gets work for a few hours; the files stay in the library.
- The server only acts on the GenKite account you signed in with. See or disconnect the apps you've connected in **Studio › AI apps**.

## Help

- Help centre: [genkite.ai/help-centre](https://genkite.ai/help-centre)
- Contact: [genkite.ai/contact](https://genkite.ai/contact)
- [Terms](https://genkite.ai/terms) · [Privacy](https://genkite.ai/privacy)
