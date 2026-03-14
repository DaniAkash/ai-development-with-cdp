# AI driven Web Development with Chrome DevTools Protocol

Talk by Dani Akash, Founding Engineer at [BrowserOS](https://github.com/browseros-ai/BrowserOS), for [JSLovers Chennai](https://guild.host/jslovers-chennai).

## Event

- Community: JS Lovers Chennai
- Event: [JSLovers Chennai Meetup #9](https://luma.com/kbsp31bs)
- Date: March 7, 2026
- Speaker: Dani Akash, Founding Engineer, BrowserOS
- Video: [YouTube recording](https://www.youtube.com/live/ZThlst8vC60?si=tInBbLan4hGHrFJy&t=1992)

## About the talk

This talk walks through how AI agents can use the Chrome DevTools Protocol to inspect websites, debug issues, iterate on UI, and speed up real web development workflows.

The repository contains both the slides used for the session and the demo pages used to showcase common debugging and development tasks.

## Repository structure

```text
slides/   Slidev deck for the talk
demo/     Demo pages with intentional issues for CDP-based inspection and debugging
```

## Running the slides

```bash
cd slides
pnpm install
pnpm dev
```

This starts the Slidev deck locally.

## Running the demo pages

You can serve the demo pages with any static file server. One simple option is:

```bash
npx http-server ./demo -p 3000 -o
```

To follow the workflow from the talk, launch Chrome with remote debugging enabled:

```bash
open -a "Google Chrome" --args --remote-debugging-port=9222 --user-data-dir=$HOME/chrome-temp-profile
```
