<img src="images/icons/atlas.svg" width="96" align="right" alt="">

# OVOS Atlas

**A map of the OpenVoiceOS ecosystem, read from the code every night.** Every repo of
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

- **[Components](components.html)** – every repo, grouped by who makes it. A repo's page
  has its package, its kind of plugin, its settings, the messages it sends and hears, and a
  diagram of who it talks to.
- **[Bus messages](bus.html)** – every message by namespace: who sends it, who listens,
  its data and where in the code. Hover a message anywhere for the short story.
- **[Settings and configuration](settings.html)** – every setting in one table.
- **[Health](health.html)** – where the code and the descriptions don't agree, and messages
  nobody listens to: tonight **{{nobody_listens}}** sent with no listener, and
  **{{spec_stale}}** in the message spec that no code uses any more.
- **[Search](search.html)** – a message, a repo, a setting or a word.

## Read more

1. [What the atlas is](01-what-the-atlas-is.html) – and what it is not
2. [How it is made](02-how-it-is-made.html) – from the repos to these pages, every night
3. [Getting your repo in](03-getting-your-repo-in.html) – and making its page good
4. [docs/bus.yaml](04-docs-bus-yaml.html) – describing a repo's bus messages in a few lines

OVOS Atlas is made by the [Emkay](https://emkay.ai) project with the tools of
[Emkay's technical manual](https://emkay.ai/technical-manual/). It is not OpenVoiceOS'
official documentation – that is the [OVOS technical manual](https://openvoiceos.github.io/ovos-technical-manual/)
and the [message spec](https://openvoiceos.github.io/message_spec/), which the atlas reads
and links to.
