---
date: '2026-08-20T15:27:42-07:00'
draft: false
title: 'YOLO with Docker Sandbox'
tags: ['isolation', 'claude-code']
---

I'm a smidge paranoid about giving Claude Code access to my shell. The [Anthropic sandbox didn't cut it]( {{< ref "anthropic-sandbox-disappointment/" >}} ). So the search continued...

### Maybe containers?

I considered Docker containers. They are familiar. Unfortunately, they aren't quite the full system isolation I was hoping for. For example, Moonshot observed [Kimi K3 agents crashing their containers regularly](https://github.com/MoonshotAI/Kimi-K3/blob/3cb39dfd32e51c3328e2e4b4af21341247d06c43/k3_tech_report.pdf):

> In our early experiments with traditional container-based sandbox runtimes, we observed several kernel panics and deadlocks caused by unintended agent operation.

### Isolation, for real

I guess it's time for a new machine or a full VM. I was dreading a slow launch experience, but was pleasantly surprised to find a quick launch [VM from Docker](https://docs.docker.com/ai/sandboxes/).

It's familiar, and I'm often happy with the defaults. In the end, a few irks sent me looking for alternatives. My thoughts along the way:

### Docker sbx, the good news

It launches fast, as advertised. The CLI feels concise and clean for my needs.

It has reasonable defaults:
- mounting only the directory you launch from
- convenient prebuilt agent environments, I tried it with claude
- firewall, with easy config
- storing your auth tokens outside the container (mixed bag)
- Claude launches with `--dangerously-skip-permissions` (aka "yolo" mode)

This last one was especially fun.

### Docker sbx, the bad news

Probably the biggest downside is that you are required to log in with a docker account to use it.

Also, storing the auth tokens outside the container ended up breaking `/remote-control` in Claude Code, because it follows a different, unexpected authentication path. The only way I was able to get remote control working again was to disable the token injection, and allow the container to keep the tokens locally.

Finally, I ended up with some inconsistent file issues. I was writing files to the mounted directory on the host and client. The client got an inconsistent view of the file, with a bunch of null bytes at the end, where the host had added some content. It was a drag, but a cool opportunity for Claude to shine. Claude Code debugged and resolved the issue from within the sandbox, plus gave me the preventative fix (turning off the caching) to run on the host side.

### Final verdict

If the quirks don't bother you, and you like the familiarity of Docker, then I highly recommend it.

It was good enough for me to feel comfortable running Claude Code on my machine. It let me experience the magic of Claude. It was cool to watch it debug the file system caching bug so fast, and fix it on its own. I especially loved having the agent go nuts without blocking on my approvals. For that, I'll appreciate Docker's help along the way.

Still, I'm going to keep looking. It bothers me to log in to a remote service, just to attach to a VM on my own machine. So I'm researching alternatives. I'll let you know when I find something better.
