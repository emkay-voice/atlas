# What the atlas is

OpenVoiceOS is not one program. It is a few hundred repos – a core, a listener, an audio
service, a GUI, plugins for speech, wake words, hardware and media, and skills – that work
together by sending each other messages on a shared bus. No single person can keep all of
it in their head, and the descriptions that exist are written by hand, so they fall behind
the code a little every week.

OVOS Atlas is the map of all of it, **made from the code itself, every night**. When a repo
changes, its page changes the next morning. Nobody has to remember to update it.

## What it covers

Tonight: **{{repos}} repos** from **{{owners}} owners**.

- **Every repo of [OpenVoiceOS](https://github.com/OpenVoiceOS)** that isn't archived – also
  the libraries, tools and GUIs, not only skills and plugins.
- **Every repo of [Emkay](https://github.com/emkay-voice)**, OVOS running in a browser and on
  a home server. Emkay's own [technical manual](https://emkay.ai/technical-manual/) goes
  deeper into those; their pages here link to it.
- **Every repo [OVOS Klondike Mercantile](https://andlo.github.io/ovos-klondike-mercantile/)
  lists** – the GitHub-wide directory of OVOS skills and plugins – from the rest of the
  community: OscillateLabs (visage), HiveMind, Neon, smartgic and every single developer who
  has made something for OVOS.

Together they send and listen to **{{messages}} bus messages** in **{{namespaces}}**
namespaces, and offer **{{settings}} settings**.

## Atlas and Klondike

The two belong together. [Klondike](https://andlo.github.io/ovos-klondike-mercantile/) tells
you **what exists** and whether it can be installed: a shop window of everything OVOS. The
atlas tells you **how it fits together**: who sends what to whom, what a message carries, what
breaks if a message changes name. Klondike is where you go to find a skill; the atlas is
where you go to understand it, or to make a new one that works with the rest.

## Who it is for

- **Skill and plugin developers** who want to know which message to send, who will hear it,
  and what data it should carry – and see real code that does it, a click away.
- **Maintainers** who want to see who uses their messages before they change them, and
  which of their messages nobody listens to.
- **Anyone curious** how a voice assistant is put together.

## What it is not

It is **not OpenVoiceOS' official documentation**. That is the
[OVOS technical manual](https://openvoiceos.github.io/ovos-technical-manual/), written by the
people who make OVOS, and the [message spec](https://openvoiceos.github.io/message_spec/),
which says what OVOS' messages mean. The atlas reads the message spec and links to both; it
says what the code does, they say what was meant.

It **judges nobody**. The [Health](health.html) page lists where the code and the
descriptions don't agree, but many of the findings are fine – a message meant for something
outside the ecosystem, or a name built while the program runs. The atlas opens no issues in
anyone's repos.
