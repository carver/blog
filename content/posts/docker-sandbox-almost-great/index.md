---
date: '2026-08-20T15:27:42-07:00'
draft: false
title: 'Docker Sandbox, Almost Worthy'
tags: ['isolation', 'claude-code', 'docker']
---

I'm paranoid about giving Claude Code access to my laptop.
[The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) looms.
My last attempt was with the Anthropic sandbox, which [didn't cut it]( {{< ref "anthropic-sandbox-disappointment/" >}} ).
The search continues...

### Maybe containers?

My next thought was Docker containers.
They are familiar, and provide clearer isolation than just fiddling with network and file controls.
Containers are an improvement, but still not designed for untrusted code.

For example, Moonshot observed [Kimi K3 agents crashing their containers regularly](https://github.com/MoonshotAI/Kimi-K3/blob/3cb39dfd32e51c3328e2e4b4af21341247d06c43/k3_tech_report.pdf):

> In our early experiments with traditional container-based sandbox runtimes, we observed several kernel panics and deadlocks caused by unintended agent operation.

That's not as bad as a full on container escape, but those exist too.
It's still too much exposure.
Even if I'm just worried about unpredictable code, I don't want to debug kernel panics on my laptop.
It's time to go to the next level.

### Isolation, for real

The only software solution left that I have handy is a proper Virtual Machine.

I was dreading a slow launch experience, but was pleasantly surprised to find a quick-launching [VM from Docker](https://docs.docker.com/ai/sandboxes/).

Again, it's familiar, and I'm often happy with the defaults.

### Docker sbx, the good news

It launches fast, as advertised.
The CLI feels concise and clean for my needs.

It has reasonable defaults:
- mounting only the directory you launch from
- convenient prebuilt agent environments (I tried Claude)
- firewall, with easy config
- storing your auth tokens outside the container (mixed bag)
- Claude launches with `--dangerously-skip-permissions` (aka "yolo" mode)

This last one is especially great, letting Claude fly has been a delight.

### Docker sbx, the bad news

#### login required

You are required to log in with a docker account to use it.
It feels icky to have your own machine gated behind a service login.

#### `/remote-control` broken

Storing the auth tokens outside the VM is a nice touch.
Unfortunately, it breaks `/remote-control` in Claude Code, because `/rc` follows an unsupported authentication path.

The only way I was able to get remote control working again was to disable the token injection, and allow the container to keep the tokens locally.

#### file sync issues

Finally, files in the mounted directory were not cleanly syncing between the host and VM.
I was writing files to the mounted directory from both sides.
The VM got an inconsistent view of the file, with a bunch of null bytes at the end, where the host had added some content.

It was a drag, but a cool opportunity for Claude to shine.
Claude Code debugged and resolved the issue from within the sandbox (flushing the file cache), plus gave me the preventative fix to run on the host side (turning off the caching).

It still occasionally bites when git rebases, and I end up with a stale folder inode inside the VM. Claude now has instructions to flush the cache when it realizes this is going on.

### Docker sbx, the vibe

Docker Sandbox gave me enough isolation to finally give Claude Code a shot.
I just wanted it to get out of my way.

I especially loved having the agent go nuts without blocking on my approvals.

Unfortunately, it has a few rough edges, and forcing a login is the wrong choice.

### Final verdict

It's almost great, but I can't recommend it whole-heartedly.

For now, Docker Sandbox is working enough for me to focus on other stuff for a bit.
Someday I'll try microsandbox, which had the best launch time in my local benchmarks.

Let me know your experience and recommendations!
