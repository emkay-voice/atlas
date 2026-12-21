# <img src='https://raw.githubusercontent.com/emkay-voice/atlas/main/icon.png' card_color='#1E2735' width='50' height='50' style='vertical-align:bottom'/> OVOS Atlas

**A map of the OpenVoiceOS ecosystem, read from the code every night** – at
**[emkay.ai/atlas](https://emkay.ai/atlas/)**. Every repo of
OpenVoiceOS, every skill and plugin the community has made, and how they talk to each other:
the bus messages each one sends and listens to, what the messages carry, the settings a user
can change, and where in the code it all happens.

Tonight's map holds:

| | |
|---|---|
| **{{repos}}** repos | from **{{owners}}** owners – OpenVoiceOS, Emkay and the community |
| **{{skills}}** skills and **{{plugins}}** plugins | the rest are libraries, apps, tools and GUIs |
| **{{messages}}** bus messages | in **{{namespaces}}** namespaces, **{{described_msgs}}** of them described |
| **{{settings}}** settings | that a user can change, with their defaults and choices |
| **{{languages}}** languages | that the skills speak |
| **{{python_files}}** Python files | read, every one of them, without running any |

Made from the code {{made}}.

## Where to start

- **[The map](https://emkay.ai/atlas/)** – every repo as a point, joined by the messages between them, with
  *Follow a sentence*: how something you say would go through OpenVoiceOS, in your own language.
- **[Components](https://emkay.ai/atlas/components.html)** – every repo, grouped by who makes it. A repo's page
  has its package, its kind of plugin, its settings, the messages it sends and hears, and a
  diagram of who it talks to.
- **[Bus messages](https://emkay.ai/atlas/bus.html)** – every message by namespace: who sends it, who listens,
  its data and where in the code. Hover a message anywhere for the short story.
- **[Settings and configuration](https://emkay.ai/atlas/settings.html)** – every setting in one table.
- **[Health](https://emkay.ai/atlas/health.html)** – where the code and the descriptions don't agree, and messages
  nobody listens to: tonight **{{nobody_listens}}** sent with no listener, and
  **{{spec_stale}}** in the message spec that no code uses any more.
- **[The ecosystem](https://emkay.ai/atlas/ecosystem.html)** – skills that share sentences, what each OVOS
  channel installs and holds back, which repos are ready for the specifications' `ovos.*` message names,
  the languages.
- **[Changes](https://emkay.ai/atlas/changes.html)** – what changed, night by night, with feeds and a ☆ watch list.
- **[Search](https://emkay.ai/atlas/search.html)** – a message, a repo, a setting or a word.
- **[Data for other tools](https://emkay.ai/atlas/api/index.json)** – the atlas as JSON every night, README
  badges for each repo, and [ovos-prospector](https://github.com/emkay-voice/ovos-prospector): a library, a
  command and an MCP server, so your AI assistant can ask the atlas and Klondike too.

## Read more

1. [What the atlas is](https://emkay.ai/atlas/01-what-the-atlas-is.html) – and what it is not
2. [How it is made](https://emkay.ai/atlas/02-how-it-is-made.html) – from the repos to these pages, every night
3. [Getting your repo in](https://emkay.ai/atlas/03-getting-your-repo-in.html) – and making its page good
4. [docs/bus.yaml](https://emkay.ai/atlas/04-docs-bus-yaml.html) – describing a repo's bus messages in a few lines

OVOS Atlas is made by the [Emkay](https://emkay.ai) project with the tools of
[Emkay's technical manual](https://emkay.ai/technical-manual/). It is not OpenVoiceOS'
official documentation – that is the [OVOS technical manual](https://openvoiceos.github.io/ovos-technical-manual/)
and the [message spec](https://openvoiceos.github.io/message_spec/), which the atlas reads
and links to.

## Questions and ideas

Ask, share an idea or show what you made in [Emkay Dev](https://github.com/orgs/emkay-voice/discussions/categories/emkay-dev) in Emkay's discussions – reading needs no account. Something that doesn't work goes in this repo's [issues](https://github.com/emkay-voice/atlas/issues).

## License

Apache-2.0. Made by [emkay-voice](https://github.com/emkay-voice), maintained by Andreas Lorensen.
The pages are made with the tools of [emkay-voice/technical-manual](https://github.com/emkay-voice/technical-manual).
