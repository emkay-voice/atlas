# How it is made

Every night at a quarter to five (Danish time), a GitHub Action in
[emkay-voice/ovos-atlas](https://github.com/emkay-voice/ovos-atlas) does three things:

1. **Finds the repos.** Every repo of OpenVoiceOS and emkay-voice that isn't archived, and every
   repo [OVOS Klondike Mercantile](https://andlo.github.io/ovos-klondike-mercantile/) lists –
   the list is in [`sources.yaml`](https://github.com/emkay-voice/ovos-atlas/blob/main/sources.yaml).
2. **Reads them.** A shallow copy of each repo's default branch is read by a scanner. It reads
   the code as text and as Python's own syntax tree – **it never runs, installs or imports any
   of it**.
3. **Makes the pages** and publishes them here.

Nothing on the made pages is typed by hand. The few written pages – this one and the three
next to it – are the only ones a person writes.

## What is read from where

| What | Read from |
|---|---|
| package, version, licence, dependencies | `pyproject.toml` or `setup.py` |
| the kind of component (skill, TTS plugin, PHAL plugin, …) | its entry points – the same thing `ovos-plugin-manager` looks at |
| bus messages sent and heard | the Python code (its syntax tree) and JavaScript |
| what each message is for, and its data | the repo's own [`docs/bus.yaml`](04-docs-bus-yaml.html), then OpenVoiceOS' [message spec](https://openvoiceos.github.io/message_spec/) |
| settings a user can change | `settingsmeta.json`, `controlpanel.json` |
| settings read without a field | `self.settings.get(…)` and `self.settings[…]` in the code |
| intents, vocabularies, dialogs, languages | `locale/` |
| where its texts are translated | [OVOS Localize](https://openvoiceos.github.io/ovos-localize/)' own list |
| configuration shipped | `mycroft.conf` files in the repo |

Every message on a component's page links to the line of code it was found in, at the
commit that was read. **Hold the mouse over the link** and the lines around it show, as in an
editor. The same works for a message's name anywhere (what it does, who sends and hears it), a
component, a setting, a package on PyPI and a commit. **⇔ Wide view** at the top of the menu
gives wide tables the whole window.

## Who described a message

A message's description is taken from the first of these that has one:

1. **The repo's own `docs/bus.yaml`.** Tonight {{own_bus_yaml}} repos have one.
2. **OpenVoiceOS' message spec.** A page there describes one repo – `ovos_core.md` is
   ovos-core, `skills.md` is ovos-workshop – and {{from_spec}} repos are described that way. A
   message a page names has that description wherever it is used.
3. **Nothing.** The message still shows, with who sends it, who hears it and where in the code.

Of the {{messages}} messages, {{described_msgs}} have a description tonight.

## What the code can't say

A message whose name is built while the code runs – `f"ovos.common_play.{skill_id}.play"`, a
name passed in from elsewhere – can't be read from the code. The scanner follows constants,
lists, loops and comprehensions of names, what a method returns, `match`/`case` on a message's
type, and f-strings it can work out (an unknown part is shown as `{…}`). What is left is listed
on the component's page under *Names made while running*; a repo's `docs/bus.yaml` can name
them.

## Health

When everything is read, the atlas compares:

- **the code with the description.** A message sent or heard in the code that its repo's
  description doesn't mention, and one the description mentions that the code no longer uses.
  Tonight **{{spec_missing}}** are missing from a description and **{{spec_stale}}** described
  but not seen in the code – often a message that moved to another repo, while the spec still
  names the old one.
- **senders with listeners**, across the whole ecosystem. **{{nobody_listens}}** messages are
  sent with nobody listening, and **{{nobody_sends}}** are listened for with nobody sending.
  Some are meant for something outside the ecosystem (a phone app, Home Assistant); some are
  leftovers.

Everything is on the [Health](health.html) page, per repo. The atlas opens no issues
anywhere: it is a list for maintainers to use if they want to.

## Data for other tools

[`family.json`](family.json) holds every message, component and setting in short – what the
pop-ups say. A tool, an editor or a skill can fetch it and explain OVOS without the network
once it has a copy. [`search.json`](search.json) is the search index.
