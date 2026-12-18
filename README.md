# Screen Browser skill

Narrated demo and tutorial videos of your web app, from a guide or your AI.

Ask the agent that knows your codebase for a tutorial video of a feature. It writes the walkthrough
in the words your buttons and fields use, [Screen Browser](https://screenbrowser.com) records a real
browser following it against your deployed app, narrates it, adds the on-screen effects, and the
agent hands you the MP4 with a GIF, subtitles and chapters. When the app changes, edit a line and
ask again.

One sentence, *"make a tutorial video of creating a campaign"*, made a 66-second video. The whole
session, from that sentence to the finished video with the exact prompt and every screen along the
way, is in the [Claude Code guide](https://screenbrowser.com/guides/claude-code-demo-video/).

This repository gives your agent two things:

- **The `screenbrowser` skill**: how to read your codebase and write the two guides Screen Browser
  needs (the login flow and the walkthrough), which effect fits which moment, how to check a guide
  for free before recording, and how to review the video before handing it over.
- **The Screen Browser MCP server**: the tools the agent calls to create the project, upload guides,
  check them, start the run, poll it and fetch the video. The server is part of your Screen Browser
  account. Sign-in happens in the browser; there is no key to paste.

## Install

In Claude Code, add this repository as a plugin marketplace and install the `screenbrowser` plugin
from it. The first time the agent uses a Screen Browser tool, your browser opens to sign in and
approve.

ChatGPT, Claude on the web or desktop, Codex, Cursor and other MCP clients connect to the same
server. The [setup page](https://screenbrowser.com/docs/agents/) has the steps for each of them,
including machines without a browser.

## Use

Videos can be recorded on the desktop or as a phone or tablet (`device: iphone`, `android`, `ipad`,
…), in a phone frame on a vertical 9:16 or widescreen 16:9 canvas or as the bare screen; one run is
one device.

Open your app's repository with your agent and ask:

> Make a tutorial video of creating a campaign.

The agent will check credits, create the project (it will ask you for the deployed URL, a demo
user, and the legal attestation), write the guides from your routes and templates, validate them,
show them to you, start the run, and give you the video link a few minutes later.

The MCP server also ships a `get_guide_instructions` tool with the same writing rules, for clients
without this skill and a `write-tutorial-guide` prompt that walks any client through the same flow.

## What your app needs

- If the pages to show sit behind a sign-in, a **demo user** that signs in with email and password:
  no OAuth, no 2FA, no captcha. Seed it with realistic data. A public page needs only its address.
- The deployed URL to record (staging is fine). The app's API and CDN need no list; only
  another site the recording opens as a page (a sign-in on a separate domain) goes in the project's
  allowed hosts. An app that only runs on your computer works through a tunnel: ngrok or
  Cloudflare Tunnel ([how](https://screenbrowser.com/docs/local-apps/)).
- Confirmation that you are allowed to record the app (yours, a client's with permission, or an
  internal tool).

## What it sends, and where

Everything the plugin does goes to one place: the Screen Browser MCP server, over HTTPS, signed in
with your Screen Browser account. The
skill itself is instructions for the agent; it runs nothing on your machine and fetches nothing.

What the agent sends to Screen Browser when you ask for a video:

- the project's settings: your app's URL, the hosts it talks to, the sign-in check, narration
  language and voice;
- the guides it writes from your code: plain sentences naming buttons and fields as they appear on
  screen. Read them before they are saved; the agent shows them to you;
- for an app with a sign-in, the demo user's sign-in details, as project variables. Screen Browser stores them encrypted,
  never returns them through any tool, and uses them only to sign in to your app: before each recording, when you
  test the sign-in, and when `validate_guide` reads the names your signed-in app shows (it opens the pages the
  app's menu links to, skips sign-out, delete, payment and download entries, and records nothing). Values you
  give the agent pass through its conversation; to keep them out of chat, set them on the
  project's page in the Screen Browser dashboard instead;
- run commands: start, poll, cancel, and, only if you agree, a failure report with the recorder's
  screenshot and logs of a run that failed on Screen Browser's side.

It never sends your source code. The agent reads your repository locally to learn the labels; only
the guide text leaves the machine. Nothing is sent to any other service. What Screen Browser keeps,
and for how long, is in the [privacy policy](https://screenbrowser.com/legal/privacy/).

## What it costs

A new account starts free with 10 minutes of video and no card. Plans start at $15 a month, sized
in minutes of finished video, and credit packs can be added on any plan. Checking a guide before
recording is free, and a run that fails is not charged. Videos are capped at five minutes. Current
prices are on the [pricing page](https://screenbrowser.com/pricing/).

## What a guide looks like

Plain language, one step per line, naming things as they appear on screen. Screen Browser turns it
into the script — the narration, the highlights, the pacing — and resolves each step against the
live page:

```
Click "Campaigns"
"Let's create a spring promotion."
Click "New campaign"
Type "Spring promo" into the Name field
Click "Save"
Confirm text "Campaign created" is visible
```

Ids and `name=` attributes are allowed when a step needs precision; class names generated by a build
tool are refused. The full reference, including the optional effect directives, is in
the [guide syntax reference](skills/screenbrowser/references/guide-syntax.md).

## Documentation index for AI agents

The skill carries everything an agent needs to write a guide and run a recording. For anything else —
prerequisites, costs, limitations, the API — the [documentation index](https://screenbrowser.com/llms.txt)
lists the public documentation, and the [agents reference](https://screenbrowser.com/docs/agents/) covers this
integration.

## Support

Issues and ideas about the skill are welcome in this repository. Anything about your account or a
particular recording: use the [contact form](https://screenbrowser.com/contact/).

## License

MIT. Screen Browser itself is a hosted service; this repository contains only the agent-facing
skill and its configuration.
